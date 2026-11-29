---
kind: component
scope: data-and-adapter
status: draft
origin: generated
source_paths: [src/octop_browser/settings.py, src/octop_browser/profile.py, src/octop_browser/record/models.py, src/octop_browser/record/settings.py, src/octop_browser/record/store.py]
symbols: [OctopSettings, state_dir, settings, Profile, ProfileManager, RecordingStore, RecordingManifest, StepsDocument, RecordReplaySettings]
upstream: [architecture/api-service.md, architecture/record-replay-engine.md]
downstream: [integrations/index.md, business/domain-models/recording-manifest.md]
---

# 配置、Profile 与录制持久化组件（Data & Adapter）

本页聚焦本地磁盘状态、配置单例与跨进程粘连机制。本仓 **无 SQL 数据库、无远端 KV**：持久化全部是 `$HOME` 下的 JSON/JSONL 文件与 Chrome `--user-data-dir`。通用传输底座（`CDPClient`）只负责帧收发，各具体下游系统的业务字典一律在 [`integrations/downstream/`](../integrations/index.md) 独立展开，本页不省略带过。

## 1. 本地持久化契约（文件存储）

| 磁盘文件路径模式 | 主键 / 唯一约束 | 权威读写函数（`路径:行号`） | 事务、锁与安全约束 |
|---|---|---|---|
| `~/.octop-browser/profiles/<name>/`（`--user-data-dir`） | profile 名唯一 | `ProfileManager.get_or_create`（`src/octop_browser/profile.py:165-174`） | 目录 `mkdir(parents=True, exist_ok=True)`；登录态（cookies / storage）由 Chrome 自己维护，禁止另建 cookie 文件 |
| `~/.octop-browser/profiles/.octop-browser-profiles.json` | profile 名 → 端口 | `_load_ports` / `_save_ports` / `_assign_port`（`src/octop_browser/profile.py:123-163`） | 全量覆盖写 `json.dumps(ports, sort_keys=True)`；端口分配 `cdp_port_start` 起跳过已用值 |
| `<data_dir>/.octop-browser-target.json` | 单文件单键 `target_id` | `Profile.load_target` / `save_target` / `clear_target`（`src/octop_browser/profile.py:45-92`） | 读失败静默降级 `None`；写失败仅 `logger.debug`，保证下一次 attach 走启发式 |
| `<base_dir>/recordings/<id>/manifest.json` | `recordingId` | `RecordingStore.write_manifest` / `read_manifest`（`src/octop_browser/record/store.py:64-80`） | **临时文件 + `tmp.replace(path)` 原子写**（`:67-76`）；`model_dump(mode="json", by_alias=True)` 输出 camelCase |
| `<base_dir>/recordings/<id>/events.jsonl` | 追加行 | `RecordingStore.append_event`（`src/octop_browser/record/store.py:82-86`） | 单行 JSON + `flush()`；权限 `0o600`（`:59`）；无行级锁，单进程录制 |
| `<base_dir>/recordings/<id>/steps.json` / `draft.skill.md` / `final.skill.md` | 单录制一份 | `write_steps` / `read_steps` / `write_skill` / `skill_path`（`src/octop_browser/record/store.py:99-119`） | 全量覆盖写；`recording_summary` 以路径存在性判定 `hasSteps` / `hasSkillDraft`（`:135-162`） |
| `<base_dir>/recordings/<id>/replay-reports/replay_*.json` | 时间戳命名 | `ReplayRunner._write_report`（`src/octop_browser/record/replay.py:647-657`）、`recording_summary`（`src/octop_browser/record/store.py:141-142`） | 排序取最新一份作为 `latestReplayReport` |
| `<base_dir>/daemon.sock` / `daemon.pid` | 单实例 | `socket_path` / `pid_path`（`src/octop_browser/record/daemon.py:132-137`） | 启动前 `sock.unlink()`；退出时 `finally` 清理（`:121-129`） |

- **状态目录解析**：`state_dir()`（`src/octop_browser/settings.py:78-92`）优先 `~/.octop-browser`；若不存在但旧目录 `~/.harness-browser`（`_LEGACY_STATE_DIR`，`:75`）存在则复用，避免旧 profile 与录制孤立。
- **录制根目录**：`RecordReplaySettings.base_dir`（`src/octop_browser/record/settings.py:22-29`）默认 `state_dir()/record-replay`，可由 `BROWSER_RECORD_REPLAY_DIR` 覆盖；`RecordingStore.ensure_base` 对目录 `chmod(0o700)`（`src/octop_browser/record/store.py:20-26`）。

## 2. 配置单例与粘连失效机制

