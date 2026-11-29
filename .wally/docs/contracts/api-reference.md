---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop_browser/__init__.py, src/octop_browser/tool_interface.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/record/daemon.py, pyproject.toml]
symbols: [__all__, _KNOWN_ACTIONS, _build_parser, _ACTION_ALIAS, _TOOLS, _ACTION_MAP, call_tool, RecordDaemon.dispatch]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md, contracts/api/browser-actions.md, contracts/api/python-api.md, contracts/api/cli.md, contracts/api/mcp-tools.md]
---

# 入向接口契约全集（Inbound API / MCP / CLI / Public SDK Reference）

本仓无 HTTP/REST 服务与 RPC 框架；对外入向接口为「Public SDK 导出 + 无状态 `browser_tool` 动作 + CLI 子命令树 + MCP Tools + 录制守护进程命令」五类。接口总数远超 20，故本页保留公共协议约定与**全量接口路由总表**，逐接口参数字典按业务分组拆到 `contracts/api/` 四个子页，严禁以省略方式带过未列出的接口。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 认证凭据提取 | 无鉴权层：本地库信任调用方；包入口由 `[project.scripts]` 绑定 `octop_browser.cli:main` | `pyproject.toml:49-50`、`src/octop_browser/cli.py:631-649` |
| 租户 / 资源归属校验 | 无租户体系；隔离单位是 `profile` 名，映射到独立 Chrome `--user-data-dir` | `src/octop_browser/tool_interface.py:93`、`src/octop_browser/profile.py:165-174` |
| 标准成功与错误包络 | 动作类统一 `ToolResult`（`success/content/error/metrics/metadata`）；CLI `--json` 输出 `model_dump(mode="json")`；MCP 返回单个 `TextContent` | `src/octop_browser/models.py:20-33`、`src/octop_browser/cli.py:502-511`、`src/octop_browser/mcp_server.py:476-479` |
| 命令归一名 | CLI 连字符命令经 `_ACTION_ALIAS` 映射为下划线动作名；MCP `browser_*` 经 `_ACTION_MAP` 映射到同一集合 | `src/octop_browser/cli.py:412-423`、`src/octop_browser/mcp_server.py:349-364` |
| 执行模式 | 全部为同步协程调用（无 202 异步队列 / SSE 流，MCP 的 SSE 仅传输层）；`install_browser` 是唯一流式聚合工具 | `src/octop_browser/cli.py:514-534`、`src/octop_browser/mcp_server.py:372-388` |
| 退出码约定 | 动作命令 `0` 成功 / `1` 失败；`record` 命令按 `data.get("ok", True)`；`replay run` 仅 `status=="passed"` 退 0 | `src/octop_browser/cli.py:531-534`、`:606-607`、`:623` |

## 2. 全量入向接口路由总表（Master Inbound Inventory）

### 2.1 Public SDK 导出（12 个，`src/octop_browser/__init__.py:15-28`）

| 分组 | 接口 / 符号 | 类型 | 逐接口契约页 |
|---|---|---|---|
| `python-api` | `BrowserSession`、`browser_tool`、`BrowserMode`、`OctopSettings`、`settings`、`ToolResult`、`ActionMetrics`、`TabInfo`、`InstallEvent`、`chromium_executable`、`ensure_chromium`、`install_chromium_stream` | 类 / 函数 / 类型 / 单例 / TypedDict | [`api/python-api.md`](api/python-api.md) |

### 2.2 `browser_tool` 动作白名单（20 个，`src/octop_browser/tool_interface.py:20-43`）

| 分组 | 精确 Action 名 | 数量 | Handler 符号 | 逐接口契约页 |
|---|---|---|---|---|
| 导航 | `navigate`、`go_back`、`go_forward`、`reload` | 4 | `BrowserSession.navigate/go_back/go_forward/reload`（`src/octop_browser/session.py:262-294`） | [`api/browser-actions.md`](api/browser-actions.md) |
| 页面读取 | `dom_tree`、`screenshot`、`wait`、`list_tabs` | 4 | `BrowserSession.dom_tree/screenshot/wait/list_tabs`（`src/octop_browser/session.py:300-371`、`:491-557`、`:799-869`） | [`api/browser-actions.md`](api/browser-actions.md) |
| 交互 | `click`、`type`、`fill`、`press`、`select`、`scroll`、`hover`、`eval_js` | 8 | `BrowserSession.click/type/fill/press/select/scroll/hover/eval_js`（`src/octop_browser/session.py:377-489`） | [`api/browser-actions.md`](api/browser-actions.md) |
| 标签与会话 | `new_tab`、`switch_tab`、`close_tab`、`close_session` | 4 | `BrowserSession.new_tab/switch_tab/close_tab` + `browser_tool` 特判（`src/octop_browser/tool_interface.py:125-161`） | [`api/browser-actions.md`](api/browser-actions.md) |

