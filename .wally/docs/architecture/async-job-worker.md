---
kind: component
scope: async-job-worker
status: draft
origin: generated
source_paths: [src/octop_browser/idle.py, src/octop_browser/record/daemon.py, src/octop_browser/record/recorder.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/client.py]
symbols: [BrowserIdleController, idle_controller_for, _controllers, RecordDaemon, send_request, ensure_daemon, start_daemon_process, RecordSession, _poll_targets, _on_binding_called, terminate_browser]
upstream: [architecture/ui-and-cli.md, architecture/api-service.md]
downstream: [integrations/downstream/record-daemon.md, architecture/record-replay-engine.md]
---

# 后台守护、空闲看门狗与录制会话组件（Async/Cron Worker）

本组件承载三类非请求态执行体：`asyncio` 空闲回收看门狗、独立进程的 Unix socket 录制守护进程、录制会话内的多页签轮询 task。无 MQ、无 Cron 框架；触发源为 `BrowserSession.create` 与 CLI/MCP 的 `record` 命令，可靠性边界是「内存态、进程退出即清空」。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源（API 投递 / 定时轮询） | 间隔 / 超时阈值（配置键） | 执行主函数（`路径:行号`） | 最终状态/产物落点 |
|---|---|---|---|---|
| `idle-reaper` | `_InternalCDPSession.connect` 成功后 `idle_controller.start()`（`src/octop_browser/session.py:71-72`） | `_CHECK_INTERVAL_SECONDS = 60.0`（`src/octop_browser/idle.py:17`）；超时 `BROWSER_USE_IDLE_TIMEOUT_MINUTES * 60`（`:137`） | `BrowserIdleController._run`（`src/octop_browser/idle.py:111-129`） | 调用 `terminate_browser` 停本地 Chrome 并释放端口 |
| `record-daemon` | `ensure_daemon()`（`src/octop_browser/record/daemon.py:190-198`） | `is_running()` ping 超时 1s（`:168-173`）；`ensure_daemon` 最多轮询 30 次 × 0.1s（`:194-198`） | `RecordDaemon.run`（`src/octop_browser/record/daemon.py:107-129`） | `daemon.sock` / `daemon.pid`，关闭时清理 |
| `record-poll-targets` | `RecordSession.start`（`src/octop_browser/record/recorder.py:98-99`） | 固定 `await asyncio.sleep(0.5)`（`src/octop_browser/record/recorder.py:230`） | `RecordSession._poll_targets`（`src/octop_browser/record/recorder.py:220-230`） | 新页签注入 recorder JS 并追加 `page_opened` 事件 |
| `cdp-recv-loop` | `CDPClient.connect`（`src/octop_browser/cdp/client.py:72`） | 无间隔；随 WebSocket 帧到达 | `CDPClient._recv_loop`（`src/octop_browser/cdp/client.py:152-177`） | 回填 `_pending` future 或触发 `_listeners` |
| `daemon-request` | 客户端 `send_request`（`src/octop_browser/record/daemon.py:140-165`） | `timeout=5.0` 默认（`:140`） | `RecordDaemon.handle` → `dispatch`（`src/octop_browser/record/daemon.py:25-91`） | 单行 JSON 响应写回 Unix socket |

## 2. 执行流与并发控制调用树

