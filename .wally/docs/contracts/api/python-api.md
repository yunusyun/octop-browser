---
kind: api-contract
scope: python-api
status: draft
origin: generated
source_paths: [src/octop_browser/__init__.py, src/octop_browser/session.py, src/octop_browser/models.py, src/octop_browser/hooks.py, src/octop_browser/settings.py, src/octop_browser/mode.py, src/octop_browser/tool_interface.py]
symbols: [__all__, BrowserSession, BrowserSession.create, browser_tool, OctopSettings, settings, BrowserMode, ToolResult, ActionMetrics, TabInfo, InstallEvent, HooksMixin, metrics_summary, normalize_mode]
upstream: [contracts/api-reference.md, overview/glossary.md]
downstream: [business/domain-models/tool-result-and-metrics.md, contracts/configuration.md]
---

# Public SDK 契约（`from octop_browser import ...`）

包根 `src/octop_browser/__init__.py:15-28` 的 `__all__` 导出 12 个符号，全部可从 `octop_browser` 直接导入。本页给出每个导出的类型、关键签名与 `BrowserSession.create` 的参数优先级；字段字典见 [返回值与计量模型](../../business/domain-models/tool-result-and-metrics.md)。

## 1. 全量导出清单（12 个）

| 符号 | 类型 | 用途 | 定义锚点（`路径:行号`） |
|---|---|---|---|
| `BrowserSession` | `class` | 持久 CDP 会话主 API，混入 `HooksMixin` | `src/octop_browser/session.py:174` |
| `browser_tool` | `async fn` | 无状态一次性动作入口 | `src/octop_browser/tool_interface.py:91` |
| `BrowserMode` | `Literal` 类型别名 | `"auto" \| "headed" \| "headless"` | `src/octop_browser/mode.py:21` |
| `OctopSettings` | `dataclass` | 全量运行时配置 | `src/octop_browser/settings.py:109` |
| `settings` | `OctopSettings` 实例 | 进程级默认单例，导入时求值 | `src/octop_browser/settings.py:185` |
| `ToolResult` | `BaseModel` | 每次动作的统一返回包络 | `src/octop_browser/models.py:20` |
| `ActionMetrics` | `BaseModel` | 单次动作计量 | `src/octop_browser/models.py:10` |
| `TabInfo` | `BaseModel` | 单个页签描述 | `src/octop_browser/models.py:36` |
| `InstallEvent` | `TypedDict(total=False)` | 安装流事件：`log` / `done` / `success` / `error` | `src/octop_browser/install.py:81-92`（经 `src/octop_browser/__init__.py:3-8` 再导出） |
| `chromium_executable` | `fn -> str \| None` | 定位已装 Playwright Chromium | `src/octop_browser/install.py:94` |
| `ensure_chromium` | `fn(quiet=True) -> bool` | 同步安装 | `src/octop_browser/install.py:280` |
| `install_chromium_stream` | `async gen -> InstallEvent` | 流式安装事件 | `src/octop_browser/install.py:486` |

## 2. `BrowserSession.create` 签名与参数优先级

| 参数 | 类型 | 默认值 | 约束 / 生效时机 | 锚点 |
|---|---|---|---|---|
| `profile` | `str` | `"default"` | 映射到 Chrome `--user-data-dir` | `src/octop_browser/session.py:201` |
| `headless` | `bool \| None` | `None` | **优先级 1**：非 `None` 时直接决定 `--headless=new`，胜过 `mode` 与配置（`:231-232`） | `src/octop_browser/session.py:213-214`、`:231-232` |
| `mode` | `BrowserMode \| None` | `None` | **优先级 2**：经 `normalize_mode` 校验，非法值抛 `ValueError`（`src/octop_browser/mode.py:26-40`） | `src/octop_browser/session.py:215-216`、`:234` |
| `urls` | `list[str] \| None` | `None` | 首个 URL `navigate`，其余 `new_tab(force_new=True)`（`:240-248`） | `src/octop_browser/session.py:204` |
| `profile_manager` | `ProfileManager \| None` | `None` | 自定义目录 / 测试注入，缺省用模块级 `_default_profile_manager`（`:29`） | `src/octop_browser/session.py:205`、`:227` |
| `settings` | `OctopSettings \| None` | `None` | **优先级 3 之上**：显式对象直接取代模块级单例（`:226`） | `src/octop_browser/session.py:206`、`:226` |

