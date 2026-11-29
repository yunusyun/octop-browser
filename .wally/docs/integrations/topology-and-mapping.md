---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/record/daemon.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py]
symbols: [_action_kwargs, browser_tool, dom_tree, click, screenshot, send_request, RecordSession._on_binding_called, ReplayRunner._resolve_value, ReplayRunner._resolve_url]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/chrome-cdp.md, integrations/downstream/record-daemon.md]
---

# 上下游参数组装与字段映射矩阵

专为「上游加字段透传 / 转换给下游」与「下游返回字段回填给上游」需求设计。精确追踪 CLI 参数 → `browser_tool` kwargs → 动作方法 → CDP 请求字典键 → `ToolResult` 回填的变形链；完整报文字段在 [`chrome-cdp.md`](downstream/chrome-cdp.md) 展开。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口（Action / 路由 / 命令） | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| `navigate <url>` | `browser_tool`（`src/octop_browser/tool_interface.py:91`）→ `BrowserSession.navigate`（`src/octop_browser/session.py:262`） | `RefCache.invalidate` → `Page.navigate({"url"})` → 等 `Page.loadEventFired`（≤5s） | `errorText` 非空立即返回 `success=False`，不等 load |
| `click --ref <r>` | `BrowserSession.click`（`src/octop_browser/session.py:377`） | `RefCache.lookup(r)` → `DOM.getBoxModel({"nodeId"})` → 两次 `Input.dispatchMouseEvent` | ref 未命中抛 `CDPSessionError`，被 `browser_tool` 收成 `ToolResult(error=...)` |
| `dom-tree --level structured` | `BrowserSession.dom_tree`（`src/octop_browser/session.py:300`） | `DOM.getDocument({"depth":-1})` → `Runtime.evaluate(页面信息JS)` → `DOMBuilder.build(level)` | 任一 CDP 异常整体 `success=False`，`estimated_tokens=0` |
| `screenshot --full-page` | `BrowserSession.screenshot`（`src/octop_browser/session.py:348`） | `Page.getLayoutMetrics({})` → `Page.captureScreenshot({"format","clip","captureBeyondViewport"})` → `base64.b64decode` → 写盘 | `data` 为空返回 `error="Page.captureScreenshot returned empty data"` |
| `record start --privacy <p>` | `_run_record`（`src/octop_browser/cli.py:557-585`） | `ensure_daemon` → `send_request({"command":"start", profile, name, privacy, screenshots})` → daemon `PrivacySettings(...)` | daemon 不可达直接返回 `ok=False` 信封 |
| `replay run --input k=v` | `_run_replay`（`src/octop_browser/cli.py:610-623`） | 解析 `inputs` dict → `ReplayRunner.run` → 每步 `_resolve_value` / `_resolve_url` → `browser_tool` 动作链 | 任一步 failed 即 `break` 并写取证 |

## 2. 核心场景入向 → 出向字段级映射矩阵（Field-Level Mapping）

### 场景 A：动作参数 → CDP 请求字典键

#### A. 上游入参字段 → 下游请求字典键映射

