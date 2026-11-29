---
kind: downstream-contract
scope: chrome-cdp
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/session.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/actions/js_eval.py, src/octop_browser/record/recorder.py]
symbols: [CDPClient.send, enable_domain, launch_or_attach, get_page_ws_url, _build_flags, terminate_browser, navigate, click, screenshot, eval_js, _install_on_client]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Chromium CDP

Chrome/Chromium DevTools Protocol 是本仓唯一的浏览器下游：页级命令走 WebSocket JSON-RPC 帧，页签发现与进程启停走 HTTP `/json*` 端点与 `subprocess.Popen`。传输底座是 `CDPClient`，但真正组装业务字典的是 `src/octop_browser/session.py`、`actions/*.py` 与 `src/octop_browser/record/recorder.py`，本节逐一展开完整 Key，不以「其余命令类似」省略。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_browser/session.py`（编排）、`actions/{navigate,interact,capture,js_eval}.py`（动作字典）、`src/octop_browser/record/recorder.py`（注入字典） | 参数字典组装与返回解包层 |
| 底层传输基类 | `CDPClient.send` / `CDPClient.enable_domain` / `CDPClient.connect` | `src/octop_browser/cdp/client.py:56-73`、`:75-116`、`:124-126` |
| 连接地址来源 | `BROWSER_USE_CDP_WS_URL` 直连；否则 `/json/version` 的 `webSocketDebuggerUrl` 或 `/json` 选中页的 `webSocketDebuggerUrl` | `src/octop_browser/session.py:55-62`、`src/octop_browser/cdp/launcher.py:386-389`、`:671` |
| 端点与超时配置键 | `cfg.cdp_host` / `profile.cdp_port`；`BROWSER_USE_CDP_TIMEOUT`（默认 30.0s） | `src/octop_browser/settings.py:139-152`、`src/octop_browser/cdp/client.py:48` |
| 接收帧上限 | `max_size=_settings.cdp_max_message_size`（默认 33554432 字节；0 禁用） | `src/octop_browser/cdp/client.py:67-70`、`src/octop_browser/settings.py:171-176` |
| 公共请求信封格式 | `json.dumps({"id": msg_id, "method": method, "params": params or {}})` | `src/octop_browser/cdp/client.py:91-93` |
| 下游成功判定条件 | 响应不含 `error` 键；返回 `result.get("result", {})`；含 `error` 则抛 `CDPSessionError` | `src/octop_browser/cdp/client.py:113-116` |
| 域启用 | 连接后依次 `Page.enable` / `DOM.enable` / `Runtime.enable`；`Input` 域无 enable，直接下发事件 | `src/octop_browser/session.py:64-66`、`:67-68` 注释 |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改任一 CDP 方法签名或返回解包字段前，必须逐一核对以下全部调用点。

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `CDPClient.send` | `BrowserSession.dom_tree` / `navigate` / 各动作 | [`wf-02`](../../business/wf-02-browser-action.md) | `src/octop_browser/session.py:306`、`:308`、`:516`、`:594` |
| `CDPClient.send` | `src/octop_browser/actions/navigate.py` 四个导航动作 | [`wf-02`](../../business/wf-02-browser-action.md) | `src/octop_browser/actions/navigate.py:37`、`:64`、`:74`、`:84` |
| `CDPClient.send` | `src/octop_browser/actions/interact.py` 七个交互动作 | [`wf-02`](../../business/wf-02-browser-action.md) | `src/octop_browser/actions/interact.py:23`、`:75`、`:104`、`:124`、`:152`、`:181`、`:249` |
| `CDPClient.send` | `src/octop_browser/actions/capture.py` 截图 | [`wf-02`](../../business/wf-02-browser-action.md) | `src/octop_browser/actions/capture.py:68`、`:136`、`:154`、`:170`、`:194` |
| `CDPClient.send` | `src/octop_browser/actions/js_eval.py` 求值 | `eval_js` / [`wf-04`](../../business/wf-04-replay-and-verification.md) | `src/octop_browser/actions/js_eval.py:19` |
| `CDPClient.send` | `_InternalCDPSession._apply_viewport` / `switch_to_target` | [`wf-01`](../../business/wf-01-session-bootstrap.md) | `src/octop_browser/session.py:86`、`:113`、`:143-146` |
| `CDPClient.send` | `RecordSession._install_on_client` | [`wf-03`](../../business/wf-03-record-and-semantic.md) | `src/octop_browser/record/recorder.py:166-175` |
| `launch_or_attach` / `get_page_ws_url` | `_InternalCDPSession.connect`、`RecordController._attach` | [`wf-01`](../../business/wf-01-session-bootstrap.md) | `src/octop_browser/session.py:59-61`、`src/octop_browser/record/recorder.py:336-339` |

## 3. 封装方法总清单

| 序号 | CDP 方法 / HTTP 端点 | `METHOD Path` / 帧类型 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `DOM.getDocument` | WS `{"method":"DOM.getDocument"}` | 读 | 每次调用独立 `depth`；无重试 | `src/octop_browser/session.py:306`、`src/octop_browser/actions/interact.py:48` |
| 2 | `Runtime.evaluate` | WS | 读 | `returnByValue=True` / `awaitPromise=True` 因调用而异；无重试 | `src/octop_browser/session.py:308`、`src/octop_browser/actions/js_eval.py:19` |
| 3 | `Page.navigate` | WS | 写 | 不自动重试；`errorText` 短路 | `src/octop_browser/actions/navigate.py:37` |
| 4 | `Page.reload` | WS | 写 | `ignoreCache=False` 固定 | `src/octop_browser/actions/navigate.py:84` |
| 5 | `Page.getLayoutMetrics` | WS | 读 | 全页截图与视口尺寸各调一次 | `src/octop_browser/actions/capture.py:154`、`:194` |
| 6 | `Page.captureScreenshot` | WS | 读 | 返回 base64；无自动重试 | `src/octop_browser/actions/capture.py:170` |
| 7 | `DOM.getBoxModel` | WS | 读 | 按 `nodeId` 取中心 / clip | `src/octop_browser/actions/interact.py:23`、`src/octop_browser/actions/capture.py:136` |
| 8 | `DOM.querySelector` | WS | 读 | `nodeId=0` 视为未命中 | `src/octop_browser/actions/interact.py:50-52` |
| 9 | `DOM.resolveNode` | WS | 读 | 仅 `select_value` ref 分支 | `src/octop_browser/actions/interact.py:239` |
| 10 | `Runtime.callFunctionOn` | WS | 写 | 仅 `select_value` ref 分支 | `src/octop_browser/actions/interact.py:249-257` |
| 11 | `Input.dispatchMouseEvent` | WS | 写 | click 两次 / hover 一次 / scroll 一次 | `src/octop_browser/actions/interact.py:75`、`:124`、`:152` |
| 12 | `Input.dispatchKeyEvent` | WS | 写 | `type/type/fill/press` 逐字符多次 | `src/octop_browser/actions/interact.py:104`、`:181-198`、`:215-220` |
| 13 | `Emulation.setDeviceMetricsOverride` | WS | 写 | 连接后一次，异常仅 `logger.debug` | `src/octop_browser/session.py:86-94` |
| 14 | `Target.activateTarget` / `createTarget` / `closeTarget` | WS | 写 | 切页 / 新建 / 关闭标签 | `src/octop_browser/session.py:113`、`:594`、`:665`、`:773` |
| 15 | `Page.enable` / `DOM.enable` / `Runtime.enable` | WS | 写 | 连接与切页后固定三次 | `src/octop_browser/session.py:64-66`、`:143-145` |
| 16 | `Browser.close` | WS | 写 | 仅优雅关停，发后轮询端口 | `src/octop_browser/cdp/launcher.py:470-471` |
| 17 | `Runtime.addBinding` / `Page.addScriptToEvaluateOnNewDocument` / `Runtime.bindingCalled` / `Page.frameNavigated` | WS | 写 / 事件 | 每次录制每个页签一份 | `src/octop_browser/record/recorder.py:166-180` |
| 18 | `GET /json/version` | HTTP | 读 | 启动轮询最多 `launch_retries` 次 | `src/octop_browser/cdp/launcher.py:369`、`:382-389` |
| 19 | `GET /json` | HTTP | 读 | 页签列表；`ClientTimeout(total=5)` | `src/octop_browser/cdp/launcher.py:677-679`、`src/octop_browser/session.py:721`、`:808` |
| 20 | `PUT|GET /json/new?about:blank` | HTTP | 写 | PUT 优先，>=400 再试 GET | `src/octop_browser/cdp/launcher.py:695-711` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

> 严禁省略字典内部键：以下列出源码中实际构造发往 Chrome 的每一个 Key（含条件分支才塞入的 Key）与返回提取 Key。

### 4.1 通用传输帧（`src/octop_browser/cdp/client.py:89-116`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{"id": 7, "method": "DOM.getDocument", "params": {"depth": -1}}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `id` | `int` | 必填 | 自增 `self._id += 1` | `msg_id = self._id`，同时作 `_pending` 键 | `:89-96` |
| `method` | `str` | 必填 | — | `send(method, ...)` 首参；`enable_domain` 拼 `f"{domain}.enable"` | `:92`、`:126` |
| `params` | `dict` | 必填 | `{}` | `params or {}`；各业务方法自行组装 | `:92` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `id` | `int` | `_pending.pop(msg["id"])` 找到对应 `Future` 并 `set_result(msg)` | `:159-162` |
| `error` | `any` | 存在即 `raise CDPSessionError(f"CDP error for {method}: {result['error']}")` | `:113-114` |
| `result` | `dict` | `result.get("result", {})` 作为 `send` 返回值；缺失兜底空 dict | `:115-116` |
| `method`（事件帧） | `str` | `callback_params = dict(params); callback_params["__client"] = self` 后逐个触发 listener | `:163-171` |
| *(连接断开)* | — | `_recv_loop` 异常时对所有 pending future `set_exception(CDPSessionError("Connection lost: ..."))` | `:172-177` |

#### C. 下游错误码拦截与翻译

| 下游条件 | 下游语义 | 本仓转换后的异常 / 错误码 | 代码行号 |
|---|---|---|---|
| `_ws is None` | 未连接 | `CDPSessionError("Not connected")`，`browser_tool` 判定重连 | `:83-84` |
| `asyncio.wait_for` 超时 | 响应超时 | `CDPSessionError("Timeout waiting for response to <method>")` | `:100-104` |
| 发送异常 | WS 断开 | `CDPSessionError("CDP send failed for <method>: <exc>")` | `:107-109` |
| 帧含 `error` | CDP 协议错误 | `CDPSessionError("CDP error for <method>: <error>")` | `:113-114` |
| 接收循环异常 | 连接丢失 | `CDPSessionError("Connection lost: <exc>")` | `:176` |

### 4.2 导航与页面信息（`src/octop_browser/actions/navigate.py`、`src/octop_browser/session.py`）

#### A. 发往下游的组装字典表

| 方法 | 请求 `params` 精确 Key（类型） | 固定值 / 来源 | 组装行号 |
|---|---|---|---|
| `Page.navigate` | `url` (`str`) | 上游 `navigate(url)` 原值 | `src/octop_browser/actions/navigate.py:37` |
| `Page.reload` | `ignoreCache` (`bool`) | 固定 `False` | `src/octop_browser/actions/navigate.py:84` |
| `Runtime.evaluate` (go_back) | `expression` (`str`) | 固定 `"history.back()"` | `src/octop_browser/actions/navigate.py:64` |
| `Runtime.evaluate` (go_forward) | `expression` (`str`) | 固定 `"history.forward()"` | `src/octop_browser/actions/navigate.py:74` |
| `Runtime.evaluate` (dom_tree 页面信息) | `expression` (`str`)、`returnByValue` (`bool`) | `JSON.stringify({url: location.href, title: document.title})` / `True` | `src/octop_browser/session.py:310-316` |
| `Runtime.evaluate` (wait) | `expression`、`returnByValue` | 含 `selector` 时拼 `!!document.querySelector(<json.dumps(selector)>)`；`True` | `src/octop_browser/session.py:504-518` |
| `Runtime.evaluate` (current url) | `expression` / `returnByValue` | `"location.href"` / `True` | `src/octop_browser/session.py:677-680` |
| `Emulation.setDeviceMetricsOverride` | `width`、`height`、`deviceScaleFactor`、`mobile` | `max(int(cfg.viewport_width),1)`、`max(int(cfg.viewport_height),1)`、`1`、`False` | `src/octop_browser/session.py:83-94` |

#### B. 下游返回字典与解包规则表

| 返回键路径 | 本仓提取规则 | 回填目标 | 解包行号 |
|---|---|---|---|
| `errorText` | 非空即失败 | `ToolResult.error="Navigation failed for <url>: <errorText>"` | `src/octop_browser/actions/navigate.py:38-45` |
| `frameId` | `_ = result.get("frameId", url)`，仅取值不消费 | 无 | `src/octop_browser/actions/navigate.py:53` |
| `result.value` (JSON 字符串) | `json.loads(info.get("result", {}).get("value", "{}"))` | `url` / `title` / `text` / `selector` | `src/octop_browser/session.py:317-319`、`:519` |
| `Page.loadEventFired` 事件 | `on_load` 回调置 `Future` 结果，`wait_for(..., 5.0)` 超时忽略 | 导航完成信号 | `src/octop_browser/actions/navigate.py:29-49` |

### 4.3 DOM 与交互（`src/octop_browser/actions/interact.py`、`src/octop_browser/dom/builder.py`）

#### A. 发往下游的组装字典表

| 方法 | 请求 `params` 精确 Key（类型） | 值来源 | 组装行号 |
|---|---|---|---|
| `DOM.getDocument` (dom_tree) | `depth` (`int`) | 固定 `-1` | `src/octop_browser/session.py:306` |
| `DOM.getDocument` (selector) | `depth` (`int`) | 固定 `0` | `src/octop_browser/actions/interact.py:48` |
| `DOM.querySelector` | `nodeId` (`int`)、`selector` (`str`) | `doc["root"]["nodeId"]` / 上游 selector | `src/octop_browser/actions/interact.py:49-52` |
| `DOM.getBoxModel` | `nodeId` (`int`) | `RefCache.lookup(ref)` 或 querySelector 结果 | `src/octop_browser/actions/interact.py:23`、`src/octop_browser/actions/capture.py:136` |
| `Input.dispatchMouseEvent` (click) | `type` (`str`)、`x` / `y` (`float`)、`button` (`str`)、`clickCount` (`int`) | `mousePressed`→`mouseReleased`；`_get_center` 求中心；`left`；`1` | `src/octop_browser/actions/interact.py:74-84` |
| `Input.dispatchMouseEvent` (hover) | `type` / `x` / `y` | `mouseMoved`；中心坐标 | `src/octop_browser/actions/interact.py:152-159` |
| `Input.dispatchMouseEvent` (scroll) | `type` / `x` / `y` / `deltaX` / `deltaY` | `mouseWheel`；`400` / `300`；按 direction 计算 | `src/octop_browser/actions/interact.py:124-133` |
| `Input.dispatchKeyEvent` (char) | `type` / `text` | `"char"` / 单个字符 | `src/octop_browser/actions/interact.py:104`、`:198` |
| `Input.dispatchKeyEvent` (fill 前缀) | `type` / `key` / `code` / `modifiers` | `keyDown`/`keyUp`；`a`/`KeyA`；`(2, 4)` | `src/octop_browser/actions/interact.py:181-188` |
| `Input.dispatchKeyEvent` (fill 删除) | `type` / `key` / `code` | `keyDown`/`keyUp`；`Backspace` | `src/octop_browser/actions/interact.py:189-196` |
| `Input.dispatchKeyEvent` (press) | `type` / `key` / `code` | `keyDown`/`keyUp`；映射表仅含 Enter/Tab/Escape/Backspace，其余回退原值 | `src/octop_browser/actions/interact.py:206-223` |
| `DOM.resolveNode` | `nodeId` (`int`) | ref 查得 | `src/octop_browser/actions/interact.py:239` |
| `Runtime.callFunctionOn` | `objectId` / `functionDeclaration` / `arguments` / `returnByValue` | `obj["object"]["objectId"]`；设置 value 并派发 `input`/`change` 的函数串；`[{"value": value}]`；`True` | `src/octop_browser/actions/interact.py:243-257` |
| `Runtime.evaluate` (select selector) | `expression` / `returnByValue` | 拼 `document.querySelector` + `el.value=v` + 事件派发；`True` | `src/octop_browser/actions/interact.py:259-268` |

#### B. 下游返回字典与解包规则表

| 返回键路径 | 本仓提取规则 | 回填目标 | 解包行号 |
|---|---|---|---|
| `root` | `doc["root"]` | `DOMBuilder(dom=root, ...)` | `src/octop_browser/session.py:306-307` |
| `root.nodeId` | `doc["root"]["nodeId"]` | `DOM.querySelector` 的 `nodeId` | `src/octop_browser/actions/interact.py:49` |
| `nodeId` | `result.get("nodeId", 0)`；0 视为未命中 | 坐标解析 | `src/octop_browser/actions/interact.py:53-55` |
| `model.content` | `box.get("model", {}).get("content", [0,0,0,0,0,0,0,0])` | 中心 `(cx,cy)` = `(c0+c4)/2, (c1+c5)/2`；截图 clip 用 min/max | `src/octop_browser/actions/interact.py:24-29`、`src/octop_browser/actions/capture.py:137-142` |
| `object.objectId` | `obj.get("object", {}).get("objectId")`；空则抛错 | `Runtime.callFunctionOn` 入参 | `src/octop_browser/actions/interact.py:240-242` |

### 4.4 截图与 JS 求值（`src/octop_browser/actions/capture.py`、`src/octop_browser/actions/js_eval.py`）

#### A. 发往下游的组装字典表

| 方法 | 请求 `params` 精确 Key（类型） | 条件与来源 | 组装行号 |
|---|---|---|---|
| `Page.captureScreenshot` | `format` (`str`) | 固定 `"png"` | `src/octop_browser/actions/capture.py:125` |
| `Page.captureScreenshot` | `clip.x` / `clip.y` / `clip.width` / `clip.height` / `clip.scale` | `element_ref` 存在时由 `DOM.getBoxModel` 计算；`scale=1` | `src/octop_browser/actions/capture.py:143-149` |
| `Page.captureScreenshot` | `clip.{x=0,y=0,width,height,scale=1}` / `captureBeyondViewport=True` | `full_page` 且 `element_ref` 为空且宽高 > 0 | `src/octop_browser/actions/capture.py:160-168` |
| `Page.getLayoutMetrics` | `{}` | 全页尺寸与视口尺寸各调一次 | `src/octop_browser/actions/capture.py:154`、`:194` |
| `Runtime.evaluate` (eval_js) | `expression` / `returnByValue` / `awaitPromise` | 上游表达式 / `True` / `True` | `src/octop_browser/actions/js_eval.py:19-26` |
| `Runtime.evaluate` (page_context) | `expression` / `returnByValue` | 页面信息 JS / `True` | `src/octop_browser/actions/capture.py:68-76` |

#### B. 下游返回字典与解包规则表

| 返回键路径 | 本仓提取、判空兜底与转换规则 | 回填目标 | 解包行号 |
|---|---|---|---|
| `cssContentSize` 或 `contentSize` | `metrics.get("cssContentSize") or metrics.get("contentSize") or {}`；`width`/`height` 取 `int(... or 0)` | 全页 `clip` 尺寸 | `src/octop_browser/actions/capture.py:157-159` |
| `cssVisualViewport` 或 `visualViewport` | `clientWidth or width` / `clientHeight or height` | `metadata.width/height` 尺寸徽章 | `src/octop_browser/actions/capture.py:195-201` |
| `data` | `result.get("data", "")`；空则返回 `success=False`；否则 `base64.b64decode` | PNG 字节写盘，`content` 为路径 | `src/octop_browser/actions/capture.py:170-187`、`:217-219` |
| `result.value` | `value.get("value")`；dict 直接用作 `content`，list / 其他 `json.dumps` | `eval_js` 的 `ToolResult.content` | `src/octop_browser/actions/js_eval.py:27-48` |
| `result.subtype == "error"` | 取 `description`（默认 `"Unknown JS error"`） | `ToolResult.error` | `src/octop_browser/actions/js_eval.py:28-40` |
| `metadata` 构造键 | `path` / `url` / `title` / `full_page` / `element_ref` / `width` / `height` / `size_kb` | `ToolResult.metadata` | `src/octop_browser/actions/capture.py:206-215` |

### 4.5 页签、进程与录制注入（`src/octop_browser/session.py`、`src/octop_browser/cdp/launcher.py`、`src/octop_browser/record/recorder.py`）

#### A. 发往下游的组装字典表

| 方法 / 端点 | 请求 Key（类型） | 值来源 | 组装行号 |
|---|---|---|---|
| `Target.createTarget` | `url` (`str`) | `url or "about:blank"` | `src/octop_browser/session.py:593-596` |
| `Target.closeTarget` | `targetId` (`str`) | 上游 `tab_id` / 新建失败回滚的 `target_id` | `src/octop_browser/session.py:665-667`、`:773-775` |
| `Target.activateTarget` | `targetId` (`str`) | `switch_to_target(target_id, activate=True)` | `src/octop_browser/session.py:113-115` |
| `Browser.close` | `id` (`int`) / `method` (`str`) | `{"id": 1, "method": "Browser.close"}` | `src/octop_browser/cdp/launcher.py:471` |
| `Runtime.addBinding` | `name` (`str`) | `self.binding_name = "__hbr_emit_<hex>"` | `src/octop_browser/record/recorder.py:72`、`:170` |
| `Page.addScriptToEvaluateOnNewDocument` | `source` (`str`) | 配置前缀 + `src/octop_browser/record/injected/recorder.js` 全文 | `src/octop_browser/record/recorder.py:152-163`、`:172` |
| `Runtime.evaluate` (注入) | `expression` / `returnByValue` | 同 `source` / `True` | `src/octop_browser/record/recorder.py:173-175` |
| `GET /json/version` | URL 路径 | `http://{cdp_host}:{port}/json/version` | `src/octop_browser/cdp/launcher.py:369` |
| `GET /json` | URL 路径 | `http://{cdp_host}:{port}/json` | `src/octop_browser/cdp/launcher.py:677`、`src/octop_browser/session.py:721`、`:808` |
| `PUT /json/new?about:blank` | URL 查询串 | 固定 `about:blank`；PUT 优先，>=400 退 GET | `src/octop_browser/cdp/launcher.py:695-711` |
| Chrome 进程 argv | `--remote-debugging-port` / `--user-data-dir` / `--headless=new` / `--no-sandbox` / `--disable-gpu` / `--disable-dev-shm-usage` / `--remote-debugging-address` 等 | `_build_flags(profile, headless)` 条件组装，末位固定 `about:blank` | `src/octop_browser/cdp/launcher.py:190-232`、`:543` |

