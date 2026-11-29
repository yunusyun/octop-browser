---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/record/daemon.py, src/octop_browser/record/recorder.py, src/octop_browser/record/semantic.py, src/octop_browser/record/store.py, src/octop_browser/record/privacy.py, src/octop_browser/record/skill_generator.py, src/octop_browser/record/injected/recorder.js]
symbols: [_run_record, ensure_daemon, send_request, RecordDaemon.dispatch, RecordController.start_in_process, RecordSession.start, _on_binding_called, _append, RecordSession.stop, SemanticProcessor.process, SkillGenerator.generate, RecordingStore.write_steps]
upstream: [business/index.md, contracts/api/cli.md]
downstream: [integrations/downstream/record-daemon.md, architecture/record-replay-engine.md, business/domain-models/semantic-steps.md]
---

# `WF-03` · 录制、语义折叠与 Skill 生成

触发条件：`record start`（默认经 daemon；`--duration>0` 走进程内会话）或 MCP `browser_record_start`。跨进程 + 后台 task 混合执行；最终落盘 `events.jsonl` / `manifest.json` / `steps.json` / `draft.skill.md` 四件套，`RecordingManifest.status` 由 `recording` 迁移到 `stopped`。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: octop-browser record start --privacy mask-sensitive -> src/octop_browser/cli.py:557-585
  ├─ [if args.duration > 0] 进程内分支 (cli.py:558-571)
  │    └─ PrivacySettings(input_policy=args.privacy, url_query_policy="mask-sensitive", screenshot_policy="off")
  │       -> controller.start_in_process -> sleep(duration) -> session.stop(generate_steps=True)
  └─ [else] daemon 分支 (cli.py:572-585)
       ├─ ensure_daemon (record/daemon.py:190-198) -> start_daemon_process -> Popen(:176-187)
       └─ send_request({"command":"start", profile, name, privacy, screenshots:"off"}) (daemon.py:140-165)
            └─ RecordDaemon.dispatch (daemon.py:43-63)
                 ├─ [guard] self.active is not None -> {"ok":False,"error":"A recording is already active"} (:44-49)
                 ├─ PrivacySettings(input_policy=..., url_query_policy="mask-sensitive", screenshot_policy=...) (:50-54)
                 └─ RecordController.start_in_process (record/recorder.py:350-395)
                      ├─ _attach -> launch_or_attach + get_page_ws_url (recorder.py:331-339)
                      ├─ CDPClient.connect(ws_url) -> Runtime.evaluate 取 start_url/title (:357-366)
                      ├─ _recording_id() = "rec_<YYYYmmdd_HHMMSS>_<hex6>" (:43-44)
                      ├─ RecordingManifest(recordingId, createdAt, profile, target, privacy) (:368-377)
                      ├─ store.create(manifest) -> 建 4 个子目录 + events.jsonl (record/store.py:45-62)
                      └─ RecordSession.start (recorder.py:83-99)
                           ├─ _install_on_client -> Runtime.addBinding / addScriptToEvaluateOnNewDocument / Runtime.evaluate (recorder.py:165-180)
                           ├─ attach_known_targets -> 新页签追加 page_opened 事件 (:193-218)
                           └─ create_task(_poll_targets) 每 0.5s (:98-99, :220-230)

[注入 JS 采集] recorder.js:55-73 emit(kind, data) -> fn(JSON.stringify({nonce, schemaVersion, event}))
  ├─ 事件种类：click / dblclick / input / change / keydown / submit / scroll / navigation / history.* / popstate / hashchange / recorder_installed (recorder.js:251-348)
  ├─ readValue：敏感字段 -> {{sensitive_value}}；超 2000 字符或命中正则 -> {{redacted_value}} (recorder.js:243-249)
  └─ Runtime.bindingCalled -> _on_binding_called (recorder.py:256-286)
       ├─ [guard] name != binding_name / len(raw) > max_event_bytes / not _rate_limit_ok() -> 丢弃 (:257-267)
       ├─ [guard] payload["nonce"] != self.nonce -> 丢弃 (:273-274)
       └─ _append(event) -> redact_event (privacy.py:61-81) -> store.append_event + manifest.stats.events += 1 (recorder.py:240-254)