```text
idle_controller_for(profile, cfg) -> src/octop_browser/idle.py:132-151
  ├─ [guard] timeout_seconds <= 0 / cfg.cdp_ws_url / host 非本地 -> 返回 None (:137-139)
  ├─ [key] (data_dir.resolve(), cfg.cdp_host, cdp_port) 共享 _controllers 注册表 (:141-150)
  └─ BrowserIdleController.start() -> create_task(_run) (:43-48)
       └─ _run: while not reaped -> sleep(min(60s, remaining)) -> _check_once (:111-118)
            ├─ [guard] self._active_commands > 0 -> 跳过本轮 (:98-100)
            ├─ idle_for < timeout_seconds -> 跳过 (:101-103)
            └─ reap_now (:70-96)
                 ├─ 延迟 import _drop_session / terminate_browser (:75-76)
                 ├─ await _drop_session(profile.name) -> sess.close (:79)
                 ├─ terminate_browser(profile, cdp_host) (:80-83)
                 └─ 失败则回退 _last_activity 等下一轮 (:86-89)

ensure_daemon() -> src/octop_browser/record/daemon.py:190-198
  ├─ is_running() -> send_request({"command":"ping"}, timeout=1.0) (:168-173)
  ├─ 未运行 -> start_daemon_process -> Popen([python, -m, octop_browser.record.daemon], start_new_session=True) (:176-187)
  └─ 30 次 × 0.1s 轮询 is_running -> {"ok": False, "error": "Daemon did not start"}

RecordDaemon.dispatch(request) -> src/octop_browser/record/daemon.py:39-91
  ├─ "ping" -> {"ok": True, "active": _active_info()}
  ├─ "start" -> 已有 active 则报错 "A recording is already active" (:43-49)
  │    └─ PrivacySettings(... ) + controller.start_in_process (:50-63)
  ├─ "stop" -> 无 active 报 "No active recording"；recording_id 不匹配报差 (:64-81)
  ├─ "status" -> {"ok": True, "active": ...} (:82-83)
  ├─ "shutdown" -> active.stop + _close_server (:84-90)
  └─ 其他 -> {"ok": False, "error": f"Unknown command: {command}"} (:91)
```

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> active: RecordSession.start
    active --> stopped: stop / shutdown
    active --> recording: 注入 JS 采集事件
    recording --> stopped: stop(generate_steps=True)
    stopped --> [*]: close 释放 CDPClient
    active --> failed: 守护进程不可达
    failed --> [*]: 返回 ok=False 信封
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 空闲控制器注册表 | 全局 `_controllers: dict[(data_dir, host, port), BrowserIdleController]`，reaped 后移除 | `src/octop_browser/idle.py:19`、`:91-95`、`:127-129` |
| 活跃命令计数 | `activity_started()` 在每次 `CDPClient.send(track_activity=True)` 加一，`activity_finished()` 减一并刷新时间戳 | `src/octop_browser/idle.py:50-60`、`src/octop_browser/cdp/client.py:85-87`、`:110-112` |
| 被动健康探针 | `send_passive()` 走 `track_activity=False`，不延长空闲期限；仅 `tests/unit/test_idle.py:108` 使用 | `src/octop_browser/cdp/client.py:118-122` |
| daemon 活跃信息 | `_active_info()` 返回 `recordingId` / `profile` / `startUrl` / `events` 四个键 | `src/octop_browser/record/daemon.py:93-101` |
| 进程重启影响 | `_controllers`、`RecordDaemon.active`、`RecordSession._clients` 全为内存态，进程退出即清空；磁盘只保留 manifest / events / steps | `src/octop_browser/idle.py:19`、`src/octop_browser/record/daemon.py:20-23`、`src/octop_browser/record/recorder.py:76-81` |
| 优雅关停与强杀兜底 | `terminate_browser` 先发 CDP `Browser.close`，3s 内端口未释放则 `pkill -9 -f user-data-dir=<dir>` + 清锁 | `src/octop_browser/cdp/launcher.py:440-494`、`src/octop_browser/cdp/launch_prep.py:189-204` |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改空闲阈值**：`BROWSER_USE_IDLE_TIMEOUT_MINUTES`（`src/octop_browser/idle.py:137`）与 `_CHECK_INTERVAL_SECONDS`（`src/octop_browser/idle.py:17`）联动；`_LOCAL_CDP_HOSTS`（`:18`）决定远程/直连是否禁用回收，新增本地 host 字面量需同步，并跑 `pytest tests/unit/test_idle.py tests/unit/test_record_daemon_client.py -q`。
- **改 daemon 命令**：`RecordDaemon.dispatch`（`src/octop_browser/record/daemon.py:39-91`）→ CLI `_run_record`（`src/octop_browser/cli.py:537-607`）→ MCP `call_tool`（`src/octop_browser/mcp_server.py:395-457`）三处请求字典键必须一致，详见 [`record-daemon.md`](../integrations/downstream/record-daemon.md)。
- **改采集事件**：`_on_binding_called`（`src/octop_browser/record/recorder.py:256-286`）的 nonce / 字节上限 / 每秒限流与 `RecordReplaySettings`（`src/octop_browser/record/settings.py:22-35`）联动；注入 JS 的 `emit()`（`src/octop_browser/record/injected/recorder.js:55-73`）必须同步 `schemaVersion` 与事件键。
- **改事件过滤集合**：`SemanticProcessor._filter_events`（`src/octop_browser/record/semantic.py:353-370`）的 `allowed` 集合与注入 JS 的 `emit(kind, ...)` 字面量必须一致，否则录制有事件但折叠为空步骤。
- **单测隔离铁律**：`tests/unit/conftest.py` 清空 `BROWSER_USE_*`；新增后台 task 的单测必须显式 cancel，避免临时目录被守护线程续写，见 [构建与单测映射](../operations/dev-and-test.md)。

以上锚点均取自当前工作树字面源码；跨进程协议字典以 [`record-daemon.md`](../integrations/downstream/record-daemon.md) 为准，修改前须回读核验。