#### B. 下游返回字典与解包规则表

| 返回键路径 | 本仓提取规则 | 回填目标 | 解包行号 |
|---|---|---|---|
| `webSocketDebuggerUrl` (/json/version) | `data["webSocketDebuggerUrl"]` 直接返回 | `CDPClient.connect` 入参 | `src/octop_browser/cdp/launcher.py:386-389` |
| `/json` 列表元素 `id` / `type` / `url` / `title` / `webSocketDebuggerUrl` | 仅 `type=="page"`；`id` 必须 `str` | `TabInfo` 与 sticky target 选择 | `src/octop_browser/cdp/launcher.py:674-682`、`src/octop_browser/session.py:811-829` |
| `targetId` (createTarget) | `str(cdp_result.get("targetId",""))` | `new_tab` 的 `content` / `metadata.target_id` | `src/octop_browser/session.py:597`、`:611-612` |
| `Runtime.bindingCalled` 的 `payload` | `json.loads(raw)` → 校验 `nonce` → 取 `event` dict | `_append` 写 `events.jsonl` | `src/octop_browser/record/recorder.py:256-286` |
| `Page.frameNavigated` 的 `frame.url` | `isinstance(url, str) and url` 才追加 `navigation` 事件 | `events.jsonl` | `src/octop_browser/record/recorder.py:288-301` |
| `/json/new` 响应 `type=="page"` | 非 dict 或 type 不符即尝试下一方法 | 新页签兜底 | `src/octop_browser/cdp/launcher.py:710-711` |

