---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop_browser/__init__.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py, pyproject.toml]
symbols: [browser_tool, BrowserSession, _InternalCDPSession, CDPClient, launch_or_attach, main, _main]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

本仓是纯 Python 3.11+ 库形态，无长驻 HTTP 服务：进程由 CLI 单次命令、MCP stdio 客户端或宿主 Python 代码拉起，通过 `websockets` 直连 Chrome DevTools Protocol（不经 Playwright 运行时驱动），并按需拉起本地 Chromium 子进程。对外暴露三套等价入口，全部收敛到同一条 `browser_tool → BrowserSession → _InternalCDPSession → CDPClient → Chrome` 分层链（`src/octop_browser/tool_interface.py:91-212`、`src/octop_browser/session.py:33-72`）。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        PyApi["Python API"]
        Cli["CLI 命令树"]
        Mcp["MCP stdio/SSE"]
    end
    subgraph engine ["编排与引擎层"]
        Dispatch["browser_tool 分发"]
        Session["BrowserSession"]
        CdpClient["CDPClient / DOM / actions"]
        Launcher["launcher 进程自愈"]
    end
    Chrome["Chromium CDP 外部进程"]
    PyApi --> Dispatch
    Cli --> Dispatch
    Mcp --> Dispatch
    Dispatch --> Session
    Session --> CdpClient
    Session --> Launcher
    CdpClient --> Chrome
    Launcher --> Chrome
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | `src/octop_browser/cli.py:96-404`、`src/octop_browser/mcp_server.py:24-347`、`src/octop_browser/__init__.py:15-28` | argparse 子命令注册、MCP Tool Schema、包根导出 | 禁止在此直接拼 CDP 报文或读写 profile 状态文件 |
| 编排与会话层 | `src/octop_browser/tool_interface.py:57-212`、`src/octop_browser/session.py:174-903` | 按 profile 复用会话、动作分发、钩子与计量、无状态错误兜底 | 禁止耦合具体 WebSocket 帧结构 |
| 核心引擎层 | `src/octop_browser/cdp/client.py:30-177`、`src/octop_browser/cdp/launcher.py:497-712`、`src/octop_browser/dom/builder.py:137-399`、`src/octop_browser/actions/` | CDP 命令编解码、Chrome 进程自愈、DOM 分级与 ref 分配、输入事件组装 | 禁止硬编码 `localhost`，一律走 `cfg.cdp_host` |
| 存储与适配层 | `src/octop_browser/profile.py:95-190`、`src/octop_browser/record/store.py:14-162`、`src/octop_browser/settings.py:109-185` | profile 端口与 sticky target、录制产物 JSON/JSONL、环境变量单例 | 外部地址与凭据一律走配置项，禁止明文落库 |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
<pyproject.toml:49-50> [project.scripts] octop-browser -> cli.main() (src/octop_browser/cli.py:631)
  ├─ [1. parse] cli.py:96 _build_parser() -> 注册 24 个顶层命令 + record/replay 子命令
  ├─ [2. dispatch] cli.py:514 _run_action() -> browser_tool(action, profile, mode, **kwargs) (cli.py:523)
  ├─ [3. config] settings.py:109 OctopSettings() -> default_factory 逐字段读 BROWSER_USE_* (settings.py:128-180)
  ├─ [4. session] session.py:198 BrowserSession.create() -> ProfileManager.get_or_create (profile.py:165)
  ├─ [5. connect] session.py:49 _InternalCDPSession.connect() -> launcher.launch_or_attach (cdp/launcher.py:497)
  │    └─ [5a. direct] 若 cfg.cdp_ws_url 非空则跳过 launcher 直连 (session.py:55-57)
  ├─ [6. domains] CDPClient.enable_domain(Page/DOM/Runtime) (cdp/client.py:124-126) + _apply_viewport (session.py:74-96)
  └─ [7. shutdown] session.py:887 close(kill=False) -> _InternalCDPSession.close (session.py:149-163)
       └─ [if kill] idle.reap_now 或 launcher.terminate_browser (cdp/launcher.py:440-494)
```

MCP 形态改由 `src/octop_browser/mcp_server.py:482-530` 的 `_main()` 装配：默认 `stdio_server()`，仅当 `MCP_PORT` 环境变量存在时才切换为 uvicorn + `SseServerTransport("/messages/")` 的 SSE HTTP 服务（`src/octop_browser/mcp_server.py:491-525`），二者共用 `app.call_tool()` 分发（`src/octop_browser/mcp_server.py:391-479`）。

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 会话归属与复用 | `_registry` / `_get_or_create_session`（`src/octop_browser/tool_interface.py:17`、`:57-68`） | 以 `profile` 名为键复用 `BrowserSession`；断线错误触发 `_drop_session` 后自动重连一次（`src/octop_browser/tool_interface.py:83-88`、`:185-210`） |
| 配置覆盖优先级 | `BrowserSession.create(settings=...)`（`src/octop_browser/session.py:226`） | 显式 `settings` 参数 > 模块级单例（`src/octop_browser/settings.py:185`）；单例在导入时固化，单测必须新建实例 |
| 并发、子进程与守护任务 | `asyncio.create_task`（`src/octop_browser/cdp/client.py:72`）、`subprocess.Popen`（`src/octop_browser/cdp/launcher.py:578`）、`BrowserIdleController._run`（`src/octop_browser/idle.py:111-129`） | CDP 接收循环为单后台 task；Chrome 用 `start_new_session=True` 脱离短命 CLI 进程；空闲回收仅对本地 host 生效 |
| 缓存与指纹失效 | `RefCache.invalidate()`（`src/octop_browser/dom/refs.py:23-25`） | 任何导航类动作（`navigate` / `go_back` / `go_forward` / `reload` / `switch_to_target`）必须先清 ref，否则拿到过期 `nodeId` |
| 异常到结果映射 | `_error_result`（`src/octop_browser/tool_interface.py:46-54`）、`CDPSessionError`（`src/octop_browser/cdp/client.py:19-20`） | 所有动作异常收敛为 `ToolResult(success=False)`，不向调用方抛裸异常；全表见 [错误码字典](../contracts/error-codes.md) |
| 外部边界与默认降级 | `find_chrome()`（`src/octop_browser/cdp/launcher.py:150-187`）、`_find_playwright_chromium()`（`:84-123`） | 系统 Chrome 缺失时回退 Playwright 下载缓存；远程 host 拒绝本地拉起并提示改设 `BROWSER_USE_CDP_WS_URL`（`:517-523`），详见 [上下游集成总览](../integrations/index.md) |

分层细节沿 [组件技术架构总表](../architecture/index.md) 展开，进程与端口边界见 [部署与运行时](../operations/deployment-and-runtime.md)；上述锚点均取自当前工作树字面源码，修改前须回读核验。

## 4. 分层图维护约定

修改分层或新增组件须同步第 1 节拓扑图与表格，并更新 [组件技术架构总表](../architecture/index.md) 与 [认知边界声明](../operations/boundary.md)；拓扑图节点数保持不超过 15 个且含特殊字符的标签一律加英文双引号。