| 上游入参字段路径（类型） | 转换 / 校验 / 默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `click --ref` (`str`) | `RefCache.lookup` 得 `nodeId`；未命中抛错 | `chrome-cdp` · `DOM.getBoxModel` | `nodeId` (`int`) | `src/octop_browser/actions/interact.py:41-45`、`:23` |
| `click --xy X Y` (`int,int`) | CLI `_action_kwargs` 拆成 `x`/`y`（`src/octop_browser/cli.py:449-450`） | `chrome-cdp` · `Input.dispatchMouseEvent` | `x` / `y` / `type` / `button="left"` / `clickCount=1` (`float,str,int`) | `src/octop_browser/actions/interact.py:74-84` |
| `click --selector` (`str`) | `DOM.getDocument({"depth":0})` 取 `root.nodeId` 再 `DOM.querySelector` | `chrome-cdp` · `DOM.querySelector` | `nodeId` / `selector` (`int,str`) | `src/octop_browser/actions/interact.py:47-57` |
| `type/fill <text>` (`str`) | 逐 `char` 拆分为多次 `Input.dispatchKeyEvent` | `chrome-cdp` · `Input.dispatchKeyEvent` | `type="char"` / `text` (`str`) | `src/octop_browser/actions/interact.py:103-104`、`:197-198` |
| `fill` 修饰键 | 固定 `(2, 4)` 即 Ctrl / Meta 各发 keyDown+keyUp | `chrome-cdp` · `Input.dispatchKeyEvent` | `type` / `key="a"` / `code="KeyA"` / `modifiers` (`str,int`) | `src/octop_browser/actions/interact.py:180-188` |
| `scroll --direction --amount` | `deltaY = amount if down else -amount`；`deltaX` 仅 left/right | `chrome-cdp` · `Input.dispatchMouseEvent` | `type="mouseWheel"` / `x=400` / `y=300` / `deltaX` / `deltaY` | `src/octop_browser/actions/interact.py:120-133` |
| `dom-tree --level` (`str`) | 校验四态，未知抛 `ValueError("Unknown DOM level")` | `chrome-cdp` · `DOM.getDocument` / `Runtime.evaluate` | `depth=-1` / `expression` / `returnByValue=True` | `src/octop_browser/session.py:306-316`、`src/octop_browser/dom/builder.py:184` |
| `screenshot --element-ref` | `RefCache.lookup` → `DOM.getBoxModel` → `content` 四点求 min/max | `chrome-cdp` · `Page.captureScreenshot` | `format="png"` / `clip.{x,y,width,height,scale=1}` | `src/octop_browser/actions/capture.py:130-149` |
| `screenshot --full-page` | `Page.getLayoutMetrics` 取 `cssContentSize.width/height` | `chrome-cdp` · `Page.captureScreenshot` | `clip.{x=0,y=0,width,height,scale}` / `captureBeyondViewport=True` | `src/octop_browser/actions/capture.py:150-168` |
| `eval-js <expr>` | `json.dumps` 序列化返回值 | `chrome-cdp` · `Runtime.evaluate` | `expression` / `returnByValue=True` / `awaitPromise=True` | `src/octop_browser/actions/js_eval.py:19-26` |
| *(上下文隐式注入)* | `CDPClient.send` 自增 `_id` | 全部 CDP 命令公共字段 | `id` (`int`) / `method` (`str`) / `params` (`dict`) | `src/octop_browser/cdp/client.py:89-93` |
| `record start --privacy` | 经 daemon 请求字典透传 | `record-daemon` · `PrivacySettings` | `command="start"` / `profile` / `name` / `privacy` / `screenshots="off"` | `src/octop_browser/cli.py:577-584`、`src/octop_browser/record/daemon.py:50-54` |
| `replay run --input k=v` | `split("=", 1)` 组装 `inputs` dict | `replay` 步骤值替换 | `{{k}}` 占位符 / `inputs[k]` | `src/octop_browser/cli.py:611-615`、`src/octop_browser/record/replay.py:566-570` |

