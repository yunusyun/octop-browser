---
kind: component
scope: core-engine
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/launch_prep.py, src/octop_browser/dom/builder.py, src/octop_browser/dom/refs.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/actions/js_eval.py, src/octop_browser/mode.py]
symbols: [CDPClient, CDPSessionError, launch_or_attach, get_page_ws_url, find_chrome, prepare_chrome_launch, DOMBuilder, DOMLevel, RefCache, navigate, click, screenshot, eval_js, resolve_headless]
upstream: [architecture/api-service.md, architecture/index.md]
downstream: [integrations/downstream/chrome-cdp.md, architecture/data-and-adapter.md]
---

# CDP 传输、Chrome 进程与 DOM 引擎（Core Engine）

本引擎解决「不依赖 Playwright 运行时、直接用 WebSocket 帧驱动真实 Chrome，并把 `DOM.getDocument` 快照压成低 token 的四级视图」这一核心问题。持有全局不变量与关键阈值；所有发往 Chrome 的完整报文字段集中在 [Chrome CDP 下游契约](../integrations/downstream/chrome-cdp.md) 展开，本页只描述引擎机制与流程。

## 1. 引擎核心不变量（Hard Invariants）

1. **单连接单页不变量**：一个 `_InternalCDPSession` 只持有 1 个 `CDPClient` 与 1 个 `RefCache`（`src/octop_browser/session.py:42-46`）；切页必须重建 `CDPClient` 并 `ref_cache.invalidate()`（`src/octop_browser/session.py:136-142`）。
2. **帧 ID 单调递增不变量**：`CDPClient._id` 每次 `send` 自增作为 `msg_id`，`_pending[msg_id]` 保存 `asyncio.Future`，接收循环按 `id` 回填（`src/octop_browser/cdp/client.py:89-96`、`:157-162`）；乱序或重复 `id` 会令动作永久挂起。
3. **接收帧上限不变量**：`websockets.connect(..., max_size=_settings.cdp_max_message_size)`（`src/octop_browser/cdp/client.py:67-70`），默认 32 MiB，用于避免大截图触发 WebSocket 1009；`0` 表示禁用上限。
4. **ref 导航失效不变量**：`RefCache.invalidate()` 必须在任何跨文档导航前调用；四个导航动作各自首行调用（`src/octop_browser/actions/navigate.py:28`、`:63`、`:73`、`:83`）。
5. **本地 host 配置化不变量**：所有 CDP HTTP 探测拼装 `cfg.cdp_host`，禁止字面 `localhost`（`src/octop_browser/cdp/launcher.py:369`、`:421-437`）；`localhost` 仅作为 `OctopSettings` 默认值。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class CDPClient {
        +send(method, params) dict
        +enable_domain(domain)
        +connect(ws_url)
        +close()
        -_recv_loop()
    }
    class RefCache {
        +store(ref, node_id)
        +lookup(ref) int
        +invalidate()
    }
    class DOMBuilder {
        +build(level) str
        -_walk(node, ...)
    }
    class Launcher {
        +launch_or_attach(profile, headless) str
        +get_page_ws_url(port, profile) str
        +find_chrome() str
    }
    DOMBuilder --> RefCache : 写入 ref 映射
    CDPClient ..> Launcher : 由会话装配连接
