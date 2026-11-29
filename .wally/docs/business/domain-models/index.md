---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/record/models.py, src/octop_browser/record/store.py, src/octop_browser/profile.py]
symbols: [ToolResult, ActionMetrics, TabInfo, RecordingManifest, RecordingTarget, RecordingStats, PrivacySettings, StepsDocument, SemanticStep, TargetDescriptor, RecordingStore, Profile, ProfileManager]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/domain-models/tool-result-and-metrics.md, business/domain-models/recording-manifest.md, business/domain-models/semantic-steps.md, architecture/data-and-adapter.md]
---

# 核心领域与数据模型总览

本仓无关系型数据库，领域模型分两类：内存态 Pydantic 返回值（`ToolResult` / `ActionMetrics` / `TabInfo`）与磁盘态录制产物（`RecordingManifest` / `StepsDocument` / replay report）。`RecordingStore` 是后者的唯一持久化入口，`Profile` 是 Chrome 登录态的磁盘锚点。字段 100% 取自源码定义，禁止推测未定义字段。

## 1. 实体与存储关系图

```mermaid
erDiagram
    TOOL_RESULT ||--|| ACTION_METRICS : "metrics"
    BROWSER_SESSION ||--o{ TOOL_RESULT : "每次动作产出"
    BROWSER_SESSION ||--o{ TAB_INFO : "list_tabs 产出"
    RECORDING_MANIFEST ||--|| RECORDING_TARGET : "target"
    RECORDING_MANIFEST ||--|| PRIVACY_SETTINGS : "privacy"
    RECORDING_MANIFEST ||--|| RECORDING_STATS : "stats"
    RECORDING_MANIFEST ||--o{ EVENT_LINE : "events.jsonl"
    RECORDING_MANIFEST ||--|| STEPS_DOCUMENT : "steps.json"
    STEPS_DOCUMENT ||--o{ SEMANTIC_STEP : "steps[]"
    STEPS_DOCUMENT ||--o{ INPUT_DECL : "inputs[]"
    STEPS_DOCUMENT ||--o{ VERIFICATION : "verification[]"
    PROFILE ||--o{ RECORDING_MANIFEST : "按 profile 归属"
```

## 2. 精确字段字典总览（Exact Schema Dictionary）

| 模型（`定义位置`） | 关键字段（类型 / 默认值） | 枚举 / 约束 | 权威锚点 |
|---|---|---|---|
| `ActionMetrics` | `action: str`；`duration_ms: int`；`dom_nodes_scanned: int`；`estimated_tokens: int`；`screenshot_size_kb: int = 0` | 无枚举；所有字段必填（除末项默认 0） | `src/octop_browser/models.py:10-17` |
| `ToolResult` | `success: bool`；`content: Union[str, dict[str, object]]`；`error: str \| None = None`；`metrics: ActionMetrics`；`metadata: dict[str, object] \| None = None` | `content` 可为字符串或字典；`success=False` 时 `error` 必有意义 | `src/octop_browser/models.py:20-33` |
| `TabInfo` | `tab_id: str`；`url: str`；`title: str`；`active: bool` | 四字段全必填 | `src/octop_browser/models.py:36-42` |
| `PrivacySettings` | `input_policy: InputPolicy = "mask-sensitive"`；`url_query_policy: InputPolicy = "mask-sensitive"`；`screenshot_policy: ScreenshotPolicy = "off"` | `InputPolicy = none / mask-sensitive / mask-all`；`ScreenshotPolicy = off / on-error / on-step-or-error / every-event` | `src/octop_browser/record/models.py:9-17` |
| `RecordingTarget` | `target_id: str \| None = None`；`start_url: str = ""`；`end_url: str \| None = None`；`title: str = ""` | 无枚举 | `src/octop_browser/record/models.py:20-24` |
| `RecordingStats` | `events: int = 0`；`steps: int = 0` | 无枚举 | `src/octop_browser/record/models.py:27-29` |
| `RecordingManifest` | `schemaVersion="1.0"`；`recordingId`；`status="recording"`；`createdAt`；`endedAt=None`；`profile="default"`；`target`；`privacy`；`stats` | `RecordingStatus = recording / stopped / failed` | `src/octop_browser/record/models.py:32-43` |
| `TargetDescriptor` | `tag` / `role` / `name` / `accessibleName` / `text` / `label` / `placeholder` / `id` / `nameAttr` / `type` / `testId` / `selectorCandidates` / `xpath` / `bbox` / `visible=True` / `enabled=True` | `model_config = {"populate_by_name": True, "extra": "allow"}` | `src/octop_browser/record/models.py:46-66` |
| `SemanticStep` | `id: str`；`kind: str`；`description=""`；`url=None`；`target=None`；`value=None`；`key=None`；`expect=None` | 无枚举，`kind` 为开放字符串 | `src/octop_browser/record/models.py:69-77` |
| `StepsDocument` | `schemaVersion="1.0"`；`recordingId`；`startUrl=""`；`inputs=[]`；`steps=[]`；`verification=[]` | `populate_by_name=True` | `src/octop_browser/record/models.py:80-87` |
| `Profile` | `name: str`；`data_dir: Path`；`cdp_port: int` | dataclass；端口由 `_assign_port` 分配 | `src/octop_browser/profile.py:33-39` |