| 缓存 / 粘连维度 | 实现细节与常量 | 源码锚点（`路径:行号`） |
|---|---|---|
| 配置读取时机 | `OctopSettings` 每个字段用 `field(default_factory=lambda: _env_*(...))`，**每次实例化重读环境变量**；模块级 `settings` 只在导入时求值 | `src/octop_browser/settings.py:109-180`、`:183-185` |
| 配置覆盖优先级 | 显式 `OctopSettings(...)` 传入 `BrowserSession.create(settings=...)` > 模块级单例 > 代码默认值 | `src/octop_browser/settings.py:3-7`、`src/octop_browser/session.py:226` |
| 跨进程 tab 粘连 | `get_page_ws_url` 优先取 `profile.load_target()` 缓存的 `id`，缓存失效即 `clear_target()` 并按「非 about:blank 优先」回退 | `src/octop_browser/cdp/launcher.py:651-669`、`src/octop_browser/profile.py:49-67` |
| ref 缓存失效 | `RefCache._refs` 由导航与切页 `invalidate()` 全清；无 TTL、无部分淘汰 | `src/octop_browser/dom/refs.py:12-29`、`src/octop_browser/session.py:141` |
| 单测隔离 | `tests/unit/conftest.py` 清空所有 `BROWSER_USE_*` 并逐字段重置模块级单例 | `src/octop_browser/settings.py:183-185` 的注释约束 |

## 3. 通用外部传输底座（Transport Base）

| 底座类 / 函数 | 统一鉴权头 / 签名注入 | 默认超时与重试策略 | 无外部环境时的 Fixture 替身行为 | 源码锚点 |
|---|---|---|---|---|
| `CDPClient.send` | 无鉴权头；仅 CDP 帧 `{"id","method","params"}` | `cfg.cdp_timeout` 默认 30.0s（`asyncio.wait_for`）；不自动重试 | 无 Chrome 时 `browser_tool` 捕获异常并返回 `ToolResult(success=False)`，单测用 mock client | `src/octop_browser/cdp/client.py:75-116`、`src/octop_browser/settings.py:150-152` |
| `aiohttp` HTTP 探测 | 无鉴权；`cfg.cdp_host` 拼 URL | `/json/version` 探测 2s（launcher）、`/json` 5s、`ClientTimeout(total=1)` 端口判活 | 探测异常一律返回 `False` / 抛 `RuntimeError`，不伪装可用 | `src/octop_browser/cdp/launcher.py:350-398`、`:420-430`、`:674-682` |
| `RecordingStore` | 无网络；文件权限 `0o700` / `0o600` | 无重试，原子 replace 仅用于 manifest | 目录不存在时 `ensure_base()` 创建，测试可注入 `RecordReplaySettings(base_dir=tmp_path)` | `src/octop_browser/record/store.py:20-26`、`:45-62` |

- **继承/调用本底座的业务封装清单**：`src/octop_browser/session.py`、`actions/*`、`src/octop_browser/record/recorder.py` 均通过 `CDPClient.send` 组装业务字典，逐方法键值见 [`chrome-cdp.md`](../integrations/downstream/chrome-cdp.md)；`src/octop_browser/record/daemon.py` 的 Unix socket 协议见 [`record-daemon.md`](../integrations/downstream/record-daemon.md)。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增状态文件**：若该文件影响 `recording_summary`（`src/octop_browser/record/store.py:135-162`）或 profile 粘连判定，必须同步加入摘要键与 `get_page_ws_url` 回退逻辑，否则读取端长期返回空字符串。
- **改 manifest 字段**：`RecordingManifest`（`src/octop_browser/record/models.py:32-43`）→ `write_manifest` 的 `model_dump(by_alias=True)`（`src/octop_browser/record/store.py:64-76`）→ `recording_summary` 回填键（`:143-162`）→ [领域模型字段字典](../business/domain-models/recording-manifest.md) → `tests/unit/test_record_replay_store_skill.py` 的夹具。
- **改配置字段**：`OctopSettings`（`src/octop_browser/settings.py:128-180`）→ `tests/unit/conftest.py` 的隔离循环 → [配置手册](../contracts/configuration.md) 全量表 → `skills/octop-browser/SKILL.md` 与 `skills/octop-browser-zh/SKILL.md` 的环境变量说明。
- **改端口分配**：`_assign_port`（`src/octop_browser/profile.py:151-163`）与 `cdp_port_start`（`src/octop_browser/settings.py:144-146`）联动，跑 `pytest tests/unit/test_profile.py -q`；端口漂移会令 CLI 跨进程粘连失效。

以上锚点均取自当前工作树字面源码；字段精确类型与默认值以 [核心数据模型](../business/domain-models/index.md) 为准，修改前须回读核验。