Trigger: record stop / daemon shutdown -> src/octop_browser/cli.py:548-556 或 daemon.py:84-90
  └─ RecordSession.stop(generate_steps=True) (recorder.py:101-134)
       ├─ manifest.status = "stopped"；ended_at = now；write_manifest (:110-112)
       ├─ events = store.read_events -> SemanticProcessor(rec_id, events).process() (semantic.py:338-351)
       ├─ manifest.stats.steps = len(steps.steps)；write_steps -> steps.json (store.py:99-109)
       └─ SkillGenerator(steps, skill_name).generate() -> write_skill(draft=True) (skill_generator.py:32-99)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝 / 降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 录制模式选择 | `_run_record`（`src/octop_browser/cli.py:557-585`） | `args.duration and args.duration > 0` | 进程内会话（sleep 后自动 stop）；否则走 daemon | 决定是否拉起独立进程 |
| daemon 活跃守卫 | `dispatch`（`src/octop_browser/record/daemon.py:43-49`） | `self.active is not None` | 返回 `"A recording is already active"`，不新建会话 | 无 |
| 单事件字节上限 | `_on_binding_called`（`src/octop_browser/record/recorder.py:264-267`） | `len(raw.encode("utf-8")) > rr_settings.max_event_bytes`（默认 65536） | 丢弃该事件 | 无 |
| 每秒事件上限 | `_rate_limit_ok`（`src/octop_browser/record/recorder.py:232-238`） | `self._tick_events <= max_events_per_second`（默认 100） | 超限丢弃 | 无 |
| nonce 校验 | `_on_binding_called`（`:273-274`） | `payload.get("nonce") != self.nonce` | 丢弃，防注入脚本伪造 | 无 |
| 输入防抖 | `onInput`（`src/octop_browser/record/injected/recorder.js:264-269`） | `setTimeout(..., 300)` | 300ms 内重复 input 合并为一次 emit | 减少重复 fill 步骤 |
| 滚动节流 | `onScroll`（`src/octop_browser/record/injected/recorder.js:289-297`） | `now - lastScrollAt < 500` 直接返回 | 500ms 内多次滚动只保留一次 | 减少 scroll 步骤 |
| 敏感值脱敏 | `readValue`（`src/octop_browser/record/injected/recorder.js:243-249`）、`redact_event`（`src/octop_browser/record/privacy.py:61-81`） | `SENSITIVE_RE` 命中字段或值、值长 > 2000 | 写 `{{sensitive_value}}` / `{{redacted_value}}` / `{{sensitive_value}}` 并置 `redacted=True` | 明文不落盘 |
| 事件白名单 | `_filter_events`（`src/octop_browser/record/semantic.py:353-370`） | `kind in allowed`（14 种） | 不在白名单的事件不进入折叠 | 无 |
| 起始页识别 | `_start_url`（`src/octop_browser/record/semantic.py:372-394`） | 仅取 `seq <= 1` 的 `recorder_installed` 事件 | 迟到的 installer 事件被视为目标页而非起始页 | 决定 `StepsDocument.startUrl` |
| 低信号点击丢弃 | `_is_low_signal_result_click`（`src/octop_browser/record/semantic.py:277-316`） | `text >= 160` 或全 `nth-of-type` 选择器 | 跳过该 click，避免回放动态结果区 | 无 |
| 空白页点击改写 | `_is_blank_page_click`（`src/octop_browser/record/semantic.py:263-274`） | `url == "about:blank"` 且 target 为 `body`/`html` 或 xpath 为 `/html`、`/html/body[1]` | 改写成 `navigate` 步骤 | 无 |
| 重复 fill 折叠 | `_same_fill_step`（`src/octop_browser/record/semantic.py:173-178`） | 同 `kind=fill`、同 `value`、同 target | 跳过后续重复 | 无 |
| 变量推断 | `_var_for`（`src/octop_browser/record/semantic.py:122-170`） | `{{...}}` → secret；邮箱 → email；搜索线索 → query；date → date；否则稳定 slug（≤40 字符） | 值替换为 `{{name}}` 并登记 `inputs` | `steps.json.inputs` |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> idle: daemon 启动
    idle --> recording: start 命令成功
    recording --> recording: 采集事件 / 新页签注入
    recording --> stopped: stop / shutdown / duration 到期
    idle --> failed: daemon 不可达
    recording --> failed: 会话异常
    stopped --> [*]: 生成 steps.json 与 draft.skill.md
    failed --> [*]: 返回 ok=False 信封
