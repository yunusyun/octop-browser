---
kind: workflow
scope: WF-06
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/idle.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/launch_prep.py]
symbols: [browser_tool, _drop_session, BrowserSession.close, _InternalCDPSession.close, BrowserIdleController.reap_now, terminate_browser, _port_in_use_at, pkill_chrome_profile, clear_profile_locks]
upstream: [business/index.md, business/wf-01-session-bootstrap.md]
downstream: [integrations/downstream/chrome-cdp.md, architecture/async-job-worker.md, operations/runbook-and-observability.md]
---

# `WF-06` · 会话回收与空闲治理

触发条件：`close_session` 动作（可带 `kill=True`）、`await session.close(kill=True)`、或空闲看门狗在 `BROWSER_USE_IDLE_TIMEOUT_MINUTES` 内未观察到真实 CDP 活动。异步执行；产物是从 `_registry` / `_controllers` 摘除会话、关闭 WebSocket，按需终止本地 Chrome 并释放 CDP 端口；profile 数据与登录态保留在磁盘。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger A: browser_tool(action="close_session", kill=True/False) -> src/octop_browser/tool_interface.py:125-161
  ├─ kill = bool(kwargs.pop("kill", False))；残留 kwargs -> _error_result("Invalid parameters") (:126-131)
  ├─ sess = _registry.pop(profile, None) (:132)
  ├─ [if sess] await sess.close(kill=kill) (:133-139)
  │    └─ BrowserSession.close -> _InternalCDPSession.close (session.py:887-889, :149-163)
  │         ├─ await self._client.close() -> ws.close() + cancel _recv_task (cdp/client.py:138-150)
  │         ├─ self._connected = False (:151)
  │         └─ [if kill] (:152-163)
  │              ├─ [if idle_controller] await idle_controller.reap_now() (:153-154)
  │              └─ [elif not cdp_ws_url] terminate_browser(profile, cdp_host) (:155-163)
  ├─ [elif kill and not settings.cdp_ws_url] 无会话也要杀进程 (:140-151)
  │    └─ ProfileManager(base_dir=settings.profiles_dir).get_or_create(profile) -> terminate_browser
  └─ 返回 ToolResult(success=True, content="Session '<profile>' closed.") (:152-161)

Trigger B: 空闲看门狗 -> src/octop_browser/idle.py:111-129 _run
  └─ _check_once -> reap_now (:98-109, :70-96)
       ├─ 延迟 import _drop_session / terminate_browser (:75-76)
       ├─ await _drop_session(profile.name) -> sess.close() 默认 kill=False (:79)
       ├─ stopped = await terminate_browser(profile, cdp_host) (:80-83)
       ├─ [if not stopped] 回退 _last_activity 等下一轮 (:86-89)
       └─ [else] self._reaped=True；_cancel_watchdog；从 _controllers 摘除 (:91-96)

terminate_browser(profile, cdp_host, timeout=3.0) -> src/octop_browser/cdp/launcher.py:440-494
  ├─ [guard] cdp_host 非本地 或 端口未占 -> 返回 False (:452-455)
  ├─ GET /json/version -> ws_url (:462-468)
  ├─ ws_connect(ws_url) + send_json({"id":1,"method":"Browser.close"}) (:470-471)
  ├─ [循环] 每 0.1s 检查端口，最多 3.0s，端口释放即返回 True (:479-483)
  └─ [兜底] pkill_chrome_profile(data_dir) -> clear_profile_locks (:485-494, launch_prep.py:189-204, :82-98)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝 / 降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| `close_session` 参数校验 | `browser_tool`（`src/octop_browser/tool_interface.py:126-131`） | `kwargs` 弹出 `kill` 后仍非空 | `_error_result(f"Invalid parameters for 'close_session': ...")` | 无 |
