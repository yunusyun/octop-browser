---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cli.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/install.py, src/octop_browser/idle.py]
symbols: [browser_tool, BrowserSession.create, main, RecordController.start_in_process, ReplayRunner.run, ensure_chromium, BrowserIdleController._run]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

全量归档本仓 6 条对外业务用例与后台自动化闭环（`WF-*`），建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」的结构化索引。所有流程最终都经过 `browser_tool`（`src/octop_browser/tool_interface.py:91`）或 `RecordController`（`src/octop_browser/record/recorder.py:304`）两类编排入口。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（路由 / 定时器 / 命令 + `路径:行号`） | 串联模块与外部下游链 | 变更的核心实体 / 状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | `DOM-02` | 会话建立与 CDP 挂载 | `browser_tool(action=...)`（`src/octop_browser/tool_interface.py:91`）、CLI `navigate`（`src/octop_browser/cli.py:141`） | `browser_tool → BrowserSession.create → launch_or_attach → get_page_ws_url → CDPClient.connect → enable_domain` | `Profile`（端口 / sticky target）、`BrowserSession._registry` | [`wf-01-session-bootstrap.md`](wf-01-session-bootstrap.md) |
| `WF-02` | `DOM-01` | 页面动作与 DOM 交互 | `dom_tree` / `click` / `type`（`src/octop_browser/session.py:300`、`:377`、`:396`） | `BrowserSession → DOM.getDocument → DOMBuilder.build → RefCache.store → actions/* → Input.dispatch*` | `RefCache._refs`、`ToolResult`、`ActionMetrics` | [`wf-02-browser-action.md`](wf-02-browser-action.md) |
| `WF-03` | `DOM-03` | 录制、语义折叠与 Skill 生成 | `record start`（`src/octop_browser/cli.py:346-366`）、`RecordController.start_in_process`（`src/octop_browser/record/recorder.py:350`） | `ensure_daemon → send_request → 注入 JS → events.jsonl → SemanticProcessor.process → steps.json → draft.skill.md` | `RecordingManifest.status`、`StepsDocument` | [`wf-03-record-and-semantic.md`](wf-03-record-and-semantic.md) |
| `WF-04` | `DOM-03` | 回放、验证与失败取证 | `replay run`（`src/octop_browser/cli.py:393-402`）、`ReplayRunner.run`（`src/octop_browser/record/replay.py:25`） | `steps.json → match_target → browser_tool 动作链 → 验证 → replay_*.json / failure_* 目录` | replay report `status` | [`wf-04-replay-and-verification.md`](wf-04-replay-and-verification.md) |
| `WF-05` | `DOM-04` | Chromium 安装与启动自愈 | `install-browser`（`src/octop_browser/cli.py:125-138`）、`ensure_chromium`（`src/octop_browser/install.py:280`） | `pip 引导 → CDN 竞速 → playwright install → install-deps → verify_chromium → prepare_chrome_launch` | Playwright 缓存二进制、profile 锁文件 | [`wf-05-install-and-selfheal.md`](wf-05-install-and-selfheal.md) |
| `WF-06` | `DOM-02` | 会话回收与空闲治理 | `close_session`（`src/octop_browser/tool_interface.py:125-161`）、`BrowserIdleController._run`（`src/octop_browser/idle.py:111`） | `_drop_session → CDPClient.close → Browser.close → pkill 兜底 / clear_profile_locks` | `_registry`、`_controllers`、Chrome 进程 | [`wf-06-session-teardown.md`](wf-06-session-teardown.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码 / 降级标识前缀 | 核心控制配置键 |
|---|---|---|---|---|
| `DOM-01` 浏览器动作域 | `browser_tool` 20 动作（`src/octop_browser/tool_interface.py:20-43`）、CLI 动作命令（`src/octop_browser/cli.py:140-317`）、MCP `browser_*`（`src/octop_browser/mcp_server.py:24-347`） | [`chrome-cdp`](../integrations/downstream/chrome-cdp.md) | `CDPSessionError` / `ToolResult.error` / `"Unknown DOM level"` / `"Timeout waiting for condition"`（见 [`error-codes.md`](../contracts/error-codes.md)） | `BROWSER_USE_VIEWPORT_WIDTH/HEIGHT`、`BROWSER_USE_CDP_TIMEOUT`、`BROWSER_USE_SCREENSHOTS_DIR`（见 [`configuration.md`](../contracts/configuration.md)） |
| `DOM-02` 会话与生命周期域 | `open` / `close-session` / `new-tab` / `switch-tab` / `list-tabs`（`src/octop_browser/cli.py:146-302`） | [`chrome-cdp`](../integrations/downstream/chrome-cdp.md) | `CDPSessionError("Not connected")` / `RuntimeError("No page target found for tab ...")` | `BROWSER_USE_CDP_WS_URL`、`BROWSER_USE_IDLE_TIMEOUT_MINUTES`、`BROWSER_USE_CDP_HOST/PORT_START` |
| `DOM-03` 录制与回放域 | `record ...`（10 子命令，`src/octop_browser/cli.py:319-388`）、`replay run`（`:390-402`）、MCP `browser_record_*` / `browser_replay_run` | [`record-daemon`](../integrations/downstream/record-daemon.md)、[`chrome-cdp`](../integrations/downstream/chrome-cdp.md) | `"A recording is already active"` / `"No active recording"` / `"Record daemon is not running..."` / `not-found` / `transient_auth_or_risk_redirect` | `BROWSER_RECORD_REPLAY_DIR`、`BROWSER_RECORD_MAX_EVENT_BYTES`、`BROWSER_RECORD_MAX_EVENTS_PER_SECOND` |
| `DOM-04` 安装与自愈域 | `install-browser`（`src/octop_browser/cli.py:125-138`）、MCP `install_browser`（`src/octop_browser/mcp_server.py:332-346`） | [`playwright-installer`](../integrations/downstream/playwright-installer.md) | `"Chrome/Chromium not found"` / `"Chrome did not start ..."` / `"Chromium binary not found"` / `FAILED: <error>` | `OCTOP_SKIP_PLAYWRIGHT_PIP`、`OCTOP_MULTI_PIP_BOOTSTRAP`、`PLAYWRIGHT_DOWNLOAD_HOST`、`BROWSER_USE_NO_SANDBOX` |

## 3. 流程公共约束

- **统一返回包络**：六条流程中除 `record`/`replay`/`install` 的字典输出外，全部动作链返回 `ToolResult`（`src/octop_browser/session.py:334`、`:385-393` 等），`success=False` 时不抛裸异常。
- **统一触发链**：CLI `main`（`src/octop_browser/cli.py:631-649`）按 `args.command` 分三路：`install-browser`、`record`/`replay`、其余动作；MCP `call_tool`（`src/octop_browser/mcp_server.py:391`）同理先分流 record/replay/install 再走动作映射。
- **状态持久化边界**：会话注册表（`src/octop_browser/tool_interface.py:17`）、空闲控制器表（`src/octop_browser/idle.py:19`）、daemon active（`src/octop_browser/record/daemon.py:20-23`）均为内存态；只有 `RecordingManifest` / `steps.json` / replay report 落盘。

各流程的精确 `if/else` 阈值、状态机与共变清单见对应专页；实体字段字典见 [核心数据模型](domain-models/index.md)，入向契约见 [接口参考](../contracts/api-reference.md)。

## 4. 流程清单维护约定

新增业务用例必须分配新的流程编号并补写专页，同步 [业务架构全景](../overview/business-architecture.md) 的流程主索引与 [入向接口参考](../contracts/api-reference.md) 的路由总表。
