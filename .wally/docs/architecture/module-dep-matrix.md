---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/dom/builder.py, src/octop_browser/profile.py, src/octop_browser/settings.py, src/octop_browser/idle.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py]
symbols: [browser_tool, BrowserSession, CDPClient, launch_or_attach, OctopSettings, ProfileManager, idle_controller_for, ReplayRunner]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md, integrations/index.md]
---

# 仓内模块依赖矩阵与影响面图谱

刻画单仓内 7 个组件之间的真实 import / 动态分发 / 子进程调用边，标出改签名即触发全仓回归的高扇入底座，并登记为规避循环引用而写在函数体内部的延迟导入。本仓为单仓模式，无跨仓 `repo_deps` 边；外部下游依赖见 [上下游集成总览](../integrations/index.md)。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    Cli["cli.py"] --> Tool["tool_interface.py"]
    Mcp["mcp_server.py"] --> Tool
    PyApi["__init__.py"] --> Tool
    Tool --> Session["session.py"]
    Tool --> Profile["profile.py"]
    Session --> Client["cdp/client.py"]
    Session --> Launcher["cdp/launcher.py"]
    Session --> Dom["dom/builder.py"]
    Session --> Actions["actions/*"]
    Session --> Idle["idle.py"]
    Recorder["record/recorder.py"] --> Launcher
    Replay["record/replay.py"] --> Tool
    Profile --> Settings["settings.py"]
    Idle --> Settings
    Client --> Settings
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质（Import 调用 / 动态分发 / 子进程 / 共享表） | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| [`ui-and-cli`](ui-and-cli.md) CLI | `api-service` | 同步函数调用 | `browser_tool(action=..., profile=..., mode=..., **kwargs)` | `src/octop_browser/cli.py:523-525` |
| [`ui-and-cli`](ui-and-cli.md) MCP | `api-service` | 同步函数调用 | `browser_tool(action=action, **arguments)` | `src/octop_browser/mcp_server.py:475` |
| `api-service`（`browser_tool`） | `api-service`（`BrowserSession`） | 惰性创建 + `getattr` 动态分发 | `_get_or_create_session` / `getattr(sess, action)` | `src/octop_browser/tool_interface.py:57-68`、`:179-181` |
| `api-service`（`BrowserSession.create`） | `data-and-adapter` | 同步函数调用 | `ProfileManager.get_or_create(profile)` | `src/octop_browser/session.py:226-228` |
| `api-service`（`_InternalCDPSession.connect`） | `core-engine` | 同步函数调用 | `launch_or_attach` / `get_page_ws_url` / `CDPClient.connect` | `src/octop_browser/session.py:59-63` |
| `api-service`（`dom_tree`） | `core-engine` | 同步函数调用 + `CDPClient.send` | `DOMBuilder(dom=root, ..., ref_cache=...).build(level)` | `src/octop_browser/session.py:306-326` |
| `api-service`（动作方法） | `core-engine`（`actions/*`） | 同步函数调用 | `interact.click` / `capture.screenshot` / `js_eval.eval_js` | `src/octop_browser/session.py:385-487` |
| `api-service`（`_InternalCDPSession.__init__`） | `async-job-worker` | 同步函数调用 | `idle_controller_for(profile, cfg)` | `src/octop_browser/session.py:39-41` |
| `core-engine`（`launcher`） | `data-and-adapter` | 函数内延迟导入 | `from octop_browser.settings import settings` | `src/octop_browser/cdp/launcher.py:161`、`:365`、`:435`、`:506`、`:637` |
| `core-engine`（`client`） | `data-and-adapter` | 模块级导入 | `_settings.cdp_timeout` / `_settings.cdp_max_message_size` | `src/octop_browser/cdp/client.py:14`、`:48`、`:69` |
| `data-and-adapter`（`profile`） | `data-and-adapter`（`settings`） | 模块级导入 | `settings as _settings` 决定 `cdp_port_start` | `src/octop_browser/profile.py:12`、`:158` |
| `async-job-worker`（`idle.reap_now`） | `api-service` + `core-engine` | 函数内延迟导入（避免循环） | `_drop_session` / `terminate_browser` | `src/octop_browser/idle.py:75-76`、`:79-83` |
| `async-job-worker`（`recorder`） | `core-engine` | 同步函数调用 | `launch_or_attach` / `get_page_ws_url` / `CDPClient` | `src/octop_browser/record/recorder.py:21`、`:336-339` |
| `record-replay-engine`（`ReplayRunner`） | `api-service` | 同步函数调用（作为动作编排上层） | `browser_tool("navigate"/"dom_tree"/"click"/"fill", ...)` | `src/octop_browser/record/replay.py:14`、`:56`、`:120-145` |
| `async-job-worker`（`daemon`） | `record-replay-engine` | 独立子进程 + Unix socket | `RecordController.start_in_process` / `send_request` | `src/octop_browser/record/daemon.py:14`、`:55-59`、`:176-187` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（改签名必须全仓搜索调用点并跑全量单测）**：
  1. `src/octop_browser/settings.py:109-185` 的 `OctopSettings` / `settings` 被 `src/octop_browser/profile.py`、`src/octop_browser/cdp/client.py`、`src/octop_browser/cdp/launcher.py`、`src/octop_browser/session.py`、`src/octop_browser/idle.py`、`src/octop_browser/record/recorder.py` 至少 6 个模块依赖；新增字段必须同时补 `default_factory` 与测试隔离考虑（`tests/unit/conftest.py:23-35` 会清空 `BROWSER_USE_*`）。
  2. `src/octop_browser/cdp/client.py:30-177` 的 `CDPClient.send` 被 `src/octop_browser/session.py`、`actions/*`、`src/octop_browser/record/recorder.py` 共用；`send` 的 `{"id","method","params"}` 帧结构或 `result` 解包规则一改，全仓动作失效。
  3. `src/octop_browser/models.py:20-33` 的 `ToolResult` 是 `BrowserSession` 全部方法与 `browser_tool()` 的统一返回类型；字段增删会波及 CLI 渲染（`src/octop_browser/cli.py:502-511`）、MCP 文本拼装（`src/octop_browser/mcp_server.py:476-479`）与回放报告（`src/octop_browser/record/replay.py:56-63`）。
  4. `src/octop_browser/tool_interface.py:91-212` 的 `browser_tool` 同时被 CLI、MCP、`src/octop_browser/record/replay.py` 调用；动作名白名单 `_KNOWN_ACTIONS`（`:20-43`）与两处别名表必须同步。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：
  - `src/octop_browser/idle.py:75-76` 延迟导入 `terminate_browser` 与 `_drop_session`，因为 `src/octop_browser/session.py` 已在模块级导入 `idle`，反向在模块级导入会成环。
  - `src/octop_browser/session.py:156-158` 与 `src/octop_browser/tool_interface.py:141-143` 延迟导入 `terminate_browser`，避免 kill 路径回环到 launcher。
  - `src/octop_browser/cdp/launcher.py:161`、`:365`、`:435`、`:506`、`:536-539`、`:637` 延迟导入 `settings` 与 `launch_prep`，因 `launch_prep` 又依赖 `profile`。
  - `src/octop_browser/mcp_server.py:489-496` 延迟导入 `os` / `uvicorn` / `starlette` / `SseServerTransport`，仅 SSE 分支需要，默认 stdio 不加载 Web 栈。
  - `src/octop_browser/session.py:119`、`:542`、`:800` 与 `src/octop_browser/record/recorder.py` 在函数体内导入 `aiohttp` / `asyncio`，属于局部依赖收敛，非环规避。
