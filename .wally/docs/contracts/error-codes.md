---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/actions/js_eval.py, src/octop_browser/dom/builder.py, src/octop_browser/hooks.py, src/octop_browser/mode.py, src/octop_browser/record/daemon.py, src/octop_browser/record/replay.py, src/octop_browser/install.py, src/octop_browser/cli.py]
symbols: [CDPSessionError, _error_result, _is_disconnected_error, ValueError, RuntimeError, ToolResult.error, redact_event]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md, operations/pitfalls-and-adr.md]
---

# 错误码、异常传播与降级标识字典

本仓无数字错误码枚举、无 HTTP 状态码映射；错误一律收敛为 `ToolResult(success=False, error=<字面量>)` 或 `{"ok": False, "error": ...}` 字典。本页只记录源码真实存在的异常类型与字面量，禁止虚构编号。本仓 **未使用 `degraded` 字面量**；等价的跳过 / 降级标识见第 4 节。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外结构 | 是否阻断写盘或重试 |
|---|---|---|---|
| `src/octop_browser/tool_interface.py:120-123` | 未知 action（白名单未命中） | `_error_result` → `ToolResult(success=False, error="Unknown action ...")` | 阻断动作，不建会话 |
| `src/octop_browser/tool_interface.py:167-168` | `Exception`（会话创建失败） | `ToolResult(error="Failed to create session: <exc>")` | 阻断，不写 `_registry` |
| `src/octop_browser/tool_interface.py:183-184` | `TypeError`（kwargs 不匹配） | `ToolResult(error="Invalid parameters for '<action>': <exc>")` | 阻断该次动作 |
| `src/octop_browser/tool_interface.py:185-210` | `CDPSessionError` 且文案含断线字面量 | `_drop_session` + 重建会话 + 重试一次；再失败 `ToolResult(error=str(exc))` | **自动重连一次**（唯一重试点） |
| `src/octop_browser/cdp/client.py:100-114` | `asyncio.TimeoutError` / 发送异常 / 帧含 `error` | 抛 `CDPSessionError`，由上层 `browser_tool` 收成 `ToolResult` | 不自动重试 |
| `src/octop_browser/session.py:335-344` | `Exception`（dom_tree 内任一 CDP 异常） | `ToolResult(success=False, error=str(exc))`，`estimated_tokens=0` | 阻断本次输出 |
| `src/octop_browser/cli.py:604-605` | `Exception`（record 命令） | `{"ok": False, "error": str(exc)}` | 阻断，退出码 1 |
| `src/octop_browser/cli.py:620-621` | `Exception`（replay 命令） | `{"status": "failed", "error": str(exc)}` | 阻断，退出码 1 |
| `src/octop_browser/record/daemon.py:32-33` | `Exception`（socket 行解析） | `{"ok": False, "error": str(exc)}` | 阻断该请求 |
| `src/octop_browser/record/replay.py:292-295` | `Exception`（回放总体） | `report.status="failed"`, `report.error=str(exc)` | 阻断，仍写 replay 报告 |

## 2. 对外接口与领域层错误全表