### 2.3 CLI 顶层命令（24 个，`src/octop_browser/cli.py:96-404`）

| 分组 | 精确命令 | 数量 | Handler 与源码锚点 | 逐接口契约页 |
|---|---|---|---|---|
| 安装与启动 | `install-browser`、`open`、`navigate` | 3 | `main`（`src/octop_browser/cli.py:637-643`）、`_run_action`（`:514-534`） | [`api/cli.md`](api/cli.md) |
| 页面与截图 | `dom-tree`、`screenshot`、`wait`、`eval-js` | 4 | `_run_action`（`src/octop_browser/cli.py:514-534`） | [`api/cli.md`](api/cli.md) |
| 交互 | `click`、`type`、`fill`、`press`、`select`、`scroll`、`hover` | 7 | `_run_action`（`src/octop_browser/cli.py:514-534`） | [`api/cli.md`](api/cli.md) |
| 历史与标签 | `go-back`、`go-forward`、`reload`、`new-tab`、`switch-tab`、`close-tab`、`list-tabs` | 7 | `_run_action`（`src/octop_browser/cli.py:514-534`）；前三者由循环注册（`:275-282`） | [`api/cli.md`](api/cli.md) |
| 会话与编排 | `close-session`、`record`、`replay` | 3 | `close-session` 走动作；`record`/`replay` 走 `_run_record` / `_run_replay`（`src/octop_browser/cli.py:537-623`） | [`api/cli.md`](api/cli.md) |

`record` 的 10 个子命令：`doctor`、`daemon-start`、`daemon-stop`、`status`、`stop`、`start`、`list`、`show`、`generate-steps`、`generate-skill`（`src/octop_browser/cli.py:323-388`）；`replay` 的 1 个子命令：`run`（`:393-402`）。全部逐项参数见 [`api/cli.md`](api/cli.md)。

### 2.4 MCP Tools（25 个，`src/octop_browser/mcp_server.py:24-347`）

| 分组 | 精确 Tool 名 | 数量 | 分发锚点 | 逐接口契约页 |
|---|---|---|---|---|
| 浏览器动作 | `browser_navigate`、`browser_dom_tree`、`browser_screenshot`、`browser_click`、`browser_type`、`browser_eval_js`、`browser_fill`、`browser_press`、`browser_wait`、`browser_new_tab`、`browser_switch_tab`、`browser_close_tab`、`browser_list_tabs`、`browser_close_session`、`browser_open` | 15 | `_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）、`call_tool`（`:459-479`） | [`api/mcp-tools.md`](api/mcp-tools.md) |
| 录制 | `browser_record_doctor`、`browser_record_start`、`browser_record_stop`、`browser_record_status`、`browser_record_list`、`browser_record_show`、`browser_record_generate_steps`、`browser_record_generate_skill` | 8 | `call_tool`（`src/octop_browser/mcp_server.py:395-450`） | [`api/mcp-tools.md`](api/mcp-tools.md) |
| 回放与安装 | `browser_replay_run`、`install_browser` | 2 | `call_tool`（`src/octop_browser/mcp_server.py:451-457`）、`_handle_install_browser`（`:372-388`） | [`api/mcp-tools.md`](api/mcp-tools.md) |

### 2.5 录制守护进程命令（5 个，`src/octop_browser/record/daemon.py:39-91`）

| 精确 `command` 值 | 数量 | 请求 / 响应字典契约 |
|---|---|---|
| `ping`、`start`、`stop`、`status`、`shutdown` | 5 | [`integrations/downstream/record-daemon.md`](../integrations/downstream/record-daemon.md) 第 3–4 节逐键展开 |

## 3. 逐接口入参 / 出参精确契约（Endpoint Schemas）

- **动作级参数字典**（20 个 Action 的 kwargs、默认值、校验约束与出参结构）：[`api/browser-actions.md`](api/browser-actions.md)。
- **Public SDK 签名**（12 个导出的类型、`BrowserSession.create` 参数优先级、模型字段、钩子事件）：[`api/python-api.md`](api/python-api.md)。
- **CLI 参数**（24 顶层 + 10 `record` + 1 `replay`，含 `--profile` / `--json` / `--headed` / `--headless` / `--auto` 与各命令专属 flag）：[`api/cli.md`](api/cli.md)。
- **MCP `inputSchema`**（25 个 Tool 的 `properties` / `required` / `enum` / `default`）：[`api/mcp-tools.md`](api/mcp-tools.md)。

跨页字段变形链见 [参数映射矩阵](../integrations/topology-and-mapping.md)；错误分支与错误字面量见 [错误码字典](error-codes.md)；环境变量与开关见 [配置手册](configuration.md)。

## 4. 接口清单维护约定

新增动作、命令、工具或 SDK 导出时，必须同时更新本页总表、四个分组子页与 [参数映射矩阵](../integrations/topology-and-mapping.md)；错误分支同步登记到 [错误码字典](error-codes.md)。
