---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/settings.py, src/octop_browser/profile.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/client.py]
symbols: [browser_tool, _get_or_create_session, BrowserSession.create, _InternalCDPSession.connect, _apply_viewport, ProfileManager.get_or_create, _assign_port, launch_or_attach, get_page_ws_url, CDPClient.connect, enable_domain]
upstream: [business/index.md, contracts/api/python-api.md]
downstream: [integrations/downstream/chrome-cdp.md, architecture/core-engine.md, business/wf-06-session-teardown.md]
---

# `WF-01` · 会话建立与 CDP 挂载

触发条件：任一 `browser_tool` 动作（非 `close_session`）首次以某 `profile` 调用，或宿主直接 `await BrowserSession.create(...)`。同步执行，最终产物是一个连接到页级 CDP WebSocket、已启用 Page/DOM/Runtime 域并固定视口的 `BrowserSession`；`_registry[profile]` 持有该实例供后续调用复用。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: browser_tool(action, profile, mode, urls, **kwargs) -> src/octop_browser/tool_interface.py:91
  ├─ [Step 1: 白名单] action in _KNOWN_ACTIONS (tool_interface.py:120-123)
  │    └─ 否 -> _error_result("Unknown action '<x>'")，不建会话
  ├─ [Step 2: 惰性会话] profile not in _registry -> _get_or_create_session (tool_interface.py:57-68)
  │    └─ BrowserSession.create(profile, headless, mode, urls) (session.py:198-250)
  ├─ [Step 3: 配置] cfg = settings or _default_settings (session.py:226)
  │    └─ OctopSettings 每字段 default_factory 重读 BROWSER_USE_* (settings.py:128-180)
  ├─ [Step 4: profile] pm.get_or_create(profile) (session.py:227-228)
  │    └─ _assign_port：从 cdp_port_start 起跳过已用端口并写 .octop-browser-profiles.json (profile.py:151-163)
  ├─ [Step 5: 模式决议] headless 显式 > mode 显式 > cfg.browser_mode -> resolve_headless (session.py:229-235)
  ├─ [Step 6: 连接装配] _InternalCDPSession(p, cfg) -> connect(headless=is_headless) (session.py:236-237, :49)
  │    ├─ [if cfg.cdp_ws_url] ws_url = cfg.cdp_ws_url，跳过 launcher (session.py:55-57)
  │    ├─ [else] launch_or_attach(p, headless) (cdp/launcher.py:497)
  │    │    ├─ 端口已占 -> _get_ws_url 重连 (launcher.py:508-514)
  │    │    └─ 否则 find_chrome → _build_flags → prepare_chrome_launch → Popen → _get_ws_url (launcher.py:525-613)
  │    ├─ get_page_ws_url(port, profile=p) -> 选 sticky target / 首个非空白页 / 建空白页 (cdp/launcher.py:618-671)
  │    ├─ CDPClient.connect(ws_url) -> create_task(_recv_loop) (cdp/client.py:56-73)
  │    ├─ enable_domain("Page"/"DOM"/"Runtime") (session.py:64-66, cdp/client.py:124-126)
  │    └─ _apply_viewport -> Emulation.setDeviceMetricsOverride (session.py:74-96)
  ├─ [Step 7: 额外 URL] urls 非空时首个 navigate、其余 new_tab(force_new=True) (session.py:240-248)
  └─ [Step 8: 登记] _registry[profile] = sess (tool_interface.py:63-68)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝 / 降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 动作白名单 | `browser_tool`（`src/octop_browser/tool_interface.py:120-123`） | `if action not in _KNOWN_ACTIONS` | 返回 `_error_result`，不创建会话 | 无写入 |
