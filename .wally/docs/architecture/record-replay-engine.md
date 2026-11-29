---
kind: component
scope: record-replay-engine
status: draft
origin: generated
source_paths: [src/octop_browser/record/semantic.py, src/octop_browser/record/replay.py, src/octop_browser/record/matcher.py, src/octop_browser/record/skill_generator.py, src/octop_browser/record/privacy.py, src/octop_browser/record/url_filter.py, src/octop_browser/record/injected/recorder.js]
symbols: [SemanticProcessor, ReplayRunner, match_target, SkillGenerator, redact_event, is_replayable_page_url, _var_for, _attach_navigation_expectations, _run_verification]
upstream: [architecture/async-job-worker.md, contracts/api/cli.md]
downstream: [business/wf-03-record-and-semantic.md, business/wf-04-replay-and-verification.md, business/domain-models/semantic-steps.md]
---

# 事件折叠、目标匹配与回放引擎（Core Engine）

本引擎把注入 JS 上报的高频原始事件折叠为「意图级」语义步骤，再以结构化 DOM 打分匹配把步骤重放到真实页面，并在失败时落取证产物。它不理解坐标与 ref 编号的持久性，只依赖可访问名、标签、选择器候选等稳定描述，因此录制与回放可跨布局变化工作。

## 1. 引擎核心不变量（Hard Invariants）

1. **顺序不变量**：`SemanticProcessor.__init__` 按 `int(e.get("seq", 0))` 升序排序（`src/octop_browser/record/semantic.py:334-336`），所有折叠规则都依赖该顺序；乱序会破坏 `click→input` 合并与导航期望关联。
2. **变量占位不变量**：`fill` / `select` 步骤的值一律替换为 `{{name}}`（`src/octop_browser/record/semantic.py:614-624`），真实值只在 `ReplayRunner._resolve_value` / `_resolve_url` 由 `inputs` 注入（`src/octop_browser/record/replay.py:566-570`、`:606-617`）；明文永不写进 `steps.json`。
3. **可回放 URL 不变量**：`page_opened` / `navigation` 类步骤必须经 `is_replayable_page_url` 过滤（`src/octop_browser/record/semantic.py:523`、`:553`），过滤掉 `about:blank`、`chrome://`、`devtools://` 与已知风控跳转（`src/octop_browser/record/url_filter.py:7-8`、`:44-53`）。
4. **匹配阈值不变量**：`match_target` 只有累计得分 `>= 45` 才返回 ref，否则返回 `not-found`（`src/octop_browser/record/matcher.py:60-62`）；低于阈值必须走 selector/xpath/bbox 兜底（`src/octop_browser/record/replay.py:469-497`）。
5. **失败短路不变量**：任一步骤 `failed` 立即 `break`，写 `failureArtifacts` 并把报告置 `failed`（`src/octop_browser/record/replay.py:272-280`）；全部执行完才做验证（`:281-290`）。

## 2. 事件过滤 → 步骤折叠管线（Pipeline & Thresholds）