#### C. 下游错误码拦截与翻译

| 下游条件 | 本仓转换 | 代码行号 |
|---|---|---|
| `/json/version` 轮询 N 次仍失败 | `RuntimeError("Chrome did not start on <host>:<port> after <N> attempts.")` + stderr tail | `src/octop_browser/cdp/launcher.py:395-398` |
| Chrome 子进程提前退出 | `RuntimeError("Chrome exited immediately (returncode=...)")` + stderr tail | `src/octop_browser/cdp/launcher.py:374-380` |
| 远程 host 尝试本地拉起 | `RuntimeError("Cannot launch Chrome on remote host ... 或设 BROWSER_USE_CDP_WS_URL")` | `src/octop_browser/cdp/launcher.py:517-523` |
| `find_chrome()` 返回 None | `RuntimeError("Chrome/Chromium not found. Install Google Chrome or Chromium.")` | `src/octop_browser/cdp/launcher.py:525-531` |
| `/json` 无 page target | 先建空白页，仍无则 `RuntimeError("No open page found in Chrome")` | `src/octop_browser/cdp/launcher.py:641-649` |
| `switch_to_target` 找不到目标 | `RuntimeError(f"No page target found for tab {target_id}")` | `src/octop_browser/session.py:133-134` |
| 直连模式切页 | `RuntimeError("Cannot switch tabs when connected via BROWSER_USE_CDP_WS_URL")` | `src/octop_browser/session.py:107-110` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给某 CDP 方法新增入参键**：改对应 `actions/*.py` 或 `src/octop_browser/session.py` 的 `params` 字典 → 核对第 2 节全部上游调用点 → 更新 [`topology-and-mapping.md`](../topology-and-mapping.md) 映射表 → 更新 `tests/unit/test_navigate_actions.py` / `tests/unit/test_capture.py` / `tests/unit/test_dom_builder.py` 的桩 → 执行 `pytest tests/unit -q`。
- **改返回解包键**：`CDPClient.send` 的 `result.get("result", {})`（`src/octop_browser/cdp/client.py:115-116`）是统一出口；任何下游返回字段改名（如 `cssContentSize` → 新名）必须同时改 `src/octop_browser/actions/capture.py:157`、`:195-201` 的 `or` 回退链。
- **特殊协议陷阱**：`Input` 域无 `.enable` 方法，不能照 `Page/DOM/Runtime` 追加 enable（`src/octop_browser/session.py:67-68`）；`click` 必须成对发 `mousePressed` + `mouseReleased`；`fill` 的 Ctrl/Meta 双修饰是跨平台必需；`Page.captureScreenshot` 的 base64 常超 1 MiB，必须保留 `max_size` 配置；`/json/new` 新版需 PUT、旧版兼容 GET。
- **错误文案陷阱**：`browser_tool` 的断线重连只识别字面量 `not connected` 与 `connection lost`（`src/octop_browser/tool_interface.py:83-88`），改 `CDPSessionError` 文案必须同步，详见 [错误码字典](../../contracts/error-codes.md)。

以上报文字段与解包键 100% 取自当前工作树字面源码；仓外 Chrome 内部实现不可见，见 [认知边界声明](../../operations/boundary.md)，修改前须回读核验。
