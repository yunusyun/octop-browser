---
kind: api-contract
scope: mcp-tools
status: draft
origin: generated
source_paths: [src/octop_browser/mcp_server.py, src/octop_browser/install.py, src/octop_browser/record/daemon.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/record/store.py]
symbols: [_TOOLS, _ACTION_MAP, list_tools, call_tool, _handle_install_browser, _main, install_chromium_stream, send_request, RecordController, ReplayRunner, RecordingStore]
upstream: [contracts/api-reference.md, architecture/ui-and-cli.md]
downstream: [integrations/downstream/record-daemon.md, integrations/downstream/playwright-installer.md]
---

# MCP Tools 契约全集（25 个 `Tool`）

`app = Server("octop-browser")`（`src/octop_browser/mcp_server.py:22`）在模块导入时通过装饰器注册 `list_tools` / `call_tool`；`_TOOLS` 共 25 个 `Tool`（`:24-347`）。默认 stdio 传输，设 `MCP_PORT` 后切换 SSE HTTP（`_main`，`:482-530`）。本页逐一列出全部 25 个工具的 `inputSchema`，无省略。

## 1. 公共协议与传输

| 维度 | 精确规则 | 锚点（`路径:行号`） |
|---|---|---|
| 服务名 | `Server("octop-browser")` | `src/octop_browser/mcp_server.py:22` |
| 工具列举 | `@app.list_tools()` 直接返回 `_TOOLS` | `src/octop_browser/mcp_server.py:367-369` |
| 调用分发 | `@app.call_tool()`：先分流 install/record/replay，再查 `_ACTION_MAP`，最后 `browser_tool` | `src/octop_browser/mcp_server.py:391-479` |
| 默认传输 | `stdio_server()` 的 `(read_stream, write_stream)` | `src/octop_browser/mcp_server.py:526-530` |
| SSE 传输 | `MCP_PORT` 存在时：`SseServerTransport("/messages/")` + Starlette 路由 `/sse`、`/messages/`，uvicorn 绑定 `MCP_HOST`（默认 `0.0.0.0`） | `src/octop_browser/mcp_server.py:491-525` |
| 成功 / 失败响应 | 单个 `TextContent(type="text", text=...)`；失败前缀 `ERROR: ` | `src/octop_browser/mcp_server.py:476-479` |
| 未知工具 | `call_tool` 返回 `"Unknown tool: <name>"`；`install_browser` 与 record/replay 工具由前置分支拦截 | `src/octop_browser/mcp_server.py:459-461` |
| 环境变量传递 | `BROWSER_USE_*` 不进 `inputSchema`，由客户端 `mcpServers.<name>.env` 注入 | `src/octop_browser/settings.py:1-55`、`CODEBUDDY.md` 约定 |

## 2. 浏览器动作类（15 个）

| Tool 名 | `properties` 精确键（类型 / default / enum） | `required` | `_ACTION_MAP` 目标 / 分发锚点 |
|---|---|---|---|
| `browser_navigate` | `url` (`string`)；`profile` (`string`, default `"default"`) | `["url"]` | `navigate`（`src/octop_browser/mcp_server.py:26-36`、`:350`） |
| `browser_dom_tree` | `level` (`string`, enum `minimal/interactive/full/structured`, default `interactive`)；`profile` (default `default`) | 无 | `dom_tree`（`:37-51`、`:351`） |
| `browser_screenshot` | `profile` (default `default`)；`element_ref` (`string`)；`full_page` (`boolean`, default `false`)；`path` (`string`，相对路径解析到 `BROWSER_USE_SCREENSHOTS_DIR`) | 无 | `screenshot`（`:52-75`、`:352`） |
| `browser_click` | `ref` / `selector` (`string`)；`x` / `y` (`integer`)；`profile` (default `default`) | 无 | `click`（`:76-89`、`:353`） |
| `browser_type` | `text` (`string`)；`ref` / `selector`；`profile` | `["text"]` | `type`（`:90-103`、`:354`） |
| `browser_eval_js` | `expression` (`string`)；`profile` | `["expression"]` | `eval_js`（`:104-115`、`:355`） |
| `browser_fill` | `text` (`string`)；`ref` / `selector`；`profile` | `["text"]` | `fill`（`:116-129`、`:356`） |
| `browser_press` | `key` (`string`)；`profile` | `["key"]` | `press`（`:130-141`、`:357`） |
| `browser_wait` | `url_contains` / `text` / `selector` (`string`)；`timeout_ms` (`integer`, default `10000`)；`profile` | 无 | `wait`（`:142-155`、`:358`） |
| `browser_new_tab` | `url` (`string`)；`profile` | 无 | `new_tab`（`:241-251`、`:359`） |
| `browser_switch_tab` | `tab_id` (`string`)；`profile` | `["tab_id"]` | `switch_tab`（`:252-263`、`:360`） |
| `browser_close_tab` | `tab_id` (`string`)；`profile` | 无 | `close_tab`（`:264-274`、`:361`） |
| `browser_list_tabs` | `profile` (default `default`) | 无 | `list_tabs`（`:275-284`、`:362`） |
| `browser_close_session` | `profile` (default `default`)；`kill` (`boolean`, default `false`) | 无 | `close_session`（`:285-303`、`:363`） |
| `browser_open` | `urls` (`array` of `string`)；`profile`；`mode` (`string`, enum `auto/headed/headless`, default `auto`) | `["urls"]` | 特殊分支：`browser_tool(action="list_tabs", urls=urls, mode=mode)`（`src/octop_browser/mcp_server.py:304-331`、`:464-473`） |