| 错误字面量 / 异常类型 | 产出函数与精确源码行 | 精确触发条件 | 调用方处置动作 |
|---|---|---|---|
| `CDPSessionError("Not connected")` | `src/octop_browser/cdp/client.py:84` | `self._ws is None` 时 `send` | `browser_tool` 判定为断线并重连（`src/octop_browser/tool_interface.py:83-88`） |
| `"Timeout waiting for response to <method>"` | `src/octop_browser/cdp/client.py:100-104` | `asyncio.wait_for` 超过 `cfg.cdp_timeout` | 检查 Chrome 是否卡死 / 调大 `BROWSER_USE_CDP_TIMEOUT` |
| `"CDP send failed for <method>: <exc>"` | `src/octop_browser/cdp/client.py:107-109` | WebSocket 发送抛异常 | 检查连接状态 |
| `"CDP error for <method>: <error>"` | `src/octop_browser/cdp/client.py:113-114` | 响应帧含 `error` 键 | 核对 CDP 方法名与 params |
| `"Connection lost: <exc>"` | `src/octop_browser/cdp/client.py:176` | `_recv_loop` 异常，所有 pending future 置异常 | 同上，触发重连 |
| `"Unknown action '<action>'. Valid: [...]"` | `src/octop_browser/tool_interface.py:122` | `action not in _KNOWN_ACTIONS` | 用 `_KNOWN_ACTIONS`（`:20-43`）校正动作名 |
| `"Invalid parameters for 'close_session': [...]"` | `src/octop_browser/tool_interface.py:128-131` | `close_session` 除 `kill` 外还有 kwargs | 只传 `kill` |
| `"Invalid parameters for '<action>': <exc>"` | `src/octop_browser/tool_interface.py:184`、`:202` | `getattr(sess, action)(**kwargs)` 抛 `TypeError` | 核对动作参数字典 |
| `ValueError("Must provide ref, selector, or (x, y)")` | `src/octop_browser/actions/interact.py:60` | `click` 三者皆空 | 先 `dom_tree` 拿 ref |
| `"Ref '<r>' not found. Call dom_tree() first."` | `src/octop_browser/actions/interact.py:44`、`:150`、`:238`；`src/octop_browser/actions/capture.py:134` | `RefCache.lookup` 返回 `None` | 导航后 ref 失效，重取 DOM |
| `"Selector '<s>' matched no elements."` | `src/octop_browser/actions/interact.py:55` | `DOM.querySelector` 返回 `nodeId=0` | 校正 CSS 选择器 |
| `"Could not resolve ref '<r>'."` | `src/octop_browser/actions/interact.py:242` | `DOM.resolveNode` 无 `objectId` | 重取 DOM |
| `"selector not found"`（JS 内） | `src/octop_browser/actions/interact.py:260` | select 的 selector 分支查不到元素 | 同上 |
| `ValueError("Must provide ref or selector")` | `src/octop_browser/actions/interact.py:270` | `select_value` 两者皆空 | 补 ref 或 selector |
| `"Navigation failed for <url>: <errorText>"` | `src/octop_browser/actions/navigate.py:43` | `Page.navigate` 返回 `errorText` | 检查 URL 可达性 |
| `"Page.captureScreenshot returned empty data"` | `src/octop_browser/actions/capture.py:176` | 截图帧 `data` 为空 | 检查 `max_size` 或页面状态 |
| `"Unknown JS error"` / JS `description` | `src/octop_browser/actions/js_eval.py:29`、`:33` | `Runtime.evaluate` 返回 `subtype=="error"` | 检查表达式语法 |
| `ValueError("Unknown DOM level: <level>")` | `src/octop_browser/dom/builder.py:184` | `level` 不在四态枚举 | 用 `minimal/interactive/full/structured` |
| `ValueError("Unknown event <event>. Valid: [...]")` | `src/octop_browser/hooks.py:37` | `on(event)` 传入非法事件名 | 用四个 `_VALID_EVENTS`（`:14-16`） |
| `ValueError("Invalid browser mode <value>. Expected one of: ...")` | `src/octop_browser/mode.py:36-39` | `normalize_mode` 收到非 `auto/headed/headless` | 校正 `BROWSER_USE_MODE` |
| `"Timeout waiting for condition"` | `src/octop_browser/session.py:501`、`:548` | `wait` 到 `timeout_ms` 仍未满足 | 调大 `--timeout-ms` 或改条件 |
| `"No page target found for tab <id>"` | `src/octop_browser/session.py:134` | `switch_to_target` 在 `/json` 找不到目标 | 重新 `list_tabs` 取有效 id |
| `"Cannot switch tabs when connected via BROWSER_USE_CDP_WS_URL"` | `src/octop_browser/session.py:108-110` | 直连模式调用 `switch_to_target` | 直连模式不支持多标签切换 |
| `RuntimeError("Chrome did not start on <host>:<port> after <N> attempts.")` | `src/octop_browser/cdp/launcher.py:395-398` | `/json/version` 轮询耗尽 | 按 stderr tail 修依赖 / 沙箱 |
| `"Chrome exited immediately (returncode=...) ..."` | `src/octop_browser/cdp/launcher.py:377-380` | 子进程 `poll()` 非 `None` | 读附带的 Chrome stderr tail |
| `"Cannot launch Chrome on remote host '<host>' ..."` | `src/octop_browser/cdp/launcher.py:518-523` | 非本地 host 且端口未占 | 设 `BROWSER_USE_CDP_WS_URL` 或手工起 Chrome |
| `"Chrome/Chromium not found. Install Google Chrome or Chromium."` | `src/octop_browser/cdp/launcher.py:528-531` | `find_chrome()` 返回 `None` | 跑 `install-browser` |
| `RuntimeError("No open page found in Chrome")` | `src/octop_browser/cdp/launcher.py:649` | `/json` 无 page 且新建空白页失败 | 重启 Chrome |
| `"Chromium binary not found"` / `"Chromium verification timed out"` | `src/octop_browser/install.py:239`、`:248` | `verify_chromium` 无二进制 / `--version` 超时 | 重跑安装流水线 |
| `"Chromium binary exists but cannot start (missing system library<hint>). <manual_hint>"` | `src/octop_browser/install.py:264-267` | `returncode==127` 或 stderr 含 `shared libraries` | 按 `manual_hint()` 装系统库 |
| `"Playwright is not installed and OCTOP_SKIP_PLAYWRIGHT_PIP is set; ..."` | `src/octop_browser/install.py:318-321`、`:539-542` | 跳过 pip 引导且包缺失 | 手工 `pip install playwright` 或取消跳过 |
| `"Record daemon is not running. Start it with `octop-browser record daemon-start`."` | `src/octop_browser/record/daemon.py:155-158` | `open_unix_connection` 抛 `OSError`/超时 | 先 `record daemon-start` |
| `"Daemon did not start"` / `"A recording is already active"` / `"No active recording"` / `"Unknown command: <command>"` | `src/octop_browser/record/daemon.py:198`、`:47`、`:66`、`:91` | 启动轮询耗尽 / 重复 start / 空 stop / 非法 command | 按字面量定位 |
| `"Recording has no replayable steps"` / `"Recording has no executable steps"` | `src/octop_browser/record/replay.py:46`、`:284` | 空 steps / 全 skipped | 检查 `steps.json` 生成 |
| `"Could not match target for <id>: <target>"` / `"Could not get DOM snapshot"` | `src/octop_browser/record/replay.py:159-161`、`:116` | 匹配 `not-found` 且兜底失败 / `dom_tree` 失败 | 刷新 DOM 快照与选择器 |
| `"Unsupported verification: <typ>"` / `"Verification failed: <typ>=<value>"` | `src/octop_browser/record/replay.py:414`、`:419` | 未知验证类型 / 验证未通过 | 校正 `verification` 类型 |
| `f"Unknown record command {cmd}"` | `src/octop_browser/cli.py:602` | `_run_record` 未命中分支 | 用 10 个合法子命令 |
| `f"Unknown tool: <name>"` / `"ERROR: <error>"` | `src/octop_browser/mcp_server.py:461`、`:478` | `call_tool` 名称未映射 / 动作失败 | 核对 25 个 Tool 名 |