```

| 核心符号（类 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `CDPClient` | `src/octop_browser/cdp/client.py:30-177` | `_ws`、`_pending`、`_listeners`、`_recv_task`、`_id` | 单页 WebSocket 连接，进程内按会话实例创建、关闭时取消接收 task |
| `CDPSessionError` | `src/octop_browser/cdp/client.py:19-20` | — | 未连接 / 超时 / CDP error / 连接丢失的统一异常，供 `browser_tool` 判定重连 |
| `DOMBuilder` | `src/octop_browser/dom/builder.py:137-399` | `_dom` / `_url` / `_title` / `_ref_cache` | 一次 `dom_tree` 调用内构建四级文本，无跨调用状态 |
| `RefCache` | `src/octop_browser/dom/refs.py:6-29` | `_refs: dict[str, int]` | 与 `_InternalCDPSession` 同生命周期，导航即清空 |
| `launch_or_attach` / `get_page_ws_url` | `src/octop_browser/cdp/launcher.py:497-615`、`:618-671` | 复用 Chrome 端口与 sticky target | 每次会话创建时调用；前者可拉起子进程，后者选页级 WS URL |
| `prepare_chrome_launch` | `src/octop_browser/cdp/launch_prep.py:207-228` | `XDG_RUNTIME_DIR`、profile 锁 | 启动前自愈，返回 `(profile, env)` 供 `Popen` 使用 |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
CDPClient.send(method, params) (src/octop_browser/cdp/client.py:75)
  ├─ [Stage 1: guard] self._ws is None -> raise CDPSessionError("Not connected") (:83-84)
  ├─ [Stage 2: 组帧] json.dumps({"id": msg_id, "method": method, "params": params or {}}) (:91-93)
  ├─ [Stage 3: future] loop.create_future() + _pending[msg_id] (:94-96)
  ├─ [Stage 4: 等待] asyncio.wait_for(future, timeout=self._timeout) (:99)
  │    └─ TimeoutError -> CDPSessionError("Timeout waiting for response to <method>") (:100-104)
  ├─ [Stage 5: 解包] "error" in result -> raise；否则 return result.get("result", {}) (:113-116)
  └─ [Stage 6: tracker] activity_started/finished 刷新空闲时间戳 (:85-87, :110-112)
Chrome 启动 (cdp/launcher.py:497)
  ├─ [if 端口已占] _port_in_use -> 直接 _get_ws_url 重连 (:508-514)
  ├─ [elif 远程 host] 拒绝拉起，提示设 BROWSER_USE_CDP_WS_URL (:517-523)
  ├─ [find_chrome] 显式 bin > 系统路径 > PATH > Playwright 缓存 (:150-187)
  ├─ [_build_flags] 固定旗标 + 条件旗标 (:190-232)
  ├─ [prepare] ensure_xdg_runtime_dir / ensure_profile_writable / pkill / 清锁 (launch_prep.py:207-228)
  ├─ [Popen] start_new_session=True（macOS headed 例外）(:566-578)
  └─ [_get_ws_url] 轮询 /json/version 共 launch_retries 次、间隔 launch_delay (:350-398)
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务 / 性能作用（修改影响） |
|---|---|---|---|
| `_LOAD_EVENT_TIMEOUT_SECONDS` | `5.0` | `src/octop_browser/actions/navigate.py:13` | `Page.loadEventFired` 最多等 5s，超时仍返回成功；改小会让慢页面动作提前返回 |
| `_CLONE_NEWUSER` | `0x10000000` | `src/octop_browser/cdp/launcher.py:48` | 探测内核是否允许非特权 user namespace，决定 `--no-sandbox` |
| `_PROBE_TIMEOUT_S` | `4.0` | `src/octop_browser/playwright_download.py:20` | CDN 竞速探测超时，属安装引擎 |
| `_subtree_text(limit)` | `300` | `src/octop_browser/dom/builder.py:80-94` | 单元素文本截断上限，控制 `interactive` / `full` 输出 token |
| `_INTERACTIVE_TAGS` / `_INTERACTIVE_ROLES` / `_SKIP_TAGS` | 三个 frozenset | `src/octop_browser/dom/builder.py:12-61` | 决定哪些节点发 ref、哪些递归跳过；扩角色集合会改变 ref 编号与回放匹配 |
| `estimated_tokens` | `len(content) // 4` | `src/octop_browser/session.py:327`、`:840` | 统一 token 估算口径，新增输出动作必须沿用 |
| `--headless=new` 追加条件 | `resolve_headless(mode) == True` | `src/octop_browser/mode.py:55-75`、`src/octop_browser/cdp/launcher.py:221-222` | `auto` 在 macOS/Windows 恒为有头；Linux 需 `$DISPLAY` 或 `$WAYLAND_DISPLAY` |

