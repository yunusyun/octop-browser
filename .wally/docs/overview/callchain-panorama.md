---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/client.py, src/octop_browser/record/recorder.py, src/octop_browser/record/daemon.py, src/octop_browser/record/semantic.py, src/octop_browser/record/replay.py]
symbols: [main, browser_tool, BrowserSession.create, launch_or_attach, CDPClient.send, RecordController.start_in_process, send_request, SemanticProcessor.process, ReplayRunner.run]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

本仓无长驻服务进程，执行流由调用方进程一次性拉起；抽象出 5 条主干链路覆盖同步动作链、跨进程录制链、后台守护链、回放链与安装链。链路在 `getattr` 动态分发、`asyncio.create_task`、`subprocess.Popen`、Unix socket 与注入 JS binding 处会静态断链，第 3 节显式给出桥接落点。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 单次动作执行链 | 同步请求 | `cli.main`（`src/octop_browser/cli.py:631`）或 `browser_tool`（`src/octop_browser/tool_interface.py:91`） | Chromium 页级 CDP WebSocket | [`wf-01-session-bootstrap.md`](../business/wf-01-session-bootstrap.md) |
| `CC-02` | DOM 与输入事件链 | 同步请求 | `BrowserSession.dom_tree`（`src/octop_browser/session.py:300`） | `DOM.getDocument` / `Input.dispatch*` 报文 | [`wf-02-browser-action.md`](../business/wf-02-browser-action.md) |
| `CC-03` | 录制采集与语义折叠链 | 跨进程 + 后台 task | `RecordController.start_in_process`（`src/octop_browser/record/recorder.py:350`） | `events.jsonl` → `steps.json` → `draft.skill.md` | [`wf-03-record-and-semantic.md`](../business/wf-03-record-and-semantic.md) |
| `CC-04` | 回放与验证链 | 同步 + 多动作编排 | `ReplayRunner.run`（`src/octop_browser/record/replay.py:25`） | `replay_*.json` 报告与失败取证目录 | [`wf-04-replay-and-verification.md`](../business/wf-04-replay-and-verification.md) |
| `CC-05` | 启动 / 安装子进程链 | 子进程 + 后台 task | `ensure_chromium`（`src/octop_browser/install.py:280`） | Playwright 缓存中的 Chromium 二进制 | [`wf-05-install-and-selfheal.md`](../business/wf-05-install-and-selfheal.md) |

---

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：单次动作执行链

```text
<CLI argv / MCP Tool / Python 调用> -> src/octop_browser/cli.py:631 main()
  ├─ [parse] cli.py:96 _build_parser() -> Namespace(command, profile, mode, ...)
  ├─ [map] cli.py:412 _ACTION_ALIAS / mcp_server.py:349 _ACTION_MAP -> 规范动作名
  ├─ [dispatch] src/octop_browser/tool_interface.py:91 browser_tool(action, profile, mode, **kwargs)
  │    ├─ [guard] action not in _KNOWN_ACTIONS (tool_interface.py:120-123) -> _error_result("Unknown action")
  │    ├─ [special: close_session] tool_interface.py:125-161 -> sess.close(kill) / terminate_browser
  │    ├─ [lazy create] tool_interface.py:57 _get_or_create_session -> session.py:198 BrowserSession.create
  │    │    ├─ [mode resolve] session.py:229-235 headless 显式 > mode 显式 > cfg.browser_mode
  │    │    ├─ [profile] profile.py:165 get_or_create -> 分配 cdp_port
  │    │    └─ [connect] session.py:49 _InternalCDPSession.connect
  │    │         ├─ [if cfg.cdp_ws_url] 直连 (session.py:55-57)
  │    │         ├─ [else] cdp/launcher.py:497 launch_or_attach -> find_chrome / Popen / _get_ws_url
  │    │         ├─ cdp/launcher.py:618 get_page_ws_url -> 选 sticky target 或首个非 about:blank 页
  │    │         ├─ cdp/client.py:56 CDPClient.connect(ws_url) -> create_task(_recv_loop)
  │    │         ├─ cdp/client.py:124 enable_domain(Page/DOM/Runtime)
  │    │         └─ session.py:74 _apply_viewport -> Emulation.setDeviceMetricsOverride
  │    ├─ [dynamic] getattr(sess, action)(**kwargs) (tool_interface.py:179-181)
  │    └─ [err] TypeError / 断线 -> 重连一次 (tool_interface.py:183-210) 或 _error_result
  └─ [render] cli.py:502 _format_result -> stdout(成功) / stderr(失败) + 退出码 0/1
```

### `CC-02`：DOM 与输入事件链

