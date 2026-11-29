---
kind: domain-model
scope: semantic-steps
status: draft
origin: generated
source_paths: [src/octop_browser/record/models.py, src/octop_browser/record/semantic.py, src/octop_browser/record/replay.py, src/octop_browser/record/skill_generator.py, src/octop_browser/record/store.py]
symbols: [StepsDocument, SemanticStep, TargetDescriptor, SemanticProcessor.process, _compact_target, _var_for, _attach_navigation_expectations, ReplayRunner.run, SkillGenerator.generate, RecordingStore.write_steps]
upstream: [business/domain-models/index.md, business/wf-03-record-and-semantic.md, business/wf-04-replay-and-verification.md]
downstream: [architecture/record-replay-engine.md, contracts/configuration.md]
---

# 语义步骤模型：`StepsDocument` / `SemanticStep` / `TargetDescriptor`

`StepsDocument` 是 `events.jsonl` 折叠后的意图级产物，落盘为 `steps.json`（camelCase 键），由 `ReplayRunner` 与 `SkillGenerator` 共同消费。`SemanticStep.kind` 是开放字符串而非枚举，实际取值集合由 `SemanticProcessor._build_steps` 与 `ReplayRunner.run` 的分支共同约定。

## 1. 实体与存储关系图

```mermaid
erDiagram
    STEPS_DOCUMENT ||--o{ SEMANTIC_STEP : "steps[]"
    STEPS_DOCUMENT ||--o{ INPUT_DECL : "inputs[]"
    STEPS_DOCUMENT ||--o{ VERIFICATION : "verification[]"
    SEMANTIC_STEP ||--o| TARGET_DESCRIPTOR : "target (dict)"
    STEPS_DOCUMENT {
        string schemaVersion
        string recordingId
        string startUrl
    }
    SEMANTIC_STEP {
        string id
        string kind
        string description
        string url
        dict target
        string value
        string key
        dict expect
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义 / 校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `schemaVersion` | `str` | `"1.0"` | `Field(default="1.0", alias="schemaVersion")` | `src/octop_browser/record/models.py:81` |
| `recordingId` | `str` | 必填 | 与 `RecordingManifest.recordingId` 一致 | `src/octop_browser/record/models.py:82`、`src/octop_browser/record/semantic.py:346` |
| `startUrl` | `str` | `""` | `_start_url` 从 `seq<=1` 的 `recorder_installed` 事件取 | `src/octop_browser/record/models.py:83`、`src/octop_browser/record/semantic.py:372-394` |
| `inputs[]` | `list[dict]` | `[]` | 每项含 `name` / `kind` / `required=True` / 可选 `example`；`kind` 取 `secret` / `email` / `date` / `string` | `src/octop_browser/record/models.py:84`、`src/octop_browser/record/semantic.py:122-170`、`:614-624` |
| `steps[]` | `list[SemanticStep]` | `[]` | 由 `_step_id(n)` 生成 `step_001` 形式 id | `src/octop_browser/record/models.py:85`、`src/octop_browser/record/semantic.py:104-105`、`:646-648` |
| `verification[]` | `list[dict]` | `[]` | 当前只产出 `{"type":"url_contains","value":...}` | `src/octop_browser/record/models.py:86`、`src/octop_browser/record/semantic.py:665-669` |
| `SemanticStep.id` | `str` | 必填 | `step_001` 递增编号，折叠后重排 | `src/octop_browser/record/models.py:70` |
| `SemanticStep.kind` | `str` | 必填 | 实际集合：`open` / `navigate` / `new_tab` / `click` / `fill` / `select` / `set_checked` / `press` / `scroll_to` / `submit` | `src/octop_browser/record/models.py:71`、`src/octop_browser/record/semantic.py:396-593`、`src/octop_browser/record/replay.py:53-268` |
| `SemanticStep.description` | `str` | `""` | 供 Skill 文案展示 | `src/octop_browser/record/models.py:72` |
| `SemanticStep.url` | `str \| None` | `None` | `open` / `navigate` / `new_tab` 使用，可能含 `{{key}}` 占位符 | `src/octop_browser/record/models.py:73`、`src/octop_browser/record/replay.py:606-617` |
| `SemanticStep.target` | `dict \| None` | `None` | `_compact_target` 白名单拷贝；键含 `targetId` / `tag` / `role` / `name` / `label` / `placeholder` / `id` / `nameAttr` / `text` / `testId` / `selectorCandidates`（≤5）/ `xpath` / `bbox` / `framePath` / `shadowPath` | `src/octop_browser/record/models.py:74`、`src/octop_browser/record/semantic.py:44-79` |
| `SemanticStep.value` | `str \| None` | `None` | `fill` / `select` / `set_checked` / `scroll_to` 使用；变量步骤为 `{{name}}` | `src/octop_browser/record/models.py:75`、`src/octop_browser/record/semantic.py:614-624` |
| `SemanticStep.key` | `str \| None` | `None` | `press` 步骤的按键名 | `src/octop_browser/record/models.py:76`、`src/octop_browser/record/semantic.py:492-501` |
| `SemanticStep.expect` | `dict \| None` | `None` | 键 `urlAfter` / `urlContains`，由 `_attach_navigation_expectations` 挂到前一 `click`/`press`/`submit` | `src/octop_browser/record/models.py:77`、`src/octop_browser/record/semantic.py:626-648` |
| `TargetDescriptor` 字段 | 15 个默认字段 | 见 [领域模型总览](index.md) | `extra="allow"`，注入 JS 可透传额外描述键 | `src/octop_browser/record/models.py:46-66` |
| `model_config` | — | `{"populate_by_name": True}` | 允许双名读取 | `src/octop_browser/record/models.py:88` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `steps.json` | `<base>/recordings/<id>/steps.json` | `RecordingStore.write_steps`（`src/octop_browser/record/store.py:99-109`），由 `RecordSession.stop`（`src/octop_browser/record/recorder.py:122`）与 `RecordController.generate_steps`（`:400`）调用 | `read_steps`（`src/octop_browser/record/store.py:111-114`）、`ReplayRunner.run`（`src/octop_browser/record/replay.py:31`）、`SkillGenerator`（`src/octop_browser/record/skill_generator.py:20`） | `model_dump(mode="json", by_alias=True)` 全量覆盖写 |
| `draft.skill.md` | 同目录 `draft.skill.md` | `write_skill`（`src/octop_browser/record/store.py:116-119`）← `SkillGenerator.generate`（`src/octop_browser/record/skill_generator.py:32-99`） | `recording_summary.skillDraft`（`src/octop_browser/record/store.py:139`、`record/show` 命令） | 全量覆盖写 |
| `inputs` / `verification` 内存列表 | `StepsDocument` 字段 | `SemanticProcessor._infer_variables` / `_verification`（`src/octop_browser/record/semantic.py:614-624`、`:665-669`） | `SkillGenerator._inputs_md` / `_verification_md`（`src/octop_browser/record/skill_generator.py:101-111`、`:176-187`）、`ReplayRunner._run_verification`（`src/octop_browser/record/replay.py:329-423`） | 纯内存，随 `steps.json` 整体序列化 |
| `replay_*.json` | `<base>/recordings/<id>/replay-reports/replay_<ts>.json` | `ReplayRunner._write_report`（`src/octop_browser/record/replay.py:647-657`） | `RecordingStore.recording_summary`（`src/octop_browser/record/store.py:141-142`） | 时间戳命名，不覆盖 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- **新增 `step.kind`**：`SemanticProcessor._build_steps`（`src/octop_browser/record/semantic.py:396-593`）→ `_infer_variables` / `_attach_navigation_expectations`（`:614-648`）→ `ReplayRunner.run` 分支（`src/octop_browser/record/replay.py:47-270`）→ `SkillGenerator._workflow_md`（`src/octop_browser/record/skill_generator.py:113-174`）→ `tests/unit/test_record_replay_semantic.py` 与 `tests/unit/test_record_replay_replay_runner.py`。
- **改 `target` 键**：`_compact_target` 的 `(src, dst)` 白名单（`src/octop_browser/record/semantic.py:52-64`）与 `match_target` 打分词（`src/octop_browser/record/matcher.py:21-57`）、`_fallback_dom_action`（`src/octop_browser/record/replay.py:475-497`）、注入 JS 的 `describeElement`（`src/octop_browser/record/injected/recorder.js:201-232`）必须同步；漏改一处会出现「录制写进去了但回放 `not-found`」。
- **改占位符**：`_var_for` 的 `{{name}}` 格式（`src/octop_browser/record/semantic.py:122-170`）与 `_resolve_value` / `_resolve_url`（`src/octop_browser/record/replay.py:566-570`、`:606-617`）、CLI `--input key=value`（`src/octop_browser/cli.py:611-615`）是同一契约；改分隔符会令所有历史录制失效。
- **别名铁律**：`schemaVersion` / `recordingId` / `startUrl` 用 `Field(alias=...)`（`src/octop_browser/record/models.py:81-86`），序列化必须 `by_alias=True`（`src/octop_browser/record/store.py:101-108`）。
- **验证类型扩展**：`_verification` 目前只产出 `url_contains`（`src/octop_browser/record/semantic.py:665-669`），而 `_run_verification` 支持 6 种（`src/octop_browser/record/replay.py:341-411`）；新增产出类型须同步 Skill 的 `_verification_md`（`src/octop_browser/record/skill_generator.py:176-187`）。

以上字段与读写方 100% 取自当前工作树字面源码；折叠与匹配阈值见 [回放引擎](../../architecture/record-replay-engine.md)，修改前须按 `路径:行号` 回读核验。
