---
kind: component
scope: api-service
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/hooks.py, src/octop_browser/models.py, src/octop_browser/mode.py]
symbols: [browser_tool, _KNOWN_ACTIONS, _get_or_create_session, BrowserSession, _InternalCDPSession, HooksMixin, _fire, _record, ToolResult, normalize_mode]
upstream: [contracts/api-reference.md, architecture/ui-and-cli.md]
downstream: [architecture/core-engine.md, architecture/data-and-adapter.md, contracts/api/browser-actions.md]
---

# 无状态分发与会话编排组件（API Service）

本组件是三种对外入口的唯一收敛点：`browser_tool` 按 `profile` 惰性复用 `BrowserSession`，把 20 个动作名动态映射到会话方法并统一返回 `ToolResult`；`BrowserSession` 混入 `HooksMixin` 累积计量。框架为纯 asyncio，无 Web 路由与鉴权层，无鉴权守门（信任本地调用方）。

## 1. 请求处理洋葱链（Middleware & Dispatch Call Tree）

```text
Incoming (CLI / MCP / Python 调用) -> src/octop_browser/tool_interface.py:91 browser_tool(action, profile, mode, urls, **kwargs)
  ├─ [1. whitelist] action in _KNOWN_ACTIONS (tool_interface.py:20-43, :120-123)
  │    └─ 否 -> _error_result("Unknown action '<x>'. Valid: [...]") (tool_interface.py:46-54)
  ├─ [2. special] action == "close_session" (tool_interface.py:125-161)
  │    ├─ kwargs 非空且除 kill 外 -> _error_result("Invalid parameters")
  │    ├─ _registry.pop(profile) -> sess.close(kill=kill)
  │    └─ 无会话且 kill=True 且未设 cdp_ws_url -> ProfileManager + terminate_browser
  ├─ [3. lazy-session] _get_or_create_session (tool_interface.py:57-68)
  │    └─ BrowserSession.create(profile, headless, mode, urls) (session.py:198-250)
  ├─ [4. urls] 已存在会话时首个 url -> navigate，其余 -> new_tab(force_new=True) (tool_interface.py:170-177)
  ├─ [5. execute] method = getattr(sess, action); await method(**kwargs) (tool_interface.py:179-181)
  │    ├─ [before_action] _fire({"action":..., "params":...}) (hooks.py:45-53)
  │    ├─ [core] 动作体 -> CDPClient.send / DOMBuilder (session.py:262-869)
  │    └─ [_record] 累加计数 + after_action / action_error (session.py:895-903)
  ├─ [6. TypeError] -> _error_result("Invalid parameters for '<action>': ...") (tool_interface.py:183-184)
  └─ [7. reconnect] CDPSessionError("not connected"/"connection lost") -> _drop_session + 重建 + 重试一次 (tool_interface.py:83-88, :185-210)
```

## 2. 动作分组与并发执行模型表

| 路由组前缀 | 端点数 | 鉴权依赖 | 执行模型（直出 / 后台 task / 子进程） | 关联缓存失效动作 | 下游模块 |
|---|---|---|---|---|---|
| 导航类 `navigate` / `go_back` / `go_forward` / `reload` | 4 | 无（本地库） | 协程直出 + `Page.loadEventFired` 等待上限 5s（`src/octop_browser/actions/navigate.py:13`） | 必须 `RefCache.invalidate()`（`src/octop_browser/actions/navigate.py:28`、`:63`、`:73`、`:83`） | [`core-engine`](core-engine.md) |
| 页面读取类 `dom_tree` / `screenshot` / `list_tabs` / `wait` | 4 | 无 | `CDPClient.send` 同步等待；`wait` 内部 0.25s 轮询至 `timeout_ms`（`src/octop_browser/session.py:491-557`） | `dom_tree` 重写 ref 映射 | [`core-engine`](core-engine.md) |
| 交互类 `click` / `type` / `fill` / `press` / `select` / `scroll` / `hover` / `eval_js` | 8 | 无 | 逐字符 / 逐事件 `Input.dispatch*` 串行下发（`src/octop_browser/actions/interact.py:63-273`） | 无（依赖既有 ref） | [`core-engine`](core-engine.md) |
| 标签类 `new_tab` / `switch_tab` / `close_tab` / `close_session` | 4 | 无 | `Target.createTarget` / `switch_to_target` 重连 WebSocket（`src/octop_browser/session.py:563-797`） | `switch_to_target` 调 `RefCache.invalidate()`（`src/octop_browser/session.py:141`） | [`core-engine`](core-engine.md)、[`data-and-adapter`](data-and-adapter.md) |

