---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/settings.py, src/octop_browser/mode.py, src/octop_browser/dom/refs.py, src/octop_browser/record/models.py, src/octop_browser/tool_interface.py]
symbols: [ToolResult, ActionMetrics, TabInfo, OctopSettings, BrowserMode, RefCache, RecordingManifest, SemanticStep, browser_tool]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 领域术语与代码符号精确映射表

本页消除「浏览器操作需求话术」「CLI 帮助文案」与底层 Python 类、字段、枚举之间的命名鸿沟；Agent 据此把自然语言意图翻译为可直接 `Read` 的符号，禁止凭语义近邻词猜测字段名。字段与枚举的权威来源是 `src/octop_browser/models.py:10-42`、`src/octop_browser/settings.py:109-180`。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求常见叫法（含别名） | 精确技术与业务定义 | 源码对应类 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 「一次操作结果」「工具返回」 | 每个 `BrowserSession` 方法与 `browser_tool()` 的统一返回包络，含成功标志、正文、错误、指标与旁路元数据 | `ToolResult`（`success` / `content` / `error` / `metrics` / `metadata`） | `src/octop_browser/models.py:20-33` |
| 「耗时」「token 估算」「扫描节点数」 | 单次动作的计量载体，逐动作累积进会话汇总 | `ActionMetrics`（`action` / `duration_ms` / `dom_nodes_scanned` / `estimated_tokens` / `screenshot_size_kb`） | `src/octop_browser/models.py:10-17` |
| 「标签页信息」 | `list_tabs` 产出的单个页签描述 | `TabInfo`（`tab_id` / `url` / `title` / `active`） | `src/octop_browser/models.py:36-42` |
| 「配置」「环境变量设置」 | 每次实例化都重读 `BROWSER_USE_*` 环境变量的 dataclass；模块级单例在导入时求值 | `OctopSettings`、`settings` | `src/octop_browser/settings.py:109-185` |
| 「无头 / 有头模式」 | 三态启动模式字面量集合 | `BrowserMode = Literal["auto", "headed", "headless"]` | `src/octop_browser/mode.py:21-23` |
| 「元素引用」「ref」「btn_1」 | 稳定短引用，映射到 CDP `nodeId`；跨文档导航后必须失效 | `RefCache`（`store` / `lookup` / `invalidate`） | `src/octop_browser/dom/refs.py:6-29` |
| 「录制」「一次录制」 | 磁盘上一个录制目录的元数据清单 | `RecordingManifest`（`recordingId` / `status` / `createdAt` / `stats`） | `src/octop_browser/record/models.py:32-43` |
| 「语义步骤」「回放步骤」 | 由原始事件折叠出的单条可回放意图 | `SemanticStep`（`id` / `kind` / `target` / `value` / `expect`） | `src/octop_browser/record/models.py:69-77` |
| 「无状态工具」「一次性调用」 | 按 `profile` 复用 `BrowserSession` 的入口，首次调用惰性建会话 | `browser_tool`、`_registry` | `src/octop_browser/tool_interface.py:17-43`、`:91-98` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `BrowserSession`（`src/octop_browser/session.py:174`） | `_InternalCDPSession`（`src/octop_browser/session.py:33`） | 前者是对外 async API 并混入 `HooksMixin`，后者只持有单个 `CDPClient` 加 `RefCache`；改连接逻辑应落在后者，误改前者会污染公共签名 | `src/octop_browser/session.py:174-197` 对 `:33-47` |
| `OctopSettings()` 实例（`src/octop_browser/settings.py:109`） | 模块级 `settings` 单例（`src/octop_browser/settings.py:185`） | 每次实例化重读环境变量；单例在导入时固化。单测必须新建实例而非修改单例，否则 `monkeypatch.setenv` 不生效 | `src/octop_browser/settings.py:109-126` 对 `:183-185` |
| `browser_mode`（配置态，`src/octop_browser/settings.py:178`） | `resolve_headless()`（运行态布尔，`src/octop_browser/mode.py:55`） | 前者是三态字符串，后者是决定是否追加 `--headless=new` 的布尔；`headed` 不会静默降级为无头 | `src/octop_browser/settings.py:178-180` 对 `src/octop_browser/mode.py:55-75` |
| `ToolResult.content`（`src/octop_browser/models.py:30`） | `ToolResult.metadata`（`src/octop_browser/models.py:33`） | 截图把 PNG 路径放在 `content`，把 url、title、尺寸放在 `metadata`；只解析 `content` 会丢失页面上下文 | `src/octop_browser/models.py:29-33` 对 `src/octop_browser/actions/capture.py:206-215` |
| `events.jsonl` 原始事件（`src/octop_browser/record/models.py:69`） | `steps.json` 语义步骤（`src/octop_browser/record/models.py:80`） | 前者是注入 JS 上报的高频交互流水，后者经折叠去重并抽取变量；`ReplayRunner` 只消费后者 | `src/octop_browser/record/models.py:69-87` 对 `src/octop_browser/record/semantic.py:333-351` |

## 3. 代码命名与枚举惯例

- **包与分层前缀**：唯一包根为 `src/octop_browser/`（`src/octop_browser/__init__.py:15-28` 列出全部导出），扁平子层为 `actions/`（CDP 动作）、`cdp/`（传输与进程）、`dom/`（DOM 构建与 ref）、`record/`（录制回放）；`_` 前缀表示内部实现，如 `_InternalCDPSession`（`src/octop_browser/session.py:33`）、`_registry`（`src/octop_browser/tool_interface.py:17`）。
- **状态字面量集合**：录制状态 `RecordingStatus = Literal["recording", "stopped", "failed"]`（`src/octop_browser/record/models.py:9`）；隐私策略 `InputPolicy = Literal["none", "mask-sensitive", "mask-all"]`（`:10`）；截图策略 `ScreenshotPolicy = Literal["off", "on-error", "on-step-or-error", "every-event"]`（`:11`）；DOM 输出级别 `DOMLevel = Literal["minimal", "interactive", "full", "structured"]`（`src/octop_browser/dom/builder.py:10`）。
- **磁盘键别名约定**：`Field(alias=...)` 令 JSON 输出 camelCase 键，如 `recordingId`、`startUrl`、`schemaVersion`（`src/octop_browser/record/models.py:33-41`、`:81-86`），Python 侧属性仍为 snake_case；序列化必须 `model_dump(mode="json", by_alias=True)`（`src/octop_browser/record/store.py:64-76`）。
- **引用命名规则**：`_make_ref` 按标签生成 `inp_` / `btn_` / `lnk_` / `sel_` / `txt_` 前缀加序号（`src/octop_browser/dom/builder.py:124-134`），任何新增导航类动作都必须清空 `RefCache`，否则 Agent 会拿到过期的 `nodeId`。

术语落地后沿 [核心数据模型](../business/domain-models/index.md) 查精确字段字典，沿 [入向接口参考](../contracts/api-reference.md) 查动作参数；回读源码时以本页 `路径:行号` 锚点为准，不以近邻词推断。

## 4. 术语表维护约定

新增需求话术或枚举字面量必须补第 1 节映射与第 3 节惯例；字段定义以 [核心数据模型](../business/domain-models/index.md) 为准，业务域划分见 [业务架构全景](business-architecture.md)。