## 4. DOM 四级输出与输入事件组装

| 输出级别 | 构造函数（`路径:行号`） | 输出内容与成本 | 消费方 |
|---|---|---|---|
| `minimal` | `src/octop_browser/dom/builder.py:298-302` | 仅 `Page: url / title` + 交互元素计数，约 50 token | 调用方粗查页面 |
| `interactive` | `src/octop_browser/dom/builder.py:304-335` | 带 `[ref=...]` 的可点/可输入元素清单，默认级别 | Agent 点选前的必读快照 |
| `full` | `src/octop_browser/dom/builder.py:337-357` | 结构标签缩进 + 交互元素，约 1k–3k token | 需要页面全文时 |
| `structured` | `src/octop_browser/dom/builder.py:359-399` | JSON（键 `url` / `title` / `elements[]`），供程序解析 | 回放 `match_target`（`src/octop_browser/record/matcher.py:13-16`） |

输入事件分别落在 `src/octop_browser/actions/interact.py:74-84`（两次 `Input.dispatchMouseEvent`）、`:103-104`（逐字符 `Input.dispatchKeyEvent` 的 `char`）、`:180-198`（`fill` 的 Ctrl/Meta+A、Backspace 与逐字符）与 `:226-272`（`select` 的 `Runtime.callFunctionOn`）；截图与 JS 求值分别见 `src/octop_browser/actions/capture.py:87-228` 与 `src/octop_browser/actions/js_eval.py:12-59`。导航动作在 `src/octop_browser/actions/navigate.py:25-87`，其中 `Page.navigate` 失败以 `errorText` 短路（`:37-45`）。

## 5. 共变耦合与扩展清单（Agent Co-Change Playbook）

- **新增 CDP 命令**：先确认报文键集合写入 [`chrome-cdp.md`](../integrations/downstream/chrome-cdp.md) 的字典表 → 在对应 `actions/*.py` 或 `src/octop_browser/session.py` 组 `params` → 若为导航类动作必须调 `RefCache.invalidate()`（`src/octop_browser/dom/refs.py:23-25`）→ 跑 `pytest tests/unit/test_navigate_actions.py -q`。
- **改 DOM 分级**：`_INTERACTIVE_TAGS` / `_INTERACTIVE_ROLES` / `_SKIP_TAGS`（`src/octop_browser/dom/builder.py:12-61`）与四个 `_build_*` 方法联动；`structured` 的键名是回放匹配契约（`src/octop_browser/record/matcher.py:19-62`），删键会导致 `not-found`，并须同步 `tests/unit/test_dom_builder.py`。
- **改启动旗标**：`_build_flags`（`src/octop_browser/cdp/launcher.py:190-232`）与三个 `_should_*`（`:252-309`）联动，新增旗标必须补 `.env` 三态开关说明，见 [配置手册](../contracts/configuration.md)。
- **改模式决议**：`normalize_mode` / `resolve_headless`（`src/octop_browser/mode.py:26-75`）与 `BrowserSession.create` 优先级（`src/octop_browser/session.py:229-235`）联动，跑 `pytest tests/unit/test_mode.py -q`。
- **必跑回归**：`pytest tests/unit/test_launcher.py tests/unit/test_launch_prep.py tests/unit/test_dom_builder.py tests/unit/test_refs.py tests/unit/test_capture.py -q`，精确映射见 [构建与单测映射](../operations/dev-and-test.md)。

以上锚点均取自当前工作树字面源码；报文与返回解包键的完整清单以 [`chrome-cdp.md`](../integrations/downstream/chrome-cdp.md) 为准，修改前须回读核验。
