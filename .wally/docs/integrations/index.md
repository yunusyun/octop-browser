---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/install.py, src/octop_browser/record/daemon.py, src/octop_browser/record/recorder.py, src/octop_browser/session.py]
symbols: [CDPClient, launch_or_attach, get_page_ws_url, ensure_chromium, install_chromium_stream, send_request, RecordDaemon.dispatch, RecordSession._on_binding_called]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/chrome-cdp.md]
---

# 上下游集成与调用拓扑总览

汇总本仓「上游被谁调 ↔ 下游调了谁」的双向拓扑，并登记 3 个带真实字典契约的下游边界。本仓无 HTTP 服务端、无 RPC 框架、无 MQ；出向边界全部是本地进程 / 文件 / WebSocket / 子进程。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        In1["CLI / MCP / Python API"]
        In2["宿主 Agent / 录制守护"]
    end
    subgraph internal ["本仓编排与业务封装层"]
        Biz["browser_tool / BrowserSession"]
        Wrap["动作封装 (actions/*) / recorder"]
        Base["CDPClient / aiohttp / Unix socket"]
    end
    subgraph outbound ["外部下游系统"]
        D1["Chromium CDP (WS + /json HTTP)"]
        D2["Playwright CDN / 包管理器 / pip"]
        D3["record-daemon (独立进程 IPC)"]
    end
    In1 --> Biz
    In2 --> Biz
    Biz --> Wrap
    Biz --> Base
    Wrap --> Base
    Base --> D1
    Base --> D2
    Base --> D3
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| `browser_tool` / `BrowserSession` | `src/octop_browser/tool_interface.py`、`src/octop_browser/session.py` | CLI `_run_action`（`src/octop_browser/cli.py:523`）、MCP `call_tool`（`src/octop_browser/mcp_server.py:475`）、`ReplayRunner.run`（`src/octop_browser/record/replay.py:56`） | `actions/*`、`src/octop_browser/dom/builder.py`、`src/octop_browser/cdp/client.py` | [`chrome-cdp`](downstream/chrome-cdp.md) | [`api-service`](../architecture/api-service.md) |
| `CDPClient` | `src/octop_browser/cdp/client.py` | `_InternalCDPSession.connect`（`src/octop_browser/session.py:63`）、`RecordController.start_in_process`（`src/octop_browser/record/recorder.py:357-358`） | 无（最底层传输） | [`chrome-cdp`](downstream/chrome-cdp.md) | [`core-engine`](../architecture/core-engine.md) |
| `launcher` / `launch_prep` | `src/octop_browser/cdp/launcher.py`、`src/octop_browser/cdp/launch_prep.py` | `_InternalCDPSession.connect`（`src/octop_browser/session.py:59`）、`RecordController._attach`（`src/octop_browser/record/recorder.py:336`） | `src/octop_browser/profile.py`、`src/octop_browser/settings.py` | [`chrome-cdp`](downstream/chrome-cdp.md)（HTTP `/json*` + Chrome 进程） | [`core-engine`](../architecture/core-engine.md) |
| `install` / `playwright_download` / `linux_deps` | `src/octop_browser/install.py` 等 | CLI `main`（`src/octop_browser/cli.py:637-643`）、MCP `_handle_install_browser`（`src/octop_browser/mcp_server.py:377`） | `src/octop_browser/cdp/launcher.py` 的缓存查找 | [`playwright-installer`](downstream/playwright-installer.md) | [`installer`](../architecture/installer.md) |
| `src/octop_browser/record/daemon.py` | `src/octop_browser/record/daemon.py` | CLI `_run_record`（`src/octop_browser/cli.py:543-585`）、MCP `call_tool`（`src/octop_browser/mcp_server.py:401-457`） | `RecordController`、`RecordingStore` | [`record-daemon`](downstream/record-daemon.md) | [`async-job-worker`](../architecture/async-job-worker.md) |
| `src/octop_browser/record/recorder.py` | `src/octop_browser/record/recorder.py` | `RecordDaemon.dispatch`（`src/octop_browser/record/daemon.py:55-59`）、CLI `--duration` 分支（`src/octop_browser/cli.py:557-571`） | `src/octop_browser/cdp/client.py`、`src/octop_browser/cdp/launcher.py`、`src/octop_browser/record/store.py`、`src/octop_browser/record/semantic.py` | [`chrome-cdp`](downstream/chrome-cdp.md)、[`record-daemon`](downstream/record-daemon.md) | [`async-job-worker`](../architecture/async-job-worker.md) |
| `ReplayRunner` | `src/octop_browser/record/replay.py` | CLI `_run_replay`（`src/octop_browser/cli.py:617`）、MCP `call_tool`（`src/octop_browser/mcp_server.py:451-457`） | `browser_tool`（再次回到编排层） | [`chrome-cdp`](downstream/chrome-cdp.md) | [`record-replay-engine`](../architecture/record-replay-engine.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> **强制区分传输底座与业务封装层**：下表第 5 列列出真正组装业务字典的封装模块，禁止只登记 `CDPClient` 底座而把 `src/octop_browser/session.py` / `actions/*` / `src/octop_browser/record/recorder.py` 的字典层省略；逐方法键值在专页独立展开。

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层传输基类（`路径:行号`） | **本仓业务封装文件（组装参数层）** | 封装方法数 | 超时 / 重试配置 | 出向字典契约专页 |
|---|---|---|---|---|---|---|---|
| `chrome-cdp` | 页级 CDP 命令、DOM 快照、输入事件、截图、页签发现与 Chrome 进程启停 | WebSocket JSON-RPC 帧 `{"id","method","params"}`；响应含 `error` 即失败；HTTP `/json/version` 需 `webSocketDebuggerUrl` | `CDPClient.send`（`src/octop_browser/cdp/client.py:75-116`）、`aiohttp`（`src/octop_browser/cdp/launcher.py:382-389`） | `src/octop_browser/session.py`、`src/octop_browser/actions/{navigate,interact,capture,js_eval}.py`、`src/octop_browser/record/recorder.py` | 20+ CDP 方法与 4 个 HTTP 端点 | `cdp_timeout` 默认 30s，不自动重试；启动轮询 `launch_retries=20` × `launch_delay=0.25s` | [`downstream/chrome-cdp.md`](downstream/chrome-cdp.md) |
| `playwright-installer` | 引导 pip 包、竞速 CDN、下载 Chromium、安装系统库与 CJK 字体、版本校验 | 子进程 `returncode == 0`；最终 `chrome --version` 成功；HTTP 探测 `status < 500` | `subprocess.run` / `create_subprocess_exec`（`src/octop_browser/install.py:159-164`、`:385-390`）、`urllib.request.urlopen`（`src/octop_browser/playwright_download.py:86-105`） | `src/octop_browser/install.py`、`src/octop_browser/playwright_download.py`、`src/octop_browser/linux_deps.py` | 6 类子进程命令 + 1 个 HTTP 探测 + 4 键事件流 | CDN 探测 4s；`--version` 10s；竞速胜者逐个回退尝试，无上限重试 | [`downstream/playwright-installer.md`](downstream/playwright-installer.md) |
| `record-daemon` | 跨 CLI 调用的长期录制会话（start/stop/status/shutdown） | Unix domain socket 单行 JSON；响应 `ok == true` 为成功 | `asyncio.open_unix_connection`（`src/octop_browser/record/daemon.py:149-151`）、`start_unix_server`（`:114`） | `src/octop_browser/cli.py:537-607`、`src/octop_browser/mcp_server.py:395-457`、`src/octop_browser/record/daemon.py:39-91` | 5 个命令（ping/start/stop/status/shutdown） | `send_request` 默认 5s，`is_running` 1s；`ensure_daemon` 30 × 0.1s 轮询 | [`downstream/record-daemon.md`](downstream/record-daemon.md) |

仓外黑盒边界（Chrome 内部实现、CDN 服务端、宿主包管理器）不在本仓内，详见 [认知边界声明](../operations/boundary.md)；字段级入向→出向变形见 [参数映射矩阵](topology-and-mapping.md)。

## 4. 下游登记维护约定

新增出向边界必须在第 3 节登记传输底座与业务封装层，并在下游目录独立成篇展开完整字典键；禁止只登记底层传输类而省略业务字典，详见 [参数映射矩阵](topology-and-mapping.md) 与 [认知边界声明](../operations/boundary.md)。