- **内嵌资产 / 跨进程边界约定**：
  - `src/octop_browser/record/injected/recorder.js` 是注入浏览器的 JS 资产，由 `src/octop_browser/record/recorder.py:152-163` 读取并拼接配置后下发；修改采集字段必须 Python 侧 `src/octop_browser/record/semantic.py` 与 JS 侧同步，详见 [高危雷区](../operations/pitfalls-and-adr.md)。
  - `src/octop_browser/record/daemon.py` 通过 `python -m octop_browser.record.daemon` 拉起独立进程（`src/octop_browser/record/daemon.py:176-187`），与 CLI/MCP 之间只有 Unix socket 单行 JSON 协议，无共享内存。

## 4. 跨仓依赖矩阵（`repo_deps` · 多仓工作区适用）

本仓为 **单仓模式**（`workspaceMode: single-repo`），`git ls-files` 中不存在第二个纳管仓库，故 `repo_deps` 为空数组，不产生任何跨仓依赖边，也不存在跨仓环；对 Chromium CDP、Playwright CDN 与包管理器的调用属于仓外系统依赖，按 [下游契约专页](../integrations/index.md) 记录，不伪装成仓到仓边。

依赖边证据均取自当前工作树字面源码；评估重构前请沿 [组件技术架构总表](index.md) 与 [共变清单](../operations/pitfalls-and-adr.md) 复核调用点。
