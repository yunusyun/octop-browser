---
kind: component
scope: ui-and-cli
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/mcp_server.py, pyproject.toml, src/octop_browser/tool_interface.py]
symbols: [_build_parser, _ACTION_ALIAS, _action_kwargs, _run_action, _run_record, _run_replay, main, _TOOLS, _ACTION_MAP, list_tools, call_tool, _handle_install_browser, _main]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [contracts/api/cli.md, contracts/api/mcp-tools.md, architecture/api-service.md]
---

# 前端交互与 CLI / MCP 接入组件（UI & CLI）

本仓无浏览器前端与构建步骤，交互层由两套纯 Python 入口组成：`argparse` 命令树（`octop-browser`）与 MCP `Server("octop-browser")`（默认 stdio，可选 SSE HTTP）。两者都只做协议解析、参数整形与输出渲染，实际动作一律委托 `browser_tool`，不直接触碰 CDP。安装入口由 `pyproject.toml:49-50` 的 `[project.scripts]` 绑定。

## 1. 命令树与子命令分发表

| CLI 命令 / MCP Tool 前缀 | 挂载容器或入口函数 | 源码锚点（`路径:行号`） | 核心交互闭环 | 历史兼容 / 未挂载备注 |
|---|---|---|---|---|
| 顶层 `--version` | `_package_version` | `src/octop_browser/cli.py:47-52`、`:111-116` | 读取 `importlib.metadata.version("octop-browser")`，找不到返回 `"unknown"` | — |
| 动作子命令组（24 个顶层命令） | `_build_parser` | `src/octop_browser/cli.py:96-404` | `_ACTION_ALIAS` 归一 → `_action_kwargs` 组装 kwargs → `_run_action` | `go-back` / `go-forward` / `reload` 由 `:275-282` 循环注册 |
| `record` 子命令组（10 个） | `_run_record` | `src/octop_browser/cli.py:319-388`、`:537-607` | `RecordController` / `ensure_daemon` / `send_request` / `RecordingStore` | `record start --duration>0` 走进程内会话，否则走 daemon |
| `replay run` | `_run_replay` | `src/octop_browser/cli.py:390-402`、`:610-623` | `--input key=value` 解析为 dict → `ReplayRunner.run` | 仅 `run` 一个子命令 |
| MCP `list_tools` | `@app.list_tools()` | `src/octop_browser/mcp_server.py:367-369` | 返回 `_TOOLS` 全量 25 个 `Tool` 定义 | — |
| MCP `call_tool` | `@app.call_tool()` | `src/octop_browser/mcp_server.py:391-479` | 前置分流 record/replay/install，其余走 `_ACTION_MAP` | `browser_open` 特殊用 `urls` 参数（`src/octop_browser/mcp_server.py:464-473`） |
| MCP SSE HTTP 服务 | `_main` | `src/octop_browser/mcp_server.py:482-530` | `MCP_PORT` 存在时挂 `/sse` 与 `/messages/` 两条路由 | 未设 `MCP_PORT` 时走 `stdio_server()`（`:526-530`） |

## 2. 状态容器与动作委托机制

