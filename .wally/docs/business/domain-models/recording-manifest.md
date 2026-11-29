---
kind: domain-model
scope: recording-manifest
status: draft
origin: generated
source_paths: [src/octop_browser/record/models.py, src/octop_browser/record/store.py, src/octop_browser/record/recorder.py]
symbols: [RecordingManifest, RecordingTarget, RecordingStats, PrivacySettings, RecordingStatus, RecordingStore.write_manifest, RecordingStore.recording_summary, RecordSession._append, _recording_id]
upstream: [business/domain-models/index.md, business/wf-03-record-and-semantic.md]
downstream: [integrations/downstream/record-daemon.md, contracts/api/cli.md]
---

# 录制清单模型：`RecordingManifest` 及附属结构

`RecordingManifest` 是单个录制目录的权威元数据，落盘为 `manifest.json`（camelCase 键）。它内嵌 `RecordingTarget`、`PrivacySettings`、`RecordingStats` 三个子模型，由 `RecordController.start_in_process` 创建、`RecordSession._append` 逐事件更新 `stats.events`、`RecordSession.stop` 改写 `status` 与 `stats.steps`。

## 1. 实体与存储关系图

```mermaid
erDiagram
    RECORDING_MANIFEST ||--|| RECORDING_TARGET : "target"
    RECORDING_MANIFEST ||--|| PRIVACY_SETTINGS : "privacy"
    RECORDING_MANIFEST ||--|| RECORDING_STATS : "stats"
    RECORDING_MANIFEST ||--o{ EVENT_LINE : "events.jsonl"
    RECORDING_MANIFEST ||--|| STEPS_DOCUMENT : "steps.json"
    RECORDING_MANIFEST ||--o{ REPLAY_REPORT : "replay-reports/"
    RECORDING_MANIFEST {
        string recordingId PK
        string schemaVersion
        string status
        string createdAt
        string endedAt
        string profile
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义 / 校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `schemaVersion` (`schema_version`) | `str` | `"1.0"` | `Field(default="1.0", alias="schemaVersion")` | `src/octop_browser/record/models.py:33` |
| `recordingId` (`recording_id`) | `str` | 必填 | `"rec_" + YYYYmmdd_HHMMSS + "_" + secrets.token_hex(3)` | `src/octop_browser/record/models.py:34`、`src/octop_browser/record/recorder.py:43-44` |
| `status` | `RecordingStatus` | `"recording"` | `Literal["recording", "stopped", "failed"]` | `src/octop_browser/record/models.py:9`、`:35` |
| `createdAt` (`created_at`) | `str` | 必填 | `datetime.now(timezone.utc).isoformat()` | `src/octop_browser/record/models.py:36`、`src/octop_browser/record/recorder.py:39-40`、`:370` |
| `endedAt` (`ended_at`) | `str \| None` | `None` | `stop()` 时置为当前 UTC ISO 时间 | `src/octop_browser/record/models.py:37`、`src/octop_browser/record/recorder.py:111` |
| `profile` | `str` | `"default"` | 与 `ProfileManager` 的 profile 名一致 | `src/octop_browser/record/models.py:38`、`src/octop_browser/record/recorder.py:372` |
| `target` → `RecordingTarget` | 子模型 | `default_factory=RecordingTarget` | 见下四行 | `src/octop_browser/record/models.py:39` |
| `target.target_id` | `str \| None` | `None` | 页级 CDP target id | `src/octop_browser/record/models.py:21` |
| `target.start_url` / `end_url` / `title` | `str` / `str \| None` / `str` | `""` / `None` / `""` | `start_url` 由 `Runtime.evaluate` 取页面 url/title 填入；`end_url` 由 `_append` 从事件 `page.url` 更新 | `src/octop_browser/record/models.py:22-24`、`src/octop_browser/record/recorder.py:359-377`、`:251-253` |
| `privacy` → `PrivacySettings` | 子模型 | `default_factory=PrivacySettings` | 见 [领域模型总览](index.md) 的 `InputPolicy` / `ScreenshotPolicy` | `src/octop_browser/record/models.py:14-17`、`:40` |
| `stats` → `RecordingStats` | 子模型 | `default_factory=RecordingStats` | 见下两行 | `src/octop_browser/record/models.py:27-29`、`:41` |
| `stats.events` | `int` | `0` | `_append` 每写一条事件 +1 | `src/octop_browser/record/recorder.py:249-250` |
| `stats.steps` | `int` | `0` | `stop()` 与 `generate_steps()` 置为 `len(steps.steps)` | `src/octop_browser/record/recorder.py:120`、`:402` |
| `model_config` | — | `{"populate_by_name": True}` | 允许 Python snake_case 与 camelCase 双名读取 | `src/octop_browser/record/models.py:43` |

`RecordingStore.recording_summary` 额外返回的派生键（不在模型中）：`recordingDir` / `manifestPath` / `eventsPath` / `stepsPath` / `skillDraft` / `skillFinal` / `latestReplayReport` / `hasSteps` / `hasSkillDraft`（`src/octop_browser/record/store.py:143-162`）。

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `manifest.json` | `<base>/recordings/<recordingId>/manifest.json` | `RecordingStore.create`（`src/octop_browser/record/store.py:55`）、`write_manifest`（`:64-76`）、`RecordSession._append`（`src/octop_browser/record/recorder.py:254`）、`stop`（`:112`） | `read_manifest`（`src/octop_browser/record/store.py:78-80`）、`list_recordings`（`:121-133`）、`recording_summary`（`:136`）、`generate_steps`（`src/octop_browser/record/recorder.py:401`） | `tmp.write_text` + `tmp.replace(path)` 原子替换，**全量覆盖写** |
| `events.jsonl` | 同目录 `events.jsonl` | `append_event`（`src/octop_browser/record/store.py:82-86`），由 `_append` 调用（`src/octop_browser/record/recorder.py:249`） | `read_events`（`src/octop_browser/record/store.py:88-97`）、`SemanticProcessor`（`src/octop_browser/record/semantic.py:334-336`） | 单行追加 + `flush()`；文件权限 `0o600`（`src/octop_browser/record/store.py:59`） |
| 子目录 | `screenshots/` / `snapshots/` / `replay-reports/` | `RecordingStore.create`（`src/octop_browser/record/store.py:49-50`） | `recording_summary` 扫 `replay-reports/replay_*.json`（`:141-142`）、`_capture_failure_artifacts` 写取证 | 目录 `chmod 0o700`（`:52-54`） |
| `daemon.sock` / `daemon.pid` | `<base>/daemon.*` | `RecordDaemon.run`（`src/octop_browser/record/daemon.py:108-115`） | `send_request`（`:149-151`）、`is_running`（`:170`） | 启动前 `sock.unlink()`，退出 `finally` 清理（`:121-129`） |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增字段：`RecordingManifest`（`src/octop_browser/record/models.py:32-43`）→ `start_in_process` 构造（`src/octop_browser/record/recorder.py:368-377`）→ `write_manifest` 的 `model_dump(mode="json", by_alias=True)`（`src/octop_browser/record/store.py:68-75`）→ `recording_summary` 派生键（`:143-162`）→ CLI `record show` / `record list` 输出（`src/octop_browser/cli.py:586-594`）→ `tests/unit/test_record_replay_store_skill.py`。
- **别名铁律**：所有字段用 `Field(alias=...)` 输出 camelCase（`src/octop_browser/record/models.py:33-41`）；只改 Python 属性名不改 `alias` 会静默改变磁盘键，旧录制读取时字段丢失。
- **全量覆盖写陷阱**：`write_manifest` 每次写完整字典（`src/octop_browser/record/store.py:64-76`），`_append` 每记录一条事件就回写一次 manifest（高频）；新增字段若漏在构造时赋值，会被后续覆盖写抹成默认值，见 [高危雷区](../../operations/pitfalls-and-adr.md)。
- **状态迁移纪律**：`status` 只允许 `recording → stopped`（`src/octop_browser/record/recorder.py:110`）或异常路径 `failed`（`src/octop_browser/record/models.py:9`）；`write_manifest` 不做状态机校验，违规写入不会被拦截，需调用方自律。

以上字段与读写方 100% 取自当前工作树字面源码；跨进程协议见 [`record-daemon.md`](../../integrations/downstream/record-daemon.md)，修改前须按 `路径:行号` 回读核验。