| 无会话仍 kill | `browser_tool`（`:140-151`） | `sess is None and kill and not settings.cdp_ws_url` | 通过 `ProfileManager` 取 profile 后直接 `terminate_browser`；直连模式不杀 | 无注册表变更 |
| 空闲控制器准入 | `idle_controller_for`（`src/octop_browser/idle.py:137-139`） | `timeout_seconds <= 0 or cfg.cdp_ws_url or cfg.cdp_host not in _LOCAL_CDP_HOSTS` | 返回 `None`，不启动看门狗；`_LOCAL_CDP_HOSTS = {"localhost","127.0.0.1","::1"}`（`:18`） | 无 |
| 检查间隔与超时 | `_run` / `_check_once`（`src/octop_browser/idle.py:101-118`） | `_CHECK_INTERVAL_SECONDS = 60.0`（`:17`）；`idle_for < timeout_seconds` 则跳过 | 每轮 `sleep(min(60, max(remaining, 0.1)))` | 刷新 `_last_activity` |
| 活跃命令保护 | `_check_once`（`src/octop_browser/idle.py:98-100`） | `if self._reaped or self._active_commands:` | 有在途 CDP 命令时本轮不回收 | 无 |
| 回收重试 | `reap_now`（`src/octop_browser/idle.py:86-89`） | `if not stopped` | `retry_delay = min(60, timeout_seconds)`，回拨 `_last_activity` 等下一轮 | 无 |
| 优雅关停守卫 | `terminate_browser`（`src/octop_browser/cdp/launcher.py:452-455`） | `cdp_host not in {"localhost","127.0.0.1","::1"}` 或端口未占 | 返回 `False`，绝不误杀远程 Chrome | 无 |
| 端口释放轮询 | `terminate_browser`（`:479-483`） | `deadline = loop.time() + max(timeout, 0.0)`，默认 `3.0` | 每 0.1s 检查一次；超时进入强杀兜底 | 无 |
| 强杀与清锁 | `terminate_browser`（`:485-494`） | `killed = await asyncio.to_thread(pkill_chrome_profile, data_dir)` | 命中则 `clear_profile_locks`；`pkill` 用 `shell=False` + 固定 argv（`src/octop_browser/cdp/launch_prep.py:195-201`） | 删 3 个 Singleton 文件 |
| 直连模式切页禁止 | `switch_to_target`（`src/octop_browser/session.py:107-110`） | `if self._cfg.cdp_ws_url` | 抛 `RuntimeError`，与 WF-06 的「直连不杀」共同保证远端浏览器生命周期由外部管理 | 无 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> active: 会话在 _registry 中
    active --> watched: idle_controller_for 返回控制器
    watched --> active: 任意 CDP 命令刷新 _last_activity
    watched --> reaping: idle_for >= timeout 且无在途命令
    reaping --> reaped: terminate_browser 成功
    reaping --> watched: 未停止，回拨时间戳等下一轮
    active --> detached: close_session(kill=False)
    detached --> [*]: Chrome 仍在，后续调用可 re-attach
    reaped --> [*]: Chrome 终止，_controllers 摘除
```

- **不可违反的业务不变量**：`close_session` 默认只断开 CDP WebSocket，Chrome 进程与 profile 目录必须保留（`src/octop_browser/tool_interface.py:125-161`）；只有 `kill=True` 或空闲回收才允许 `terminate_browser`。直连模式（`BROWSER_USE_CDP_WS_URL`）下本仓不拥有 Chrome 进程，禁止任何本地终止动作（`src/octop_browser/idle.py:138`、`src/octop_browser/cdp/launcher.py:452`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 重复 `close_session` | `sess = _registry.pop(profile, None)` 为 `None`（`src/octop_browser/tool_interface.py:132`） | 仍返回 `success=True` 的 `"Session '<profile>' closed."`，幂等 |
| 关闭旧会话异常 | `except Exception`（`src/octop_browser/tool_interface.py:136-139`、`_drop_session` 的 `:75-80`） | 仅 `logger.debug`，不阻断后续返回 / 回收 |
| 重复回收 | `if self._reaped or self._reaping`（`src/octop_browser/idle.py:72-73`） | 直接返回 `False`，避免并发 `terminate_browser` |
| 优雅 `Browser.close` 失败 | `except Exception`（`src/octop_browser/cdp/launcher.py:472-477`） | 仅 `logger.debug`，继续轮询端口并最终 `pkill` 兜底 |
| 远程 host / 无端口 | `cdp_host not in {...}` / `not _port_in_use_at`（`:452-455`） | 返回 `False`，不误杀 |
| `pkill` 不可用 / 非 POSIX | `os.name != "posix"`（`src/octop_browser/cdp/launch_prep.py:191-192`） | 返回 `False`，由 `not _port_in_use_at` 兜底判定（launcher 末行 `:494`） |
| 断线动作自动重建 | `_is_disconnected_error`（`src/octop_browser/tool_interface.py:83-88`） | `_drop_session` 后重建会话并重试一次（`:185-210`），不把断线当永久失败 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **入向参数与权限入口**：`close_session` 的 `kill` 参数（`src/octop_browser/tool_interface.py:126`）→ CLI `close-session --kill`（`src/octop_browser/cli.py:305-317`）→ MCP `browser_close_session.kill`（`src/octop_browser/mcp_server.py:285-303`）三处同步，动作参数字典见 [浏览器动作契约](../contracts/api/browser-actions.md)。
2. **下游字典拼装**：`Browser.close` 帧 `{"id":1,"method":"Browser.close"}`（`src/octop_browser/cdp/launcher.py:471`）与 `pkill` argv（`src/octop_browser/cdp/launch_prep.py:195-201`），契约见 [`chrome-cdp.md`](../integrations/downstream/chrome-cdp.md)。
3. **状态枚举与调用方展示**：`BrowserIdleController` 的 `_reaped` / `_reaping`（`src/octop_browser/idle.py:40-41`）、`_controllers`（`:19`）与 `activity_started/finished`（`:50-60`）联动；改回收阈值须同步 `BROWSER_USE_IDLE_TIMEOUT_MINUTES` 文档。
4. **必跑流程闭环回归**：`pytest tests/unit/test_idle.py tests/unit/test_tool_interface.py tests/unit/test_launcher.py -q`；断线排查决策树见 [Runbook](../operations/runbook-and-observability.md)。

以上规则与阈值均取自当前工作树字面源码，修改前须按 `路径:行号` 回读核验。