- **异步上下文管理器**：`__aenter__` 返回自身、`__aexit__` 调 `close()`（`src/octop_browser/session.py:252-256`）；推荐 `async with await BrowserSession.create(profile="work") as sess:`。
- **配置优先级链**：`settings` 显式参数 > `OctopSettings()` 每次实例化重读的 `BROWSER_USE_*` 环境变量 > 代码默认值（`src/octop_browser/settings.py:3-7`）；模块级 `settings` 只在导入时求值（`:183-185`），单测应新建实例而非改单例。

## 3. 钩子事件与计量 API

| API | 签名 / 字段 | 契约 | 锚点 |
|---|---|---|---|
| `session.on(event)` | `event: str`；合法值 `before_action` / `after_action` / `action_error` / `page_navigated` | 非法值抛 `ValueError(f"Unknown event ...")`；`page_navigated` 为**预留事件，当前无代码触发** | `src/octop_browser/hooks.py:14-16`、`:27-43` |
| `@session.on("before_action")` | payload `{"action": str, "params": dict}` | 每个动作执行前 `_fire`；回调可同步或 async，异常仅 `logger.exception`，不阻断动作 | `src/octop_browser/hooks.py:45-53`、`src/octop_browser/session.py:263-265` |
| `@session.on("after_action")` | payload `ActionMetrics` | `ToolResult.success=True` 时触发 | `src/octop_browser/session.py:901-903` |
| `@session.on("action_error")` | payload `ToolResult` | `success=False` 时触发 | `src/octop_browser/session.py:899-901` |
| `session.metrics_summary()` | 返回 `total_actions` / `total_duration_ms` / `total_estimated_tokens` / `errors` | 由 `_record` 累加四个私有字段，进程内聚合 | `src/octop_browser/session.py:875-881`、`:895-901` |
| `session.close(kill=False)` | `kill: bool = False` | 默认仅断 CDP，`kill=True` 才终止本地 Chrome | `src/octop_browser/session.py:887-889` |

## 4. 出参与安装事件子契约

| 出参 | 结构 | 锚点 |
|---|---|---|
| `ToolResult` | `success` / `content` / `error` / `metrics` / `metadata` | `src/octop_browser/models.py:20-33` |
| `ActionMetrics` | `action` / `duration_ms` / `dom_nodes_scanned` / `estimated_tokens` / `screenshot_size_kb=0` | `src/octop_browser/models.py:10-17` |
| `TabInfo` | `tab_id` / `url` / `title` / `active` | `src/octop_browser/models.py:36-42` |
| `InstallEvent` | 要么含 `log`，要么含终态 `done`/`success`；`error` 可选 | `src/octop_browser/install.py:81-92` |
| `browser_tool` 返回 | `ToolResult`；未知动作返回 `success=False` 且不抛异常 | `src/octop_browser/tool_interface.py:120-123`、`:46-54` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改 `__all__`**：`src/octop_browser/__init__.py:15-28` 是唯一导出白名单；新增公共符号必须同时更新 `README.md` / `README_CN.md` 的 Exports 表与 `skills/octop-browser*/SKILL.md`，并跑 `pytest tests/unit/test_models.py -q`。
- **改 `create` 签名**：`src/octop_browser/session.py:198-250` 与 `tool_interface._get_or_create_session`（`src/octop_browser/tool_interface.py:57-68`）、CLI `_add_mode_args`（`src/octop_browser/cli.py:70-93`）联动；`headless` 优先级（`:229-235`）是显式契约，不得静默调整。
- **改钩子集合**：`_VALID_EVENTS`（`src/octop_browser/hooks.py:14-16`）与 `_record`（`src/octop_browser/session.py:895-903`）必须同步；`page_navigated` 仍未挂载，见 [高危雷区](../../operations/pitfalls-and-adr.md)。
- **改配置单例**：`OctopSettings`（`src/octop_browser/settings.py:109-180`）与 `tests/unit/conftest.py` 的隔离逻辑联动，详见 [配置手册](../configuration.md)。

以上签名与字段 100% 取自当前工作树字面源码；动作参数字典见 [浏览器动作契约](browser-actions.md)，修改前须按 `路径:行号` 回读核验。