#### B. 下游返回字典 → 本仓对象 / 上游出参回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `result["root"]` (`dict`) | 缺失由 `CDPClient.send` 异常兜底 | `DOMBuilder(dom=root, ...)` 输入 | `src/octop_browser/session.py:306-307`、`src/octop_browser/dom/builder.py:148-158` |
| `result["result"]["value"]` (`str`) | `json.loads(... "{}")` 后 `.get("url","")` / `.get("title","")` | `dom_tree` 标题行与 `page_context.url/title` | `src/octop_browser/session.py:317-319`、`src/octop_browser/actions/capture.py:77-82` |
| `result["model"]["content"]` (`list[float]`) | 默认 `[0,0,100,0,100,100,0,100]` 兜底 | 元素中心 `(cx,cy)` / `clip` 矩形 | `src/octop_browser/actions/interact.py:23-29`、`src/octop_browser/actions/capture.py:136-142` |
| `result["data"]` (`str` base64) | 空串返回 `success=False`；否则 `base64.b64decode` | PNG 文件字节 → `ToolResult.content` 为路径字符串 | `src/octop_browser/actions/capture.py:170-187`、`:217-219` |
| `result["targetId"]` (`str`) | `str(cdp_result.get("targetId",""))`，空串则不切页 | `new_tab` 的 `content` 与 `metadata.target_id` | `src/octop_browser/session.py:594-612` |
| `result["errorText"]` (`str`) | 非空即失败 | `ToolResult.error="Navigation failed for <url>: <errorText>"` | `src/octop_browser/actions/navigate.py:37-45` |
| `result["result"]["subtype"] == "error"` | 命中则取 `description`，默认 `"Unknown JS error"` | `eval_js` 的 `ToolResult.error` | `src/octop_browser/actions/js_eval.py:27-40` |
| `/json` 返回的 `targets[].{id,type,url,title,webSocketDebuggerUrl}` | `type=="page"` 过滤；`id` 非 str 跳过 | `TabInfo(tab_id,url,title,active)` 列表与 `metadata.tabs` | `src/octop_browser/session.py:807-857`、`src/octop_browser/cdp/launcher.py:674-682` |
| `/json/version` 的 `webSocketDebuggerUrl` | `data["webSocketDebuggerUrl"]` 直接取 | `CDPClient.connect(ws_url)` 入参 | `src/octop_browser/cdp/launcher.py:386-389` |
| daemon 响应 `{"ok","recordingId","events","active","error"}` | `dict(json.loads(raw))`；`ok` 缺省按假处理 | CLI/MCP 直接 `json.dumps` 输出 | `src/octop_browser/record/daemon.py:160-165`、`src/octop_browser/cli.py:606-607` |

## 3. 通用字典拼装模式与共变修改清单（Co-Change Checklist）

- **公共信封构造器**：`CDPClient.send`（`src/octop_browser/cdp/client.py:91-93`）固定包裹 `{"id": msg_id, "method": method, "params": params or {}}`；`enable_domain` 直接拼 `f"{domain}.enable"`（`:124-126`），二者是所有 CDP 报文的唯一出口。
- **事件注入信封**：`src/octop_browser/record/injected/recorder.js:60-71` 固定 `{"nonce", "schemaVersion": "1.0", "event": {localSeq, kind, ts, targetId, page, ...}}`；Python 侧 `_on_binding_called`（`src/octop_browser/record/recorder.py:256-286`）逐键校验 `nonce`、字节上限、限流与 `targetId` 补全。
- **daemon 请求信封**：`send_request`（`src/octop_browser/record/daemon.py:160`）固定单行 JSON + `\n`，响应按行 `readline()` 解析；`{"command": ...}` 是唯一必填键，其余键按命令分支可选。
- **新增透传字段标准改动链**：
  1. 入向 Schema / argparse 新增参数：`src/octop_browser/cli.py:96-404` + `src/octop_browser/mcp_server.py:24-347`
  2. 中间转换函数提取并映射键名 / 类型：`src/octop_browser/cli.py:426-499` 的 `_action_kwargs` 与 `src/octop_browser/tool_interface.py:91-98` 的 `**kwargs`
  3. 下游封装方法写入请求 `dict`：`src/octop_browser/actions/*.py` 或 `src/octop_browser/session.py`，并更新 [`chrome-cdp.md`](downstream/chrome-cdp.md) 字典表
  4. 如需回显，更新 `ToolResult` 构造与 `_format_result`（`src/octop_browser/cli.py:502-511`）
  5. 更新 Mock 夹具并跑 `pytest tests/unit/test_navigate_actions.py tests/unit/test_capture.py -q`

以上映射均取自当前工作树字面源码；新增字段时必须沿五步链逐处核验，禁止只改入向或只改出向。

## 4. 字段映射维护约定

新增透传字段须沿第 3 节五步链逐处核验，禁止只改入向或只改出向；浏览器报文字段以 [Chrome CDP 契约](downstream/chrome-cdp.md) 为准，跨进程请求键以 [录制守护进程契约](downstream/record-daemon.md) 为准。
