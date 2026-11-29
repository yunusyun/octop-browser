---
kind: api-contract
scope: browser-actions
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/actions/js_eval.py, src/octop_browser/dom/builder.py]
symbols: [browser_tool, _KNOWN_ACTIONS, BrowserSession.navigate, BrowserSession.dom_tree, BrowserSession.click, screenshot, eval_js, press_key, select_value, DOMBuilder.build, DOMLevel]
upstream: [contracts/api-reference.md, architecture/api-service.md]
downstream: [integrations/downstream/chrome-cdp.md, contracts/error-codes.md]
---

# 浏览器动作参数字典（20 个 `browser_tool` Action）

`browser_tool(action, profile="default", headless=None, mode=None, urls=None, **kwargs)`（`src/octop_browser/tool_interface.py:91-98`）是本仓唯一动作分发入口；动作名白名单 `_KNOWN_ACTIONS` 共 20 个（`:20-43`），经 `getattr(sess, action)(**kwargs)` 落到 `BrowserSession` 同名方法（`:179-181`）。本页逐一列出全部 20 个动作的入参、默认值与出参，无省略。

## 1. 公共入参与统一出参

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| 函数参数 | `action` | `str` | 是 | 必须在 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`），否则 `_error_result("Unknown action ...")`（`:120-123`） | 决定 `getattr` 目标方法 |
| 函数参数 | `profile` | `str` | 否 | `"default"` | `_registry` 键；映射到 Chrome `--user-data-dir`（`src/octop_browser/profile.py:165-174`） |
| 函数参数 | `headless` | `bool \| None` | 否 | `None`；仅首次调用生效，优先级最高（`src/octop_browser/session.py:229-235`） | 覆盖 `--headless=new` |
| 函数参数 | `mode` | `BrowserMode \| None` | 否 | `None`；枚举 `auto`/`headed`/`headless`（`src/octop_browser/mode.py:21`） | 仅首次调用生效 |
| 函数参数 | `urls` | `list[str] \| None` | 否 | `None` | 首个 URL `navigate`，其余 `new_tab(force_new=True)`（`src/octop_browser/tool_interface.py:170-177`） |
| `**kwargs` | 各动作专属参数 | — | — | `TypeError` 被捕获转成 `_error_result("Invalid parameters for '<action>': ...")`（`:183-184`） | 原样传给会话方法 |

- **统一出参**：全部 20 个动作返回 `ToolResult`（`src/octop_browser/models.py:20-33`），字段 `success` / `content` / `error` / `metrics` / `metadata`；`metrics` 为 `ActionMetrics`（`:10-17`）。`close_session` 由分发层特判构造（`src/octop_browser/tool_interface.py:152-161`）。
- **统一错误包络**：会话创建失败返回 `Failed to create session: <exc>`（`:167-168`）；断线错误自动重连一次，再失败返回 `str(exc)`（`:185-212`）。

## 2. 逐动作入参 / 出参精确契约（全部 20 个）

| # | `action` | 入参（类型 / 默认值 / 约束） | Handler（`路径:行号`） | 出参 `content` 形态 | 关键错误分支 |
|---|---|---|---|---|---|
| 1 | `navigate` | `url: str`（必填，来自 CLI 位置参数 `src/octop_browser/cli.py:142`） | `src/octop_browser/session.py:262` → `src/octop_browser/actions/navigate.py:25` | `"Navigated to <url>"` | `errorText` 非空 → `Navigation failed for <url>: <errorText>`（`src/octop_browser/actions/navigate.py:38-45`） |
| 2 | `go_back` | 无 | `src/octop_browser/session.py:272` → `src/octop_browser/actions/navigate.py:60` | `"Navigated back"` | CDP 异常由 `browser_tool` 兜底 |
| 3 | `go_forward` | 无 | `src/octop_browser/session.py:280` → `src/octop_browser/actions/navigate.py:70` | `"Navigated forward"` | 同上 |
| 4 | `reload` | 无 | `src/octop_browser/session.py:288` → `src/octop_browser/actions/navigate.py:80` | `"Page reloaded"` | 同上 |
| 5 | `dom_tree` | `level: DOMLevel = "interactive"`；枚举 `minimal`/`interactive`/`full`/`structured`（`src/octop_browser/dom/builder.py:10`） | `src/octop_browser/session.py:300` | 四级文本之一；`structured` 为 JSON 字符串 | 未知 level → `ValueError("Unknown DOM level: ...")`（`src/octop_browser/dom/builder.py:184`）；CDP 异常 → `success=False`（`src/octop_browser/session.py:335-344`） |
| 6 | `screenshot` | `crop: bool=False`（保留参数，无独立效果）；`element_ref: str\|None=None`；`full_page: bool=False`；`path: str\|None=None` | `src/octop_browser/session.py:348` → `src/octop_browser/actions/capture.py:87` | PNG 绝对路径字符串；`metadata` 含 8 键 | ref 未命中 → `Ref '<r>' not found. Call dom_tree() first.`（`src/octop_browser/actions/capture.py:133-135`）；空 `data` → `Page.captureScreenshot returned empty data`（`:176`） |
| 7 | `click` | `ref: str\|None=None`；`selector: str\|None=None`；`x: int\|None=None`；`y: int\|None=None` | `src/octop_browser/session.py:377` → `src/octop_browser/actions/interact.py:63` | `"Clicked <desc> at (x, y)"` | 三者皆空 → `ValueError("Must provide ref, selector, or (x, y)")`（`src/octop_browser/actions/interact.py:60`）；selector 无匹配 → `CDPSessionError`（`:55`） |
| 8 | `type` | `text: str`（必填）；`ref`/`selector` 可选 | `src/octop_browser/session.py:396` → `src/octop_browser/actions/interact.py:92` | `"Typed <N> character(s)"` | ref/selector 解析失败同上 |
| 9 | `fill` | `text: str`（必填）；`ref`/`selector` 可选 | `src/octop_browser/session.py:416` → `src/octop_browser/actions/interact.py:167` | `"Filled <N> character(s)"` | 同上 |
| 10 | `press` | `key: str`（必填）；映射表仅含 Enter/Tab/Escape/Backspace，其余回退原值（`src/octop_browser/actions/interact.py:209-214`） | `src/octop_browser/session.py:436` → `src/octop_browser/actions/interact.py:206` | `"Pressed <key>"` | 无 |
| 11 | `select` | `value: str`（必填）；`ref`/`selector` 至少一个（否则 `ValueError("Must provide ref or selector")`，`src/octop_browser/actions/interact.py:270`） | `src/octop_browser/session.py:442` → `src/octop_browser/actions/interact.py:226` | `"Selected <value>"` | `objectId` 为空 → `Could not resolve ref '<r>'.`（`:242`） |
| 12 | `scroll` | `direction: str = "down"`（枚举 `up`/`down`/`left`/`right`，`src/octop_browser/cli.py:255-257`）；`amount: int = 300` | `src/octop_browser/session.py:462` → `src/octop_browser/actions/interact.py:112` | `"Scrolled <direction> by <amount>px"` | 无 |
| 13 | `hover` | `ref: str`（必填） | `src/octop_browser/session.py:473` → `src/octop_browser/actions/interact.py:141` | `"Hovered over ref=<r> at (x, y)"` | ref 未命中 → `CDPSessionError`（`src/octop_browser/actions/interact.py:150`） |
| 14 | `eval_js` | `expression: str`（必填） | `src/octop_browser/session.py:485` → `src/octop_browser/actions/js_eval.py:12` | 序列化 JSON 字符串 / dict / `"null"` | JS `subtype=="error"` → `description` 或 `Unknown JS error`（`src/octop_browser/actions/js_eval.py:28-40`） |
| 15 | `wait` | `url_contains: str\|None=None`；`text: str\|None=None`；`selector: str\|None=None`；`timeout_ms: int = 10000` | `src/octop_browser/session.py:491` | `"Wait condition satisfied"` | 超时 → `Timeout waiting for condition`（`src/octop_browser/session.py:501`、`:548`） |
| 16 | `new_tab` | `url: str\|None=None`；`force_new: bool=False`（`BrowserSession.new_tab` 内部参数，`src/octop_browser/session.py:563`） | `src/octop_browser/session.py:563` | `targetId` 字符串；`metadata.target_id` | 导航失败 → 回滚关掉新 target（`:614-630`、`:658-673`） |
| 17 | `switch_tab` | `tab_id: str`（必填） | `src/octop_browser/session.py:735` | `"Activated tab <tab_id>"` | 目标不存在 → `RuntimeError(f"No page target found for tab {tab_id}")`（`:133-134`） |
| 18 | `close_tab` | `tab_id: str\|None=None` | `src/octop_browser/session.py:766` | `"Closed tab <id>"` 或 `"No tab_id supplied; nothing to close."` | 无 |
| 19 | `list_tabs` | 无 | `src/octop_browser/session.py:799` | 多行 `[tab_id] title — url` 或 `"(no open tabs)"`；`metadata.tabs` | `/json` 请求异常 → `success=False`（`:858-867`） |
| 20 | `close_session` | `kill: bool = False`（仅此一个额外键，残留 kwargs 报 `Invalid parameters`） | `src/octop_browser/tool_interface.py:125-161` | `"Session '<profile>' closed."` | 无；幂等 |

## 3. DOM 级别与截图 metadata 子契约

| `dom_tree(level)` | 输出构造（`路径:行号`） | `content` 结构与 `estimated_tokens` |
|---|---|---|
| `minimal` | `src/octop_browser/dom/builder.py:298-302` | `Page: <url> \| "<title>"` + 交互元素计数；`len(content)//4` |
| `interactive` | `src/octop_browser/dom/builder.py:304-335` | 逐行 `[ref=<r>] <tag> ...`；默认级别 |
| `full` | `src/octop_browser/dom/builder.py:337-357` | 结构标签缩进 + 交互元素 |
| `structured` | `src/octop_browser/dom/builder.py:359-399` | JSON：`{"url": ..., "title": ..., "elements": [{"ref","tag","role","node_id", ...}]}` |