> 每个模型的逐字段 Writer / Reader 归属与磁盘路径模板见对应专页：[返回值与计量](tool-result-and-metrics.md)、[录制清单](recording-manifest.md)、[语义步骤](semantic-steps.md)。

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名 / 路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| 内存 Pydantic 实例 | `ToolResult` / `ActionMetrics` / `TabInfo` | 各 `BrowserSession` 动作方法（`src/octop_browser/session.py:262-869`）、`_error_result`（`src/octop_browser/tool_interface.py:46-54`） | `_format_result`（`src/octop_browser/cli.py:502-511`）、MCP `call_tool`（`src/octop_browser/mcp_server.py:476-479`）、`_record`（`src/octop_browser/session.py:895-903`） | 无共享态，每次动作新建 |
| Disk JSON（原子写） | `<base>/recordings/<id>/manifest.json` | `RecordingStore.write_manifest`（`src/octop_browser/record/store.py:64-76`）、`RecordSession._append`（`src/octop_browser/record/recorder.py:240-254`） | `RecordingStore.read_manifest`（`:78-80`）、`list_recordings`（`:121-133`）、`recording_summary`（`:135-162`） | `tmp.write_text` + `tmp.replace(path)`，**全量覆盖写** |
| Disk JSONL（追加） | `<base>/recordings/<id>/events.jsonl` | `RecordingStore.append_event`（`src/octop_browser/record/store.py:82-86`） | `read_events`（`:88-97`）、`SemanticProcessor.__init__`（`src/octop_browser/record/semantic.py:334-336`） | 单行追加 + `flush()`，权限 `0o600` |
| Disk JSON | `<base>/recordings/<id>/steps.json` | `RecordingStore.write_steps`（`src/octop_browser/record/store.py:99-109`） | `read_steps`（`:111-114`）、`ReplayRunner.run`（`src/octop_browser/record/replay.py:31`）、`SkillGenerator`（`src/octop_browser/record/skill_generator.py:20`） | 全量覆盖写 |
| Disk Text | `<base>/recordings/<id>/draft.skill.md` / `final.skill.md` | `RecordingStore.write_skill`（`src/octop_browser/record/store.py:116-119`） | `recording_summary`（`:139-140`） | 全量覆盖写 |
| Disk JSON | `<base>/recordings/<id>/replay-reports/replay_*.json` | `ReplayRunner._write_report`（`src/octop_browser/record/replay.py:647-657`） | `RecordingStore.recording_summary`（`src/octop_browser/record/store.py:141-142`） | 时间戳命名不覆盖 |
| Disk JSON（profile 状态） | `<profiles>/.octop-browser-profiles.json`、`<data_dir>/.octop-browser-target.json` | `ProfileManager._save_ports`（`src/octop_browser/profile.py:143-149`）、`Profile.save_target`（`:69-84`） | `_load_ports`（`:123-141`）、`load_target`（`:49-67`）、`get_page_ws_url`（`src/octop_browser/cdp/launcher.py:653`） | 全量覆盖写；失败静默降级 |
| Chrome 自有存储 | `<profiles>/<name>/`（`--user-data-dir`） | Chrome 进程自身 | Chrome 进程自身 | 由 Chrome 管理，本仓不直接读写 cookie 文件 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增或重命名字段必须同步：`src/octop_browser/models.py` 的模型定义（`src/octop_browser/models.py` / `src/octop_browser/record/models.py`）→ `src/octop_browser/record/store.py` 的 `model_dump(mode="json", by_alias=True)` 序列化（`src/octop_browser/record/store.py:64-76`）→ `recording_summary` 回填键（`:135-162`）→ 对外响应 DTO（`src/octop_browser/cli.py:502-511`）→ 单测夹具（`tests/unit/test_models.py`、`tests/unit/test_record_replay_store_skill.py`）。
- `RecordingManifest` / `StepsDocument` 使用 camelCase 别名（`src/octop_browser/record/models.py:33-41`、`:81-86`）；只改 Python 属性名而不改 `alias` 会静默改变磁盘键，令旧录制无法解析。
- `TargetDescriptor` 设 `extra="allow"`（`src/octop_browser/record/models.py:66`），注入 JS 新增的描述键可透传；但 `SemanticProcessor._compact_target`（`src/octop_browser/record/semantic.py:44-79`）是白名单式拷贝，新增键必须同时加入映射元组才能进入 `steps.json`。

以上字段与归属 100% 取自当前工作树字面源码；详细字典见三篇专页，修改前须按 `路径:行号` 回读核验。