## 3. 下游错误码 → 本仓错误翻译矩阵

| 下游系统 | 下游原始错误 / 条件 | 本仓拦截位置（`路径:行号`） | 翻译后的本仓错误 |
|---|---|---|---|
| Chrome CDP | 帧含 `error` / 未连接 / 超时 / 连接丢失 | `src/octop_browser/cdp/client.py:84-116`、`:176` | 统一 `CDPSessionError`，再由 `browser_tool`（`src/octop_browser/tool_interface.py:185-212`）收成 `ToolResult(error=...)` |
| Chrome CDP | 启动轮询耗尽 / 子进程提前退出 | `src/octop_browser/cdp/launcher.py:374-398` | `RuntimeError` + `_tail_stderr()` 末 4096 字节 |
| record daemon | socket 不可达 / 超时 | `src/octop_browser/record/daemon.py:152-159` | `{"ok": False, "error": "Record daemon is not running. ..."}` |
| Playwright CDN | HTTP >= 500 / 探测异常 | `src/octop_browser/playwright_download.py:94-104`、`:131-133` | 剔除候选；全失败回落目录顺序（`src/octop_browser/install.py:332-358`） |
| Chromium `--version` | returncode 127 / 缺 `.so` | `src/octop_browser/install.py:256-267` | 精确缺库诊断 + `manual_hint()` |
| 页面 JS | `Runtime.evaluate` 返回 `subtype=="error"` | `src/octop_browser/actions/js_eval.py:28-40` | `ToolResult(error=description)` |