| 会话复用 | `_get_or_create_session`（`:57-68`） | `if profile not in _registry` | 已存在则直接复用；`headless`/`mode` 参数仅首次调用生效 | 新增 `_registry` 键 |
| 端口分配 | `_assign_port`（`src/octop_browser/profile.py:151-163`） | `while port in used_ports: port += 1`；`used_ports = 磁盘端口表 ∪ 内存 profile 端口` | 已存在直接复用；否则分配并 `_save_ports` 全量覆盖写 | 写 `.octop-browser-profiles.json` |
| 模式优先级 | `BrowserSession.create`（`src/octop_browser/session.py:229-235`） | `headless is not None` > `mode` > `cfg.browser_mode` | 显式 `headless=True/False` 直接胜出；`auto` 由 `has_desktop_environment()` 决定 | 决定是否追加 `--headless=new` |
| 直连分支 | `_InternalCDPSession.connect`（`src/octop_browser/session.py:55-59`） | `if self._cfg.cdp_ws_url:` | 跳过 launcher 全部自愈逻辑；此后禁止 `switch_to_target`（`:107-110`） | 不写 sticky target |
| 远程 host 守卫 | `launch_or_attach`（`src/octop_browser/cdp/launcher.py:517-523`） | `if _settings.cdp_host not in ("localhost","127.0.0.1")` 且端口未占 | 抛 `RuntimeError`，提示手工起 Chrome 或设 `BROWSER_USE_CDP_WS_URL` | 不拉起子进程 |
| Chrome 缺失 | `find_chrome`（`src/octop_browser/cdp/launcher.py:150-187`）→ 守卫（`:525-531`） | `chrome is None` | 抛 `RuntimeError("Chrome/Chromium not found...")` | 无 |
| 启动轮询 | `_get_ws_url`（`src/octop_browser/cdp/launcher.py:350-398`） | `for attempt in range(_retries)`，默认 `launch_retries=20`、`launch_delay=0.25` | 每次 GET `/json/version`；子进程提前退出则立即抛带 stderr tail 的错误 | 返回 `webSocketDebuggerUrl` |
| 页签选择 | `get_page_ws_url`（`src/octop_browser/cdp/launcher.py:651-671`） | sticky `id` 仍存活 > 首个非 `about:blank` > 任意页 > 新建空白页 | 选后 `profile.save_target(target_id)` 写 `.octop-browser-target.json` | 写 sticky target 文件 |
| 视口固定 | `_apply_viewport`（`src/octop_browser/session.py:83-96`） | `width = max(int(cfg.viewport_width), 1)`；异常仅 `logger.debug` | 失败不阻断会话，但截图默认尺寸可能异常 | 发 `Emulation.setDeviceMetricsOverride` |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> unregistered: 首次 profile 调用
    unregistered --> port_assigned: get_or_create + _assign_port
    port_assigned --> chrome_ready: launch_or_attach 成功
    port_assigned --> failed: Chrome 缺失 / 远程 host / 轮询耗尽
    chrome_ready --> cdp_connected: CDPClient.connect
    cdp_connected --> domains_enabled: enable_domain x3
    domains_enabled --> viewport_pinned: _apply_viewport
    viewport_pinned --> [*]: 登记进 _registry
    failed --> [*]: ToolResult(success=False)
```

- **不可违反的业务不变量**：连接成功后才置 `self._connected = True` 并 `idle_controller.start()`（`src/octop_browser/session.py:70-72`）；`_registry` 只在 `BrowserSession.create` 完整返回后写入（`src/octop_browser/tool_interface.py:63-68`），半初始化会话不得对外可见。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 同一 profile 并发两次首调 | `if profile not in _registry`（`src/octop_browser/tool_interface.py:63`） | 无显式锁；两个协程可能各建一个会话，后写者覆盖 `_registry`，先建者成为孤儿连接（已知边界，见 [高危雷区](../operations/pitfalls-and-adr.md)） |
| 创建会话抛异常 | `except Exception`（`src/octop_browser/tool_interface.py:167-168`） | 返回 `_error_result(f"Failed to create session: {exc}")`，不写 `_registry` |
| 已建会话但动作断线 | `_is_disconnected_error`（`src/octop_browser/tool_interface.py:83-88`） | `_drop_session(profile)` 关闭旧会话并重建后重试一次（`:185-210`） |
| Chrome 启动中途退出 | `process.poll() is not None`（`src/octop_browser/cdp/launcher.py:374-380`） | 立即抛错并附 `_tail_stderr()` 末 4096 字节，避免空等 20 次 |
| 单例锁残留导致 returncode 21 | `"returncode=21" in msg` 或 `ProcessSingleton` / `SingletonLock`（`src/octop_browser/cdp/launcher.py:585-590`） | `recover_profile` 重命名旧目录 + `prepare_chrome_launch` 清锁后重试一次（`:591-613`） |
| 额外 URL 打开失败 | `navigation_result.success == False`（`src/octop_browser/session.py:614-630`） | `_close_failed_new_target` 切回原 tab 并 `Target.closeTarget` 回滚（`:658-673`） |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **入向参数与模式入口**：`browser_tool`（`src/octop_browser/tool_interface.py:91-98`）与 `BrowserSession.create`（`src/octop_browser/session.py:198-235`），新增参数须同步 CLI `_add_common_args` / `_add_mode_args`（`src/octop_browser/cli.py:55-93`）与 MCP `inputSchema`。
2. **下游字典拼装**：`_build_flags`（`src/octop_browser/cdp/launcher.py:190-232`）与 `Emulation.setDeviceMetricsOverride` 参数（`src/octop_browser/session.py:86-94`），契约见 [`chrome-cdp.md`](../integrations/downstream/chrome-cdp.md)。
3. **状态文件与粘连**：`Profile.save_target`（`src/octop_browser/profile.py:69-84`）与 `get_page_ws_url`（`src/octop_browser/cdp/launcher.py:651-669`）必须成对修改。
4. **必跑闭环回归**：`pytest tests/unit/test_tool_interface.py tests/unit/test_settings.py tests/unit/test_profile.py tests/unit/test_launcher.py tests/unit/test_launch_prep.py -q`；命令行精确用法见 [构建与单测映射](../operations/dev-and-test.md)。

以上规则与阈值均取自当前工作树字面源码，修改前须按 `路径:行号` 回读核验。
