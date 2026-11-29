---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [src/octop_browser/session.py, src/octop_browser/dom/builder.py, src/octop_browser/dom/refs.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py]
symbols: [BrowserSession.dom_tree, BrowserSession.click, BrowserSession.wait, DOMBuilder.build, RefCache.invalidate, _make_ref, navigate, _resolve_coords, screenshot, _LOAD_EVENT_TIMEOUT_SECONDS]
upstream: [business/index.md, contracts/api/browser-actions.md]
downstream: [integrations/downstream/chrome-cdp.md, architecture/core-engine.md, business/domain-models/tool-result-and-metrics.md]
---

# `WF-02` · 页面动作与 DOM 交互

触发条件：`WF-01` 已建立会话后，任一页面类动作被调用（导航、DOM 输出、交互、截图、等待）。同步执行；核心产物是 `ToolResult`，并把交互元素写入 `RefCache` 形成「先 `dom_tree` 拿 ref、再按 ref 点选」的 Agent 闭环。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: browser_tool(action="dom_tree", level=...) -> src/octop_browser/tool_interface.py:179-181
  └─ BrowserSession.dom_tree(level) -> src/octop_browser/session.py:300
       ├─ [before_action] _fire({"action":"dom_tree","params":{"level":level}}) (session.py:302-304)
       ├─ CDPClient.send("DOM.getDocument", {"depth": -1}) -> doc["root"] (session.py:306-307)
       ├─ CDPClient.send("Runtime.evaluate", {"expression": 页面信息JS, "returnByValue": True}) (session.py:308-316)
       │    └─ json.loads(info.get("result", {}).get("value", "{}")) -> url / title
       ├─ DOMBuilder(dom=root, url, title, ref_cache).build(level) (session.py:320-326)
       │    ├─ _walk：is_interactive = tag in _INTERACTIVE_TAGS or role in _INTERACTIVE_ROLES (dom/builder.py:223)
       │    │    ├─ [if tag=="a" and not href] is_interactive=False (dom/builder.py:225-226)
       │    │    └─ _make_ref(tag, counter) + ref_cache.store(ref, node["nodeId"]) (dom/builder.py:229-230)
       │    ├─ [level=="minimal"] _build_minimal (dom/builder.py:176-177)
       │    ├─ [level=="interactive"] _build_interactive (:178-179)
       │    ├─ [level=="full"] _build_full (:180-181)
       │    ├─ [level=="structured"] _build_structured (:182-183)
       │    └─ [else] raise ValueError(f"Unknown DOM level: {level!r}") (:184)
       ├─ estimated_tokens = len(content) // 4 (session.py:327)
       └─ _record(result) -> after_action / action_error (session.py:895-903)

Trigger: browser_tool(action="click", ref="btn_1")
  └─ BrowserSession.click -> src/octop_browser/session.py:377-394
       └─ interact._resolve_coords (src/octop_browser/actions/interact.py:32-60)
            ├─ [if ref] ref_cache.lookup(ref) -> None 则 raise CDPSessionError("Ref '<r>' not found. Call dom_tree() first.") (:41-46)
            ├─ [elif selector] DOM.getDocument({"depth":0}) + DOM.querySelector (:47-57)
            ├─ [elif x,y] 直接返回坐标 (:58-59)
            └─ [else] raise ValueError("Must provide ref, selector, or (x, y)") (:60)
       -> DOM.getBoxModel({"nodeId"}) -> model["content"] 求中心 (interact.py:21-29)
       -> 两次 Input.dispatchMouseEvent(mousePressed / mouseReleased) (interact.py:74-84)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝 / 降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| DOM 级别校验 | `DOMBuilder.build`（`src/octop_browser/dom/builder.py:160-184`） | `level` 必须属 `minimal/interactive/full/structured` | 未知值抛 `ValueError("Unknown DOM level: ...")` | 无 |