## 4. 失败、跳过与降级标识表（等价 `degraded` 字面量）

本仓源码 **不存在 `degraded` / `reason` 字面量对**；以下为真实存在的跳过 / 降级 / 脱敏标识，Agent 不得据此推断存在统一降级框架。

| 标识字符串字面量 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `{{sensitive_value}}` / `redacted: True` | `src/octop_browser/record/privacy.py:79-80`、`src/octop_browser/record/injected/recorder.js:245` | 敏感字段输入或 `mask-all` 策略 | 明文不落盘，回放时由 `--input` 注入 |
| `{{redacted_value}}` | `src/octop_browser/record/injected/recorder.js:247` | 值命中敏感正则或长度 > 2000 | 同上 |
| `"***"`（URL 查询键掩码） | `src/octop_browser/record/privacy.py:35`、`src/octop_browser/record/injected/recorder.js:33` | `url_query_policy` 非 `none` | 仅掩码查询参数，不改域名 |
| `status: "skipped"` | `src/octop_browser/record/replay.py:213-217`、`:270` | 风控跳转 / 不支持的 step.kind | 不计失败，继续下一步 |
| `reason: "transient_auth_or_risk_redirect"` | `src/octop_browser/record/replay.py:215` | `is_transient_auth_or_risk_url(url)` 为真 | 跳过该 navigate 步骤 |
| `matchedBy: "not-found"` | `src/octop_browser/record/matcher.py:62`、`src/octop_browser/record/replay.py:165` | 目标打分 < 45 | 触发 selector/xpath/bbox JS 兜底 |
| `status: "failed"` | `src/octop_browser/record/replay.py:293`、`:279` | 总体异常或步骤失败 | 写 `failureArtifacts` 与 replay 报告 |
| `{"ok": False, ...}` | `src/octop_browser/record/daemon.py:33`、`:47`、`:66`、`:91` | daemon 层任何业务拒绝 | CLI 退出码 1 |

## 5. 源码锚点对账（source_paths 逐项落地）

| 源码文件 | 本页引用的符号 / 行号 |
|---|---|
| `src/octop_browser/cdp/client.py` | `CDPSessionError`（`:19-20`）、`send`（`:84-116`）、`_recv_loop`（`:176`） |
| `src/octop_browser/cdp/launcher.py` | `_get_ws_url`（`:374-398`）、`find_chrome` 守卫（`:517-531`）、`get_page_ws_url`（`:649`） |
| `src/octop_browser/tool_interface.py` | `_error_result`（`:46-54`）、白名单（`:120-123`）、重连（`:185-210`） |
| `src/octop_browser/session.py` | `dom_tree` 兜底（`:335-344`）、`wait`（`:501`、`:548`）、`switch_to_target`（`:108-134`） |
| `src/octop_browser/actions/navigate.py` | `errorText` 短路（`:37-45`） |
| `src/octop_browser/actions/interact.py` | ref/selector/坐标校验（`:41-60`、`:242`、`:270`） |
| `src/octop_browser/actions/capture.py` | ref 未命中（`:131-135`）、空 `data`（`:172-183`） |
| `src/octop_browser/actions/js_eval.py` | JS 异常解包（`:28-40`） |
| `src/octop_browser/dom/builder.py` | `build` 级别校验（`:184`） |
| `src/octop_browser/hooks.py` | `on` 事件校验（`:36-37`） |
| `src/octop_browser/mode.py` | `normalize_mode`（`:35-39`） |
| `src/octop_browser/record/daemon.py` | `handle` / `dispatch` / `send_request`（`:32-33`、`:47`、`:66`、`:91`、`:155-158`、`:198`） |
| `src/octop_browser/record/replay.py` | `run`（`:46`、`:116`、`:159-161`、`:284`）、`_run_verification`（`:414`、`:419`） |
| `src/octop_browser/install.py` | `verify_chromium`（`:230-272`）、pip 跳过（`:318-321`） |
| `src/octop_browser/cli.py` | `_run_record` / `_run_replay`（`:602`、`:605`、`:621`） |

排障决策树见 [Runbook](../operations/runbook-and-observability.md)，相关开关见 [配置手册](configuration.md)；以上字面量 100% 取自当前工作树源码，禁止推测未出现的错误码，修改前须按 `路径:行号` 回读核验。