- **CLI 状态**：`argparse.Namespace` 由 `_build_parser().parse_args(argv)` 生成（`src/octop_browser/cli.py:634-635`）；`_add_common_args` 注入 `--profile`（默认 `"default"`）与 `--json`（`:55-67`），`_add_mode_args` 注入互斥的 `--headed` / `--headless` / `--auto`（`:70-93`），二者只在每个 profile 首次调用时生效。
- **MCP 全局状态**：`app = Server("octop-browser")`（`src/octop_browser/mcp_server.py:22`）、`_TOOLS`（`:24-347`）与 `_ACTION_MAP`（`:349-364`）均为模块级常量，导入时即注册，故 `mcp` 版本上界被锁在 `<3`（`pyproject.toml:28-30`）。
- **动作委托表**：CLI 侧 `_ACTION_ALIAS`（`src/octop_browser/cli.py:412-423`）把连字符命令映射为下划线动作名；MCP 侧 `_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）把 `browser_*` 工具名映射为同一批动作名；`open` 命令在 CLI 与被特殊改为 `list_tabs`（`src/octop_browser/cli.py:520-521`、`src/octop_browser/mcp_server.py:464-473`）。
- **跨模块通信**：`record` / `replay` 命令不经 `browser_tool` 的常规动作路径，而是直接调用 `RecordController` / `ReplayRunner`（`src/octop_browser/cli.py:537-623`）；MCP 的 `browser_record_*` 与 `browser_replay_run` 同理（`src/octop_browser/mcp_server.py:395-457`），详见 [`record-replay-engine`](record-replay-engine.md)。

## 3. 输出渲染与动作 → 后端绑定矩阵

| UI / CLI / MCP 入口 | 处理函数（`路径:行号`） | 调用的后端接口 | 异步反馈机制 |
|---|---|---|---|
| 全部动作命令 | `_format_result`（`src/octop_browser/cli.py:502-511`） | `browser_tool`（`src/octop_browser/cli.py:523-525`） | `--json` 输出 `ToolResult.model_dump(mode="json")`；否则成功打印 `content` 到 stdout，失败打印 `ERROR:` 到 stderr，退出码 0/1（`src/octop_browser/cli.py:531-534`） |
| `install-browser` | `main` 特判（`src/octop_browser/cli.py:637-643`） | `chromium_executable` / `ensure_chromium` | 幂等：已有二进制直接打印路径退出 0 |
| `record` 全部子命令 | `_run_record`（`src/octop_browser/cli.py:537-607`） | daemon / `RecordController` / `RecordingStore` | 统一 `{"ok": bool, ...}` 字典 + `json.dumps(indent=2)`；`ok=False` 退出码 1（`:606-607`） |
| `replay run` | `_run_replay`（`src/octop_browser/cli.py:610-623`） | `ReplayRunner.run` | `status == "passed"` 才退出 0（`:623`） |
| MCP 全部工具 | `call_tool`（`src/octop_browser/mcp_server.py:391-479`） | `browser_tool` / record / replay / install | 返回单个 `TextContent(type="text")`，失败前缀 `ERROR: `（`:477-479`） |
| MCP `install_browser` | `_handle_install_browser`（`src/octop_browser/mcp_server.py:372-388`） | `install_chromium_stream()` | 聚合 `log` 事件，末行汇总 `OK` 或 `FAILED: <error>` |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **新增 CLI 命令**：在 `_build_parser`（`src/octop_browser/cli.py:96-404`）注册子命令 → 在 `_action_kwargs`（`:426-499`）补参数整形 → 若有别名补 `_ACTION_ALIAS`（`:412-423`）→ 同步 [`contracts/api/cli.md`](../contracts/api/cli.md) 全量表与 `tests/unit/test_cli.py`。
2. **新增 MCP Tool**：在 `_TOOLS`（`src/octop_browser/mcp_server.py:24-347`）追加 `Tool(inputSchema=...)` → 在 `call_tool`（`:391-479`）补分发分支 → 若映射到动作，补 `_ACTION_MAP`（`:349-364`）→ 同步 [`contracts/api/mcp-tools.md`](../contracts/api/mcp-tools.md) 与 `tests/unit/test_mcp_server.py`；`inputSchema` 不得放入 `BROWSER_USE_*` 环境变量（应走客户端 `mcpServers.<name>.env`）。
3. **输出包络变更**：`_format_result`（`src/octop_browser/cli.py:502-511`）与 MCP 文本拼装（`src/octop_browser/mcp_server.py:476-479`）同时依赖 `ToolResult` 字段（`src/octop_browser/tool_interface.py:10` 导入），改模型必须双端回归。
4. **命令别名漂移**：`_ACTION_ALIAS` 与 `_ACTION_MAP` 必须与 `browser_tool` 的 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）保持同一动作名集合，否则出现「CLI 可用但 MCP 报 Unknown tool」的静默分叉。
5. **必跑回归**：`pytest tests/unit/test_cli.py tests/unit/test_mcp_server.py tests/unit/test_tool_interface.py -q`；命令行精确用法见 [构建与单测映射](../operations/dev-and-test.md)。

以上锚点均取自当前工作树字面源码，修改前须按 `路径:行号` 回读核验。
