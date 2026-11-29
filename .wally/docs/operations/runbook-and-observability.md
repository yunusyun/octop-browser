---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/record/store.py, src/octop_browser/record/daemon.py, src/octop_browser/cdp/launcher.py, src/octop_browser/settings.py, scripts/record_replay_smoke.py]
symbols: [RecordController.doctor, RecordingStore.recording_summary, list_recordings, ReplayRunner.run, send_request, _tail_stderr, _get_ws_url, state_dir, run_smoke]
upstream: [contracts/error-codes.md, operations/deployment-and-runtime.md]
downstream: [operations/boundary.md]
---

# 可观测性信号与故障定位决策树（Agent Runbook）

本仓无集中式日志服务、无 metrics 端点、无健康检查 HTTP 路由；可观测性依赖三类信号：`logging` 输出、录制 / 回放磁盘产物、CLI / MCP 返回字典。本页给出确定性读取入口与症状到根因的决策树。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 录制环境就绪度 | `octop-browser record doctor --profile <p> --json` | `ok` / `profile` / `cdpPort` / `pageWsUrl` | `src/octop_browser/record/recorder.py:341-348`、`src/octop_browser/cli.py:540-541` |
| 录制清单与产物路径 | `octop-browser record show <id> --json` | `status` / `events` / `steps` / `hasSteps` / `hasSkillDraft` / `latestReplayReport` / 各路径键 | `src/octop_browser/record/store.py:135-162`、`src/octop_browser/cli.py:593-594` |
| 全部录制列表 | `octop-browser record list --json` | `recordings[]`（每项 `model_dump(by_alias=True)`） | `src/octop_browser/record/store.py:121-133` |
| 守护进程活跃状态 | `octop-browser record status --json` | `ok` / `active.{recordingId,profile,startUrl,events}` | `src/octop_browser/record/daemon.py:82-83`、`:93-101` |
| 原始事件流 | `<base>/recordings/<id>/events.jsonl` | 每行 `seq` / `recordingId` / `receivedAt` / `kind` / `page` | `src/octop_browser/record/recorder.py:240-249`、`src/octop_browser/record/store.py:82-97` |
| 语义步骤 | `<base>/recordings/<id>/steps.json` | `schemaVersion` / `startUrl` / `inputs` / `steps` / `verification` | `src/octop_browser/record/store.py:99-114` |
| 回放报告 | `<base>/recordings/<id>/replay-reports/replay_<ts>.json` | `status` / `stepsLoaded` / `steps[]` / `verification[]` / `error` / `failureArtifacts` | `src/octop_browser/record/replay.py:35-43`、`:647-657` |
| 失败取证目录 | `replay-reports/failure_<stamp>_<step_id>/` | `reason.txt` / `dom_snapshot.json` / `screenshot.png` / `screenshot_error.txt` | `src/octop_browser/record/replay.py:425-467` |
| Chrome 启动 stderr | `tempfile.TemporaryFile(prefix="octop-browser-chrome-")` 的 tail（最多 4096 字节） | 缺库 / 沙箱崩溃 / no DISPLAY 的真实原因 | `src/octop_browser/cdp/launcher.py:401-417`、`:554` |
| 会话级计量 | `BrowserSession.metrics_summary()` | `total_actions` / `total_duration_ms` / `total_estimated_tokens` / `errors` | `src/octop_browser/session.py:875-881` |
| 状态目录定位 | `state_dir()` -> `~/.octop-browser`（或 legacy `~/.harness-browser`） | 决定 profile / 截图 / 录制根路径 | `src/octop_browser/settings.py:78-92` |
| 端到端冒烟 | `python3 scripts/record_replay_smoke.py --json` | `ok` / `replayStatus` / `reportPath` / `verification` | `scripts/record_replay_smoke.py:118-130`、`:133-164` |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：动作返回 `ToolResult(success=False)` 且错误含 "Not connected" / "Connection lost"

1. 读字面量来源：`src/octop_browser/cdp/client.py:84`、`:176` 抛 `CDPSessionError`；`src/octop_browser/tool_interface.py:83-88` 只识别 `not connected` / `connection lost` 两个字面量触发自动重连一次，改错误文案会令重连失效（见 [高危雷区](pitfalls-and-adr.md)）。
2. 若重连仍失败，检查 Chrome 进程是否存活：`GET http://<cdp_host>:<cdp_port>/json/version` 是否 200（`src/octop_browser/cdp/launcher.py:420-430` 的 `_port_in_use_at`）。
3. 核对 `BROWSER_USE_CDP_WS_URL` 是否指向已关闭的远端 WebSocket（`src/octop_browser/settings.py:159-161`）。
4. 用 `close_session` 清掉 `_registry` 里的陈旧会话后重试（`src/octop_browser/tool_interface.py:125-161`）。

### 症状 B：Chrome 启动失败，报 "Chrome did not start" 或 "Chrome exited immediately"