| 交互节点判定 | `_walk`（`src/octop_browser/dom/builder.py:223-226`） | `tag in _INTERACTIVE_TAGS or role in _INTERACTIVE_ROLES`；`a` 无 `href` 强制 `False` | 命中才发 ref 并写入 `RefCache` | 新增 `ref → nodeId` 映射 |
| 跳过节点判定 | `_walk`（`src/octop_browser/dom/builder.py:200-215`） | `tag in _SKIP_TAGS`（script/style/svg/head/html/#document 等 10 个） | 仍递归子节点，但不产出 ref 或结构行 | 无 |
| 文本截断 | `_subtree_text`（`src/octop_browser/dom/builder.py:80-94`） | `limit=300`；拼接长度超过即停止遍历 | 超长文本截断，控制输出 token | 无 |
| 导航等待 | `navigate`（`src/octop_browser/actions/navigate.py:46-49`） | `asyncio.wait_for(load_event, timeout=_LOAD_EVENT_TIMEOUT_SECONDS=5.0)` | 超时 `pass` 仍返回成功 | `RefCache.invalidate()` 已先执行（`:28`） |
| 导航错误 | `navigate`（`src/octop_browser/actions/navigate.py:37-45`） | `if errorText:` | `ToolResult(success=False, error="Navigation failed for <url>: <errorText>")` | 无 |
| ref 未命中 | `_resolve_coords`（`src/octop_browser/actions/interact.py:41-46`） | `node_id is None` | 抛 `CDPSessionError`，上层收成 `ToolResult(error=...)` | 无 |
| selector 未命中 | `_resolve_coords`（`src/octop_browser/actions/interact.py:53-55`） | `if not node_id` | 抛 `CDPSessionError(f"Selector '<s>' matched no elements.")` | 无 |
| 等待条件 | `BrowserSession.wait`（`src/octop_browser/session.py:491-557`） | `deadline = monotonic() + max(timeout_ms,0)/1000`；每 0.25s 轮询（`:544`） | 条件齐备返回 `"Wait condition satisfied"`；超时返回 `error="Timeout waiting for condition"` | 无 |
| token 估算 | `src/octop_browser/session.py:327`、`:840` | `len(content) // 4` | 统一口径，`dom_nodes_scanned` 多数动作固定 0 或 1 | 累加进 `metrics_summary` |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> empty: 新会话 / 导航后 invalidate
    empty --> populated: dom_tree 扫描并 store ref
    populated --> populated: click/type/fill/hover 按 ref 消费
    populated --> stale: navigate/go_back/go_forward/reload/switch_to_target
    stale --> empty: invalidate 清空
    populated --> [*]: 会话关闭
```

- **不可违反的业务不变量**：任何跨文档导航必须先 `RefCache.invalidate()`（`src/octop_browser/dom/refs.py:23-25`）；四个导航动作在首行调用（`src/octop_browser/actions/navigate.py:28`、`:63`、`:73`、`:83`），切页在 `src/octop_browser/session.py:141`。新增导航类动作漏调即向 Agent 交付过期 `nodeId`。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| `dom_tree` 任一 CDP 异常 | `except Exception`（`src/octop_browser/session.py:335-344`） | 返回 `ToolResult(success=False, error=str(exc))` 且 `estimated_tokens=0`，不向调用方抛裸异常 |
| `new_tab` 导航失败 | `navigation_result.success == False`（`src/octop_browser/session.py:614-630`） | `_close_failed_new_target` 切回 `previous_target_id` 并关掉新 target（`:658-673`） |
| `switch_tab` 目标不存在 | `not match or not match.get("webSocketDebuggerUrl")`（`src/octop_browser/session.py:133-134`） | 抛 `RuntimeError(f"No page target found for tab {target_id}")`，旧连接已关闭但由外层捕获 |
| `wait` 期间 CDP 异常 | `except Exception as exc`（`src/octop_browser/session.py:540-541`） | 记录 `error=str(exc)` 后继续轮询，不立即失败 |
| 截图返回空数据 | `if not raw_b64`（`src/octop_browser/actions/capture.py:172-183`） | 返回 `error="Page.captureScreenshot returned empty data"`，不写空文件 |
| 截图 ref 未命中 | `node_id is None`（`src/octop_browser/actions/capture.py:131-135`） | 抛 `CDPSessionError(f"Ref '<r>' not found. Call dom_tree() first.")` |
| `eval_js` 返回 JS 异常 | `value.get("subtype") == "error"`（`src/octop_browser/actions/js_eval.py:28`） | 取 `description`（默认 `"Unknown JS error"`）写入 `ToolResult.error` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **入向参数与动作入口**：`BrowserSession` 动作方法（`src/octop_browser/session.py:262-557`）→ `src/octop_browser/cli.py:426-499` 的 `_action_kwargs` → `src/octop_browser/mcp_server.py:24-347` 的 `inputSchema` → [`contracts/api/browser-actions.md`](../contracts/api/browser-actions.md) 全量参数表。
2. **下游字典拼装与解包**：`actions/*.py` 的 `CDPClient.send` 参数与返回键，契约见 [`chrome-cdp.md`](../integrations/downstream/chrome-cdp.md)；`structured` 输出的键名是回放匹配契约（`src/octop_browser/record/matcher.py:19-62`）。
3. **ref 生命周期**：`_INTERACTIVE_TAGS` / `_INTERACTIVE_ROLES`（`src/octop_browser/dom/builder.py:12-47`）、`_make_ref`（`:124-134`）与 `RefCache`（`src/octop_browser/dom/refs.py:6-29`）联动；改 ref 前缀会影响录制 target 描述与 Skill 文案。
4. **必跑闭环回归**：`pytest tests/unit/test_dom_builder.py tests/unit/test_refs.py tests/unit/test_navigate_actions.py tests/unit/test_capture.py tests/unit/test_tool_interface.py -q`，映射见 [构建与单测映射](../operations/dev-and-test.md)。

以上规则与阈值均取自当前工作树字面源码，修改前须按 `路径:行号` 回读核验。