> 逐动作入参 / 出参字段字典统一查 [`contracts/api/browser-actions.md`](../contracts/api/browser-actions.md)，本表只描述架构执行特征。

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `src/octop_browser/tool_interface.py` | `_KNOWN_ACTIONS`（`:20-43`）、`_error_result`（`:46-54`）、`_get_or_create_session`（`:57-68`）、`_drop_session`（`:71-80`）、`browser_tool`（`:91-212`） | 白名单、惰性会话注册表 `_registry`（`:17`）、断线重连、统一错误包络 |
| `src/octop_browser/session.py` | `_InternalCDPSession`（`:33-172`）、`BrowserSession`（`:174-903`）、`create`（`:198-250`）、`_record`（`:895-903`）、`metrics_summary`（`:875-881`） | 对外 async API、CDP 连接装配、20 个动作方法、计量汇总 |
| `src/octop_browser/hooks.py` | `_VALID_EVENTS`（`:14-16`）、`HooksMixin.on`（`:27-43`）、`_fire`（`:45-53`） | 事件注册与触发；回调异常仅 `logger.exception`，不阻断动作 |
| `src/octop_browser/models.py` | `ActionMetrics`（`:10-17`）、`ToolResult`（`:20-33`）、`TabInfo`（`:36-42`） | 成功/失败包络与指标；`content` 可为 `str` 或 `dict` |
| `src/octop_browser/mode.py` | `normalize_mode`（`:26-40`）、`resolve_headless`（`:55-75`） | 三态模式校验与 `--headless=new` 布尔决议，`BrowserSession.create` 在 `:229-235` 调用 |

## 4. 上下游调用关系

- **上游调用方**：CLI `_run_action`（`src/octop_browser/cli.py:514-534`）、MCP `call_tool`（`src/octop_browser/mcp_server.py:391-479`）、宿主 Python 代码经 `src/octop_browser/__init__.py:13` 导入 `browser_tool`；录制回放引擎 `ReplayRunner`（`src/octop_browser/record/replay.py:56`）也把本组件当作动作执行底座。
- **下游被调模块**：仓内 [`core-engine`](core-engine.md)（`CDPClient` / `DOMBuilder` / `actions/*`）、[`data-and-adapter`](data-and-adapter.md)（`ProfileManager` / `OctopSettings`）、[`async-job-worker`](async-job-worker.md)（`BrowserIdleController`）；外部封装详见 [上下游集成总览](../integrations/index.md)。

## 5. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. **新增动作**：在 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）登记字面量 → 在 `BrowserSession` 新增同名 async 方法（`src/octop_browser/session.py`）→ 补 `src/octop_browser/cli.py:412-423` 的 `_ACTION_ALIAS` 或命令分支 + `src/octop_browser/cli.py:426-499` 的 `_action_kwargs` → 补 `src/octop_browser/mcp_server.py:24-347` 的 `Tool` 与 `:349-364` 的 `_ACTION_MAP` → 更新 [`contracts/api-reference.md`](../contracts/api-reference.md) 全量清单。
2. **动作返回结构变更**：`ToolResult`（`src/octop_browser/models.py:20-33`）字段增删会同时影响 `_format_result`（`src/octop_browser/cli.py:502-511`）、MCP 文本拼装（`src/octop_browser/mcp_server.py:476-479`）与回放报告字段（`src/octop_browser/record/replay.py:56-63`）。
3. **钩子事件变更**：`_VALID_EVENTS`（`src/octop_browser/hooks.py:14-16`）与 `_record` 的触发点（`src/octop_browser/session.py:895-903`）必须同步；新增事件需确认 `page_navigated` 仍为预留态，见 [高危雷区](../operations/pitfalls-and-adr.md)。
4. **会话解析变更**：`BrowserSession.create` 的模式优先级（`src/octop_browser/session.py:229-235`）与 `normalize_mode`（`src/octop_browser/mode.py:26-40`）联动，改后必跑 `pytest tests/unit/test_mode.py tests/unit/test_settings.py tests/unit/test_tool_interface.py -q`。
5. **断线重连变更**：`_is_disconnected_error`（`src/octop_browser/tool_interface.py:83-88`）依赖 `CDPSessionError` 字面量 `not connected` / `connection lost`（`src/octop_browser/cdp/client.py:84`、`:176`），改错误文案必须同步，详见 [错误码字典](../contracts/error-codes.md)。

以上锚点均取自当前工作树字面源码，修改前须按 `路径:行号` 回读核验。