1. 读 `RuntimeError` 附带的 `_tail_stderr()` 末 4096 字节（`src/octop_browser/cdp/launcher.py:374-380`、`:395-398`、`:401-417`），定位缺 `.so` / 沙箱 / DISPLAY 原因。
2. 若 stderr 含 `chrome_crashpad_handler: --database is required`，检查 `--disable-crash-reporter` / `--disable-breakpad` 旗标（`src/octop_browser/cdp/launcher.py:206-215`）。
3. 若 returncode 21 或含 `ProcessSingleton` / `SingletonLock`，走自愈重试：`recover_profile` + `clear_profile_locks`（`src/octop_browser/cdp/launcher.py:583-613`、`src/octop_browser/cdp/launch_prep.py:82-98`）。
4. 若 `find_chrome()` 返回 `None`（`src/octop_browser/cdp/launcher.py:150-187`），跑 `octop-browser install-browser`；Linux 缺系统库按 `manual_hint()` 补装（`src/octop_browser/linux_deps.py:209-217`）。
5. 容器环境核对 `BROWSER_USE_NO_SANDBOX` / `BROWSER_USE_DISABLE_GPU` / `BROWSER_USE_DISABLE_DEV_SHM_USAGE`（`src/octop_browser/cdp/launcher.py:252-309`）。

### 症状 C：录制有 `events.jsonl`，但 `steps.json` 为空或步骤缺失

1. 确认事件 `kind` 在 `_filter_events` 的 14 种白名单内（`src/octop_browser/record/semantic.py:353-370`）；注入 JS 新增的 kind（`src/octop_browser/record/injected/recorder.js:251-348`）若未登记会被静默丢弃。
2. 检查事件是否被限流 / 超长丢弃：`max_event_bytes=65536`、`max_events_per_second=100`（`src/octop_browser/record/recorder.py:232-238`、`:264-267`）。
3. 检查 nonce 校验（`src/octop_browser/record/recorder.py:273-274`）；页签重注入后 binding 名变化会导致旧事件被丢弃。
4. 用 `record show <id>` 看 `events` 与 `steps` 计数（`src/octop_browser/record/store.py:143-162`），定位是采集侧还是折叠侧问题。

### 症状 D：`record start` 返回 "Record daemon is not running"

1. 该信封由 `send_request` 在 `OSError` / 超时时构造（`src/octop_browser/record/daemon.py:152-159`）；先 `octop-browser record daemon-start`。
2. `ensure_daemon` 最多轮询 30 × 0.1s（`:190-198`），仍失败看 `daemon.sock` / `daemon.pid` 是否残留（`:132-137`）。
3. `record --duration>0` 走进程内分支、不经 daemon（`src/octop_browser/cli.py:557-571`），可用作隔离验证。

### 症状 E：回放 `status="failed"`，`matchedBy="not-found"`

1. 读 `failure_<stamp>_<step_id>/reason.txt` 与 `dom_snapshot.json`（`src/octop_browser/record/replay.py:425-467`）。
2. `match_target` 累计分需 `>= 45`（`src/octop_browser/record/matcher.py:60`）；核对 `selectorCandidates` / `accessibleName` / `nameAttr` 是否与 `structured` DOM 键一致（`src/octop_browser/dom/builder.py:359-399`）。
3. 回放已先尝试 selector/xpath/bbox 兜底（`src/octop_browser/record/replay.py:469-497`）；仍失败多为页面结构大改，按 Skill 的 Error handling 停手报告，勿点随机坐标。
4. 若是 `{{key}}` 变量未填，核对 `--input key=value` 与 `_resolve_value`（`src/octop_browser/record/replay.py:566-570`）；明文缺失会得到空串。

### 症状 F：验证步骤失败 / 回放报告显示 `Unsupported verification`

1. 核对 `verification[].type` 是否属 6 种支持类型（`src/octop_browser/record/replay.py:341-411`）；未知类型标 `skipped` 并写 `Unsupported verification: <typ>`（`:412-415`）。
2. `url_contains` / `text_contains` / `selector_exists` 依赖 `wait` 的 `timeout_ms=10000`（`:343`、`:351`）；页面慢则调大或改条件。
3. `_truthy_js_content` 只认 `true` / `"true"` / `1`（`:575-580`），JS 返回其他真值会被判失败。

以上信号与决策均取自当前工作树字面源码；错误字面量全表见 [错误码字典](../contracts/error-codes.md)，配置键见 [配置手册](../contracts/configuration.md)，修改前须按 `路径:行号` 回读核验。

## 3. 诊断产物生命周期

回放报告与失败取证目录按时间戳命名且互不覆盖，历史报告需人工清理；录制摘要只取字典序最新的一份报告，其余产物保留在原目录供回溯。

## 4. 排障表维护约定

新增诊断信号必须登记第 1 节入口表，并在 [错误码字典](../contracts/error-codes.md) 补对应错误字面量；排障路径须与 [认知边界声明](boundary.md) 的黑盒清单保持一致。
