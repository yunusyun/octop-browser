---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/install.py, src/octop_browser/mcp_server.py, src/octop_browser/cli.py]
symbols: [browser_tool, BrowserSession.create, RecordController.start_in_process, ReplayRunner.run, ensure_chromium, call_tool, _run_record]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

本仓面向三类触发角色：终端用户（CLI）、AI Agent / MCP 客户端、宿主 Python 应用；核心业务能力是「让 Agent 以低成本、高命中率驱动一个带持久登录态的真实 Chrome」，并附带录制到语义步骤再到可回放 Skill 的闭环。所有能力最终都通过 `browser_tool` 这一无状态分发入口落到同一 `BrowserSession`（`src/octop_browser/tool_interface.py:91-212`、`src/octop_browser/session.py:198-250`）。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源 (Actors & Triggers)"]
        Human["终端用户 (CLI 子命令)"]
        Agent["AI Agent / MCP Client"]
        Host["宿主 Python 应用"]
        Timer["空闲看门狗 (idle.py)"]
    end
    subgraph domains ["业务能力域"]
        D1["浏览器动作域 (navigate/click/dom_tree...)"]
        D2["会话与生命周期域"]
        D3["录制与回放域"]
        D4["安装与自愈域"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["BrowserSession + CDPClient"]
        C2["RecordController / ReplayRunner"]
        C3["Chromium CDP 外部进程"]
        C4["Playwright CDN / 包管理器"]
    end
    Human --> D1
    Agent --> D1
    Host --> D1
    Agent --> D3
    Human --> D3
    Timer --> D2
    D1 --> C1
    D2 --> C1
    D3 --> C2
    D3 --> C1
    D4 --> C4
    C1 --> C3
    C2 --> C3
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入 / 配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 浏览器动作域 | 导航、DOM 分级输出、按 ref/selector/坐标交互、截图、JS 求值 | `ToolResult`、`ActionMetrics`、`RefCache` | `src/octop_browser/actions/`、`src/octop_browser/dom/builder.py:137-399`、`src/octop_browser/session.py:262-557` | 动作名必须在 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）；点选前须先 `dom_tree` 取得有效 ref | [业务总表](../business/index.md) |
| `DOM-02` | 会话与生命周期域 | profile 端口分配、跨进程 tab 粘连、启动模式决议、空闲回收、关闭与杀进程 | `Profile`、`BrowserSession._registry` | `src/octop_browser/profile.py:95-190`、`src/octop_browser/session.py:198-250`、`src/octop_browser/idle.py:22-151` | `BROWSER_USE_CDP_WS_URL` 直连时禁止 `switch_to_target`（`src/octop_browser/session.py:107-110`）；空闲回收只对本地 host 生效（`src/octop_browser/idle.py:138-139`） | [业务总表](../business/index.md) |
| `DOM-03` | 录制与回放域 | 注入 JS 采集事件、隐私脱敏、语义折叠、变量抽取、目标匹配回放、失败取证、生成 Skill | `RecordingManifest`、`StepsDocument`、`replay report` | `src/octop_browser/record/recorder.py:54-417`、`src/octop_browser/record/replay.py:21-657`、`src/octop_browser/record/semantic.py:333-669` | 单事件上限 `BROWSER_RECORD_MAX_EVENT_BYTES`、每秒上限 `BROWSER_RECORD_MAX_EVENTS_PER_SECOND`（`src/octop_browser/record/settings.py:22-35`）；回放必须有可执行步骤（`src/octop_browser/record/replay.py:45-46`） | [业务总表](../business/index.md) |
| `DOM-04` | 安装与自愈域 | Playwright 引导、CDN 竞速、Chromium 下载、系统依赖与 CJK 字体安装、版本校验、profile 锁自愈 | `InstallEvent`、`InstallStep` | `src/octop_browser/install.py:280-620`、`src/octop_browser/cdp/launch_prep.py:207-251` | `OCTOP_SKIP_PLAYWRIGHT_PIP=1` 时禁止 pip 引导（`src/octop_browser/install.py:123-125`）；最终门禁是 `chrome --version`（`:230-272`） | [业务总表](../business/index.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（路由 / 命令 + `路径:行号`） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 会话建立与 CDP 挂载 | `browser_tool(action=...)`（`src/octop_browser/tool_interface.py:91`）、CLI `navigate`（`src/octop_browser/cli.py:141`） | dispatch → `BrowserSession.create` → `launch_or_attach` → `get_page_ws_url` → `CDPClient.connect` → enable domains | 无会话 → 已连接 | [`wf-01-session-bootstrap.md`](../business/wf-01-session-bootstrap.md) |
| `WF-02` | 页面动作与 DOM 交互 | `dom_tree` / `click` / `type`（`src/octop_browser/session.py:300-479`） | `BrowserSession` → `DOMBuilder.build` → `RefCache.store` → `actions/*` → `CDPClient.send` | ref 新建 → 导航后失效 | [`wf-02-browser-action.md`](../business/wf-02-browser-action.md) |
| `WF-03` | 录制、语义折叠与 Skill 生成 | `record start`（`src/octop_browser/cli.py:346-366`）、`RecordController.start_in_process`（`src/octop_browser/record/recorder.py:350-395`） | daemon → 注入 JS → `events.jsonl` → `SemanticProcessor.process` → `steps.json` → `draft.skill.md` | `recording` → `stopped` | [`wf-03-record-and-semantic.md`](../business/wf-03-record-and-semantic.md) |
| `WF-04` | 回放、校验与失败取证 | `replay run`（`src/octop_browser/cli.py:393-402`）、`ReplayRunner.run`（`src/octop_browser/record/replay.py:25-298`） | `steps.json` → `match_target` → `browser_tool` 动作链 → 验证 → `replay_*.json` | `running` → `passed` / `failed` | [`wf-04-replay-and-verification.md`](../business/wf-04-replay-and-verification.md) |
| `WF-05` | Chromium 安装与启动自愈 | `install-browser`（`src/octop_browser/cli.py:125-138`）、`ensure_chromium`（`src/octop_browser/install.py:280-369`） | pip 引导 → CDN 竞速 → `playwright install` → `install-deps` → `verify_chromium` → `prepare_chrome_launch` | 缺失 / 损坏 → 可启动 | [`wf-05-install-and-selfheal.md`](../business/wf-05-install-and-selfheal.md) |
| `WF-06` | 会话回收与空闲治理 | `close_session`（`src/octop_browser/tool_interface.py:125-161`）、`BrowserIdleController._run`（`src/octop_browser/idle.py:111-129`） | `_drop_session` → `CDPClient.close` → `Browser.close` → `pkill` 兜底 | 活跃 → 已回收 | [`wf-06-session-teardown.md`](../business/wf-06-session-teardown.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **单一分发入口不变量**：CLI、MCP、Python API 三条路径的动作名最终都经 `getattr(sess, action)` 落到 `BrowserSession` 方法（`src/octop_browser/tool_interface.py:179-181`）；`src/octop_browser/mcp_server.py:349-364` 的 `_ACTION_MAP` 与 `src/octop_browser/cli.py:412-423` 的 `_ACTION_ALIAS` 只是别名层，新增动作必须同时补齐两处映射与 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）。
2. **ref 导航失效不变量**：任何跨文档导航必须调用 `RefCache.invalidate()`；`navigate` / `go_back` / `go_forward` / `reload`（`src/octop_browser/actions/navigate.py:25-87`）与 `switch_to_target`（`src/octop_browser/session.py:141`）均已遵守，新增导航类动作漏调即会给出过期 `nodeId`。
3. **直连模式切页禁止不变量**：`cfg.cdp_ws_url` 非空时 `switch_to_target` 直接抛 `RuntimeError`（`src/octop_browser/session.py:107-110`），`_find_blank_target_id` 也返回 `None`（`src/octop_browser/session.py:714-715`）；远程 Chrome 不得假设能操作多标签。
4. **敏感值脱敏不变量**：录制的注入 JS 与 Python 侧双重脱敏，敏感输入写为 `{{sensitive_value}}`（`src/octop_browser/record/privacy.py:61-81`、`src/octop_browser/record/injected/recorder.js:243-249`）；回放时 `--input` 才注入真值（`src/octop_browser/record/replay.py:566-570`），明文密码禁止落盘。
5. **本地 host 不硬编码不变量**：所有 CDP HTTP 探测均取 `cfg.cdp_host`（`src/octop_browser/cdp/launcher.py:369`、`:421-437`、`src/octop_browser/session.py:121`）；`localhost` 只作为默认值出现于 `src/octop_browser/settings.py:141`。

业务域细节见 [业务能力与流程总清单](../business/index.md)，实体字段见 [核心数据模型](../business/domain-models/index.md)；以上不变量的锚点均取自当前工作树字面源码，改规则前须回读核验。