```text
SemanticProcessor.process(events) -> src/octop_browser/record/semantic.py:338-351
  ├─ [Stage 1] _filter_events：白名单 14 种 kind (:353-370)
  │    允许: recorder_installed / page_opened / click / dblclick / input / change /
  │          keydown / submit / scroll / navigation / history.pushState /
  │          history.replaceState / popstate / hashchange
  ├─ [Stage 2] _start_url：取 seq<=1 的 recorder_installed 页 URL (:372-394)
  ├─ [Stage 3] _build_steps：逐事件折叠 (:396-593)
  │    ├─ [click+input/change 同目标] 合并为单个 fill/select/set_checked (:444-462)
  │    ├─ [about:blank 空白页点击] 改写成 navigate 步骤 (:419-443)
  │    ├─ [低信号点击] text>=160 或全 nth-of-type 选择器 -> 丢弃 (:277-316)
  │    ├─ [重复 fill] _same_fill_step 命中则跳过 (:482-484)
  │    ├─ [scroll] 仅当坐标非 0 才生成 scroll_to (:502-519)
  │    └─ [navigation] 去重后写 navigate / new_tab (:545-592)
  ├─ [Stage 4] _infer_variables：fill/select 值替换为 {{name}} (:614-624)
  │    ├─ {{...}} 开头 -> kind=secret, base=sensitive_value (:133-136)
  │    ├─ 邮箱 / email 线索 -> kind=email (:137-140)
  │    └─ 搜索线索（q/wd/word/query/search/keyword）-> kind=string, base=query (:141-152)
  ├─ [Stage 5] _attach_navigation_expectations：给 click/press/submit 挂 urlContains (:626-648)
  └─ [Stage 6] _verification：反序取首个含 urlContains 的 expect (:665-669)
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务作用（修改影响） |
|---|---|---|---|
| 低信号文本阈值 | `160` 字符 | `src/octop_browser/record/semantic.py:308-309` | 大于该长度的非交互块点击被丢弃，避免回放动态结果区 |
| 变量命名截断 | `40` 字符 | `src/octop_browser/record/semantic.py:117`、`:119` | `{{...}}` 变量名上限，超长截断影响 `--input` 键 |
| 选择器候选截断 | `[:5]` | `src/octop_browser/record/semantic.py:70` | 每条 target 最多保留 5 个候选，直接影响匹配分数 |
| 匹配得分权重 | selector 交集 +80 / id +70 / nameAttr +60 / name 精确 +50 / role +25 / 名称包含 +20 | `src/octop_browser/record/matcher.py:33-57` | 凑满 45 分才命中；改权重会改变 ref 选择 |
| 匹配通过线 | `>= 45` | `src/octop_browser/record/matcher.py:60` | 低于则 `not-found`，触发 JS 兜底 |
| `wait` 验证超时 | `10000` ms | `src/octop_browser/record/replay.py:194`、`:343`、`:351` | 导航期望与验证步骤的等待上限 |
| 输入防抖 | `300` ms | `src/octop_browser/record/injected/recorder.js:268` | `input` 事件延迟合并，减少重复 fill 步骤 |
| 滚动节流 | `500` ms | `src/octop_browser/record/injected/recorder.js:289-291` | 控制 scroll 事件频率 |
| 文本 / 值上限 | `text(..., 300)`、`value > 2000` 脱敏 | `src/octop_browser/record/injected/recorder.js:19-22`、`:243-248` | 超长值写为 `{{redacted_value}}` |

## 3. 回放执行与验证类型全集

| `step.kind` | 执行分支（`路径:行号`） | 调用的 `browser_tool` 动作 | 兜底 / 特殊规则 |
|---|---|---|---|
| `open` | `src/octop_browser/record/replay.py:53-65` | `navigate` | URL 先经 `_resolve_url` 替换 `{{key}}` 与搜索 query |
| `new_tab` | `:66-83` | `new_tab(force_new=True)` | 记录 `target_map` 映射录制 target → 运行时 tab |
| `click` / `fill` / `select` / `set_checked` | `:84-188` | `dom_tree(level="structured")` → `match_target` → `click` / `fill` / `select` / `eval_js` | 匹配失败走 `_fallback_dom_action`（selector/xpath/bbox，`:469-497`）；`set_checked` 走 `_set_checked_by_ref_js`（`:582-604`） |
| `press` | `:200-207` | `press` | 无 target 匹配 |
| `navigate` | `:208-240` | `switch_tab` + `navigate` | 风控 URL 标 `skipped` 并给 `reason=transient_auth_or_risk_redirect`（`:210-219`） |
| `scroll_to` | `:241-268` | `eval_js(window.scrollTo)` | `value` 格式 `"x,y"`，解析失败回 `(0,0)`（`:559-564`） |
| 其他 | `:269-270` | 无 | 标记 `skipped` |

验证类型 `url_contains` / `text_contains` / `selector_exists` / `title_contains` / `element_text_contains` / `input_value_equals` 分别落在 `src/octop_browser/record/replay.py:341-411`，不支持类型标 `skipped` 并写 `Unsupported verification: <typ>`（`:412-415`）。失败取证写 `reason.txt` / `dom_snapshot.json` / `screenshot.png` / `screenshot_error.txt` 到 `replay-reports/failure_<stamp>_<step_id>/`（`:425-467`）。隐私脱敏在 Python 侧 `redact_event`（`src/octop_browser/record/privacy.py:61-81`）与 JS 侧 `readValue`（`src/octop_browser/record/injected/recorder.js:243-249`）各执行一次；`SkillGenerator.generate`（`src/octop_browser/record/skill_generator.py:32-99`）输出 `draft.skill.md`。

## 4. 共变耦合与扩展清单（Agent Co-Change Playbook）

- **新增事件 kind**：同时改注入 JS 的 `emit(kind)`（`src/octop_browser/record/injected/recorder.js:55-73`）、`_filter_events` 白名单（`src/octop_browser/record/semantic.py:353-370`）与 `_build_steps` 分支（`:396-593`），否则事件能录进 `events.jsonl` 但折叠丢失。
- **新增 step.kind**：`_build_steps` 产出 → `_infer_variables` / `_attach_navigation_expectations` → `ReplayRunner.run` 分支（`src/octop_browser/record/replay.py:47-270`）→ `SkillGenerator._workflow_md`（`src/octop_browser/record/skill_generator.py:113-174`）四处同步，并更新 [语义步骤字段字典](../business/domain-models/semantic-steps.md)。
- **改匹配权重**：`match_target`（`src/octop_browser/record/matcher.py:19-62`）依赖 `structured` DOM 的键名 `selectorCandidates` / `accessibleName` / `nameAttr` / `role`（`src/octop_browser/dom/builder.py:359-399`）；改 DOM 键必须同步打分器与 `tests/unit/test_record_replay_semantic.py`。
- **改脱敏规则**：`SENSITIVE_RE` 与 `URL_KEYS` 在 Python（`src/octop_browser/record/privacy.py:11-24`）与 JS（`src/octop_browser/record/injected/recorder.js:13-17`）各有一份，必须双改并跑 `pytest tests/unit/test_record_replay_semantic.py tests/unit/test_record_replay_store_skill.py -q`。
- **端到端冒烟**：`python3 scripts/record_replay_smoke.py --json`（`scripts/record_replay_smoke.py:133-164`）以本地表单页验证录制→折叠→换参回放→URL 校验闭环，见 [构建与单测映射](../operations/dev-and-test.md)。

以上锚点均取自当前工作树字面源码；流程级细节见 [`wf-03`](../business/wf-03-record-and-semantic.md) 与 [`wf-04`](../business/wf-04-replay-and-verification.md)，修改前须回读核验。