`screenshot` 的 `ToolResult.metadata` 固定 8 键（`src/octop_browser/actions/capture.py:206-215`）：`path`、`url`、`title`、`full_page`（`bool(full_page and element_ref is None)`）、`element_ref`、`width`、`height`、`size_kb`；`element_ref` 优先级高于 `full_page`（`:130-150`）。`list_tabs` 的 `metadata.tabs` 为 `TabInfo` 四键的字典列表（`src/octop_browser/session.py:846-856`）。

## 4. 共变耦合与新增动作清单（Agent Co-Change Playbook）

1. 在 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）登记动作名 → 在 `BrowserSession` 新增同名 async 方法（`src/octop_browser/session.py`）。
2. 补 `src/octop_browser/cli.py:412-423` 的 `_ACTION_ALIAS` 与 `src/octop_browser/cli.py:426-499` 的 `_action_kwargs`；补 `src/octop_browser/mcp_server.py:24-347` 的 `Tool` 与 `:349-364` 的 `_ACTION_MAP`。
3. 新增 CDP 动作须在 `actions/*.py` 组 `params` 并同步 [`chrome-cdp.md`](../../integrations/downstream/chrome-cdp.md) 字典表；导航类动作必须调 `RefCache.invalidate()`（`src/octop_browser/dom/refs.py:23-25`）。
4. 更新本页 20 行全量表与 [`api-reference.md`](../api-reference.md) 的路由总表，跑 `pytest tests/unit/test_tool_interface.py tests/unit/test_cli.py tests/unit/test_mcp_server.py -q`。

以上参数 100% 取自当前工作树字面源码；错误字面量见 [错误码字典](../error-codes.md)，修改前须按 `路径:行号` 回读核验。