```text
BrowserSession.dom_tree(level) -> src/octop_browser/session.py:300
  ├─ [before_action] hooks.py:45 _fire("before_action", {action, params})
  ├─ CDPClient.send("DOM.getDocument", {"depth": -1}) (session.py:306) -> doc["root"]
  ├─ CDPClient.send("Runtime.evaluate", {"expression": 页面信息JS, "returnByValue": True}) (session.py:308-317)
  ├─ DOMBuilder.build(level) (src/octop_browser/dom/builder.py:160-184)
  │    ├─ _walk -> _make_ref + RefCache.store(ref, nodeId) (dom/builder.py:229-230)
  │    └─ _build_minimal / _build_interactive / _build_full / _build_structured
  ├─ estimated_tokens = len(content) // 4 (session.py:327)
  └─ _record(result) (session.py:895-903) -> after_action / action_error
点击链路：interact.click (src/octop_browser/actions/interact.py:63)
  ├─ _resolve_coords -> RefCache.lookup (interact.py:41-46) 或 DOM.querySelector (interact.py:47-57) 或 (x,y)
  ├─ DOM.getBoxModel -> model["content"] 求中心 (interact.py:21-29)
  └─ 两次 Input.dispatchMouseEvent(mousePressed / mouseReleased) (interact.py:74-84)
```

### `CC-03`：录制采集与语义折叠链

```text
record start -> src/octop_browser/cli.py:537 _run_record -> ensure_daemon (record/daemon.py:190)
  ├─ start_daemon_process -> Popen([python, -m, octop_browser.record.daemon]) (daemon.py:176-187)
  ├─ send_request({"command":"start", ...}) (daemon.py:140) -> Unix socket daemon.sock
  │    └─ RecordDaemon.dispatch (daemon.py:39-91) -> RecordController.start_in_process (recorder.py:350)
  │         ├─ _attach -> launch_or_attach + get_page_ws_url (recorder.py:331-339)
  │         ├─ store.create(manifest) -> 建目录 + events.jsonl (record/store.py:45-62)
  │         ├─ _install_on_client -> Runtime.addBinding + Page.addScriptToEvaluateOnNewDocument (recorder.py:165-180)
  │         └─ create_task(_poll_targets) (recorder.py:98-99, :220-230)
  ├─ [注入 JS 采集] recorder.js:1-349 -> Runtime.bindingCalled
  │    └─ _on_binding_called -> 校验 nonce / 限流 / redact_event -> _append (recorder.py:256-286)
  ├─ stop -> RecordSession.stop (recorder.py:101-134)
  │    └─ SemanticProcessor.process(events) (record/semantic.py:338-351) -> steps.json + draft.skill.md
  └─ shutdown -> active.stop + _close_server (daemon.py:84-90)
```

---

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

| 投递方符号（`路径:行号`） | 桥接机制（Thread / Queue / Subprocess / 动态路由表） | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `CDPClient.connect`（`src/octop_browser/cdp/client.py:72`） | `asyncio.create_task` 后台接收循环 | `CDPClient._recv_loop`（`src/octop_browser/cdp/client.py:152-177`） | WebSocket 帧 `{"id","method","params"}` / `{"id","result"}` |
| `browser_tool`（`src/octop_browser/tool_interface.py:180`） | `getattr(sess, action)` 动态分发 | `BrowserSession.<action>`（`src/octop_browser/session.py:262-869`） | `**kwargs` 动作参数字典 |
| `launch_or_attach`（`src/octop_browser/cdp/launcher.py:578`） | `subprocess.Popen(cmd, start_new_session=True)` | 外部 Chromium 进程 `--remote-debugging-port` | argv 旗标列表（`src/octop_browser/cdp/launcher.py:190-232`） |
| `start_daemon_process`（`src/octop_browser/record/daemon.py:176-187`） | 独立 Python 子进程 + Unix domain socket | `RecordDaemon.run`（`src/octop_browser/record/daemon.py:107-129`） | 单行 JSON 请求 / 响应（`src/octop_browser/record/daemon.py:25-37`） |
| `RecordSession.start`（`src/octop_browser/record/recorder.py:98-99`） | `asyncio.create_task` 轮询新页签 | `RecordSession._poll_targets`（`src/octop_browser/record/recorder.py:220-230`） | HTTP `/json` 返回的 target 列表 |
| `_install_on_client`（`src/octop_browser/record/recorder.py:165-180`） | `Page.addScriptToEvaluateOnNewDocument` + `Runtime.addBinding` | `recorder.js:55-73 emit()` → `Runtime.bindingCalled` | `{"nonce","schemaVersion","event":{...}}` |
| `BrowserIdleController.start`（`src/octop_browser/idle.py:43-48`） | `asyncio.create_task` 空闲看门狗 | `BrowserIdleController._run`（`src/octop_browser/idle.py:111-129`） | `time.monotonic()` 活跃时间戳 |
| `_stream_subprocess`（`src/octop_browser/install.py:377-420`） | `asyncio.create_subprocess_exec` 流式事件 | `install_chromium_stream`（`src/octop_browser/install.py:486-620`） | `InstallEvent` 字典（`src/octop_browser/install.py:81-92`） |

异常短路出口与错误字面量见 [错误码字典](../contracts/error-codes.md)，字段级组装见 [参数映射矩阵](../integrations/topology-and-mapping.md)；以上桥接锚点均取自当前工作树字面源码，追踪执行流前须回读核验。

## 4. 链路索引维护约定

新增主干链路必须分配链路编号并补符号调用树；在动态分发、后台任务、子进程与跨进程协议处须同步第 3 节桥接表，详见 [系统技术架构](system-architecture.md) 与 [高危雷区](../operations/pitfalls-and-adr.md)。