```

- **不可违反的业务不变量**：`RecordingManifest.status` 只允许 `recording` / `stopped` / `failed`（`src/octop_browser/record/models.py:9`）；`write_manifest` 必须走临时文件 + `tmp.replace(path)` 原子写（`src/octop_browser/record/store.py:64-76`），否则并发读会拿到半截 JSON。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| daemon 不可达 | `OSError` / `TimeoutError`（`src/octop_browser/record/daemon.py:152-159`） | 返回 `{"ok":False,"error":"Record daemon is not running. Start it with ..."}`，不抛裸 socket 错误 |
| 守护进程 30 次轮询未起 | `for _ in range(30)`（`:194-198`） | `{"ok":False,"error":"Daemon did not start", **data}` |
| `record stop` 的 id 不匹配 | `rec_id and rec_id != active.manifest.recording_id`（`:67-72`） | 报 `Active recording is <id>, not <rid>`，不误停其他录制 |
| `shutdown` 时仍有活跃录制 | `if self.active is not None`（`:85-89`） | 先 `active.stop(generate_steps=True)` 再 `_close_server`，不丢 steps |
| 目标状态文件写失败 | `except OSError`（`src/octop_browser/profile.py:83-84`） | 仅 `logger.debug`，下一次 attach 走启发式，不阻断录制 |
| 事件 JSON 解析失败 | `except json.JSONDecodeError`（`src/octop_browser/record/recorder.py:269-272`） | 丢弃该 binding 载荷 |
| manifest 读失败 | `except Exception`（`src/octop_browser/record/store.py:129-132`） | `list_recordings` 跳过损坏目录，不影响其余录制 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **入向参数与权限入口**：`src/octop_browser/cli.py:346-388` 的 `record` 子命令参数 → `_run_record`（`src/octop_browser/cli.py:537-607`）→ `src/octop_browser/mcp_server.py:164-227` 的 `browser_record_*` Tool Schema → [`contracts/api/cli.md`](../contracts/api/cli.md)。
2. **下游字典拼装**：`send_request` 请求键（`src/octop_browser/record/daemon.py:50-54`）与注入 JS 的 `emit` 信封（`src/octop_browser/record/injected/recorder.js:60-71`），契约见 [`record-daemon.md`](../integrations/downstream/record-daemon.md)。
3. **状态枚举与调用方展示**：`RecordingStatus`（`src/octop_browser/record/models.py:9`）、`recording_summary`（`src/octop_browser/record/store.py:135-162`）与 `SkillGenerator._workflow_md`（`src/octop_browser/record/skill_generator.py:113-174`）联动；新增 `kind` 需同步 `SemanticProcessor._filter_events`（`src/octop_browser/record/semantic.py:353-370`）。
4. **必跑流程闭环回归**：`pytest tests/unit/test_record_replay_semantic.py tests/unit/test_record_replay_store_skill.py tests/unit/test_record_daemon_client.py -q`；端到端冒烟 `python3 scripts/record_replay_smoke.py --json`，见 [构建与单测映射](../operations/dev-and-test.md)。

以上规则与阈值均取自当前工作树字面源码，字段字典见 [语义步骤模型](domain-models/semantic-steps.md)，修改前须按 `路径:行号` 回读核验。