> `_ACTION_MAP` 仅含 14 条动作映射（`src/octop_browser/mcp_server.py:349-364`）；`browser_open` 不走该表，而由 `call_tool` 的 `if name == "browser_open"` 特判（`:464-473`），`install_browser` 与 9 个 record/replay 工具也不在表中。

## 3. 录制与回放类（9 个）

| Tool 名 | `properties` 精确键（类型 / default） | `required` | 分发分支（`路径:行号`） |
|---|---|---|---|
| `browser_record_doctor` | `profile` (default `default`) | 无 | `RecordController().doctor(profile)`（`src/octop_browser/mcp_server.py:156-163`、`:395-399`） |
| `browser_record_start` | `profile`；`name` (`string`)；`privacy` (`string`, default `mask-sensitive`) | 无 | `ensure_daemon()` + `send_request({"command":"start", ...})`（`:164-175`、`:400-414`） |
| `browser_record_stop` | `recording_id`；`name`；`generate_steps` (`boolean`, default `true`) | 无 | `send_request({"command":"stop", ...})`（`:176-187`、`:415-424`） |
| `browser_record_status` | 无（`properties: {}`） | 无 | `send_request({"command":"status"})`（`:188-192`、`:425-427`） |
| `browser_record_list` | 无 | 无 | `RecordingStore().list_recordings()` → `model_dump(by_alias=True)`（`:193-197`、`:428-436`） |
| `browser_record_show` | `recording_id` (`string`) | `["recording_id"]` | `RecordingStore().recording_summary(...)`（`:198-206`、`:437-442`） |
| `browser_record_generate_steps` | `recording_id` (`string`) | `["recording_id"]` | `RecordController().generate_steps(...)`（`:207-215`、`:443-445`） |
| `browser_record_generate_skill` | `recording_id`；`name` | `["recording_id"]` | `RecordController().generate_skill(...)`（`:216-227`、`:446-450`） |
| `browser_replay_run` | `recording_id`；`profile`；`inputs` (`object`) | `["recording_id"]` | `ReplayRunner().run(id, profile, inputs or {})`（`:228-240`、`:451-457`） |

## 4. 安装类（1 个）

| Tool 名 | `properties` | `required` | 分发分支与输出 |
|---|---|---|---|
| `install_browser` | `{}`（无入参） | 无 | `_handle_install_browser`（`src/octop_browser/mcp_server.py:332-346`、`:372-388`）消费 `install_chromium_stream()`（`src/octop_browser/install.py:486`）的 `log`/`done`/`success`/`error` 事件，返回 `OK` 或 `FAILED: <error>` 加聚合日志 |

### 实现锚点对账（source_paths 逐项落地）

| 源码文件 | 本页引用的符号 / 行号 | 承担职责 |
|---|---|---|
| `src/octop_browser/mcp_server.py` | `_TOOLS`（`:24-347`）、`call_tool`（`:391-479`）、`_main`（`:482-530`） | Schema 定义与分发 |
| `src/octop_browser/install.py:486` | `install_chromium_stream()` | `install_browser` 的事件源 |
| `src/octop_browser/record/daemon.py:39-91` | `RecordDaemon.dispatch` | record 命令的协议服务端 |
| `src/octop_browser/record/recorder.py:341-348` | `RecordController.doctor` | `browser_record_doctor` 实现 |
| `src/octop_browser/record/replay.py:25-298` | `ReplayRunner.run` | `browser_replay_run` 实现 |
| `src/octop_browser/record/store.py:121-133` | `RecordingStore.list_recordings` | `browser_record_list` 实现 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增 Tool**：`_TOOLS`（`src/octop_browser/mcp_server.py:24-347`）→ `call_tool` 分支（`:391-479`）→ 若映射动作则补 `_ACTION_MAP`（`:349-364`）→ 同步 [`api-reference.md`](../api-reference.md) 与 [`cli.md`](cli.md) → `tests/unit/test_mcp_server.py`。
- **改 `inputSchema`**：`properties` / `required` / `enum` / `default` 必须与 `browser_tool` 的 kwargs 语义一致；`BROWSER_USE_*` 环境变量禁止写进 Schema（`src/octop_browser/settings.py:1-55` 说明由客户端 env 注入）。
- **改 record/replay 请求键**：MCP（`:400-457`）与 CLI（`src/octop_browser/cli.py:537-623`）、daemon（`src/octop_browser/record/daemon.py:39-91`）必须同步，逐键见 [`record-daemon.md`](../../integrations/downstream/record-daemon.md)。
- **改传输**：`_main`（`src/octop_browser/mcp_server.py:482-530`）的 `MCP_PORT` / `MCP_HOST` 分支与 `pyproject.toml:28-30` 的 `mcp<3` 上界联动；升级 mcp 会移除低层装饰器，导致导入期注册失败。
- **必跑回归**：`pytest tests/unit/test_mcp_server.py tests/unit/test_tool_interface.py -q`，精确命令见 [构建与单测映射](../../operations/dev-and-test.md)。

以上 Schema 100% 取自当前工作树字面源码；动作参数语义见 [浏览器动作契约](browser-actions.md)，错误字面量见 [错误码字典](../error-codes.md)，修改前须按 `路径:行号` 回读核验。
