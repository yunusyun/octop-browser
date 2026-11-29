---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/record/replay.py, src/octop_browser/record/matcher.py, src/octop_browser/record/store.py, src/octop_browser/tool_interface.py]
symbols: [_run_replay, ReplayRunner.run, match_target, _resolve_value, _resolve_url, _fallback_dom_action, _run_verification, _capture_failure_artifacts, _write_report, browser_tool]
upstream: [business/index.md, contracts/api/cli.md]
downstream: [integrations/downstream/chrome-cdp.md, business/domain-models/semantic-steps.md, operations/runbook-and-observability.md]
---

# `WF-04` · 回放、验证与失败取证

触发条件：`replay run <recording_id>` 或 MCP `browser_replay_run`。同步多动作编排；读取 `steps.json` 逐条重放，最终写 `replay-reports/replay_<timestamp>.json`，`status` 为 `passed` / `failed`；任一失败额外产出 `failure_<stamp>_<step_id>/` 取证目录。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: octop-browser replay run <id> --input k=v -> src/octop_browser/cli.py:610-623
  ├─ [parse] item.split("=", 1) 组装 inputs dict (cli.py:611-615)
  └─ ReplayRunner.run(recording_id, profile, inputs) -> src/octop_browser/record/replay.py:25
       ├─ steps_doc = store.read_steps(recording_id) (:31)
       ├─ [guard] not steps_doc.steps -> raise RuntimeError("Recording has no replayable steps") (:45-46)
       ├─ report 初始 status="running"，含 inputs / stepsLoaded / steps / verification (:35-43)
       └─ for step in steps_doc.steps (:47)
            ├─ [open] _resolve_url -> browser_tool("navigate") (:53-65)
            ├─ [new_tab] browser_tool("new_tab", force_new=True) + target_map 映射 (:66-83)
            ├─ [click/fill/select/set_checked] (:84-188)
            │    ├─ _switch_for_step_target：按 target_map 切 tab (:307-327)
            │    ├─ browser_tool("dom_tree", level="structured") (:112-114)
            │    ├─ match_target(step.target, dom.content) -> (ref, matchedBy) (:117)
            │    ├─ [if ref] 按 kind 调 click / fill / select / eval_js(set_checked) (:119-153)
            │    └─ [else] _fallback_dom_action：selector/xpath JS 或 bbox 坐标 (:155-188, :469-497)
            │         └─ 仍失败 -> "Could not match target for <id>: <target>" + 取证 + break (:158-180)
            ├─ [press] browser_tool("press", key) (:200-207)
            ├─ [navigate] 风控 URL -> status="skipped", reason="transient_auth_or_risk_redirect" (:208-219)
            │    └─ 否则 switch_tab + navigate (:220-240)
            ├─ [scroll_to] eval_js(window.scrollTo(x,y)) (:241-268)
            ├─ [expect.urlContains] browser_tool("wait", url_contains, timeout_ms=10000) (:189-199)
            └─ [其他] status="skipped" (:269-270)
       ├─ [全部执行完] _run_verification(steps_doc.verification) (:281-290, :329-423)
       ├─ report["status"] = "failed" if verification_failed else "passed" (:290)
       ├─ [任一 failed] _capture_failure_artifacts + break (:272-280, :425-467)
       └─ _write_report -> replay-reports/replay_<ts>.json (:296-298, :647-657)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝 / 降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 空步骤守卫 | `ReplayRunner.run`（`src/octop_browser/record/replay.py:45-46`） | `if not steps_doc.steps` | 抛 `RuntimeError("Recording has no replayable steps")`，报告 `failed` | 写 replay 报告 |
| 目标打分 | `match_target`（`src/octop_browser/record/matcher.py:27-62`） | selector 交集 +80 / id +70 / nameAttr +60 / 名称精确 +50 / role +25 / 名称包含 +20；`best[0] >= 45` 才返回 ref | 低于 45 返回 `(None, "not-found")` 触发兜底 | `entry.matchedBy` |
| 占位符解析 | `_resolve_value`（`src/octop_browser/record/replay.py:566-570`） | `value.startswith("{{") and value.endswith("}}")` | 取 `inputs.get(key, "")`；无输入则填空串 | 步骤实际执行值 |
| URL 占位符解析 | `_resolve_url`（`src/octop_browser/record/replay.py:606-617`） | 先替换所有 `{{key}}`；若 `inputs["query"]` 存在再改搜索 URL | 百度改 `wd`、Google/Bing 改 `q`（`:619-645`），`quote_plus` 编码 | 导航目标 URL |
| 风控跳转跳过 | `src/octop_browser/record/replay.py:210-219` | `is_transient_auth_or_risk_url(url)` | `status="skipped"` + `reason="transient_auth_or_risk_redirect"`，不计失败 | 报告条目 |
| 导航期望等待 | `src/octop_browser/record/replay.py:189-199` | `step.expect["urlContains"]` 存在 | `wait(url_contains, timeout_ms=10000)`；失败把该步置 `failed` | `entry.wait` |
| 验证类型分派 | `_run_verification`（`src/octop_browser/record/replay.py:329-423`） | `url_contains` / `text_contains` / `selector_exists` 用 `wait`；`title_contains` / `element_text_contains` / `input_value_equals` 用 `eval_js` | 不支持类型 `status="skipped"` + `"Unsupported verification: <typ>"` | `report.verification` |
| JS 真值判定 | `_truthy_js_content`（`src/octop_browser/record/replay.py:575-580`） | `str.lower() in {"true", '"true"', "1"}` | 其余按 `bool(content)` | 验证通过与否 |
| 布尔勾选解析 | `_resolve_checked`（`src/octop_browser/record/replay.py:572-573`） | `in {"true","1","yes","on","checked"}` | 其余为 `False` | `set_checked` 目标值 |
| 滚动值解析 | `_parse_scroll_value`（`src/octop_browser/record/replay.py:559-564`） | `value.split(",", 1)` 转 float | 失败回 `(0.0, 0.0)` | `entry.scroll` |
| 失败取证 | `_capture_failure_artifacts`（`src/octop_browser/record/replay.py:425-467`） | 任一步 `failed` 或验证失败 | 写 `reason.txt` / `dom_snapshot.json` / `screenshot.png` / `screenshot_error.txt` | `report.failureArtifacts` |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> running: 载入 steps.json
    running --> passed: 全部步骤通过且验证通过
    running --> failed: 任一动作失败 / 匹配 not-found / 验证失败
    running --> skipped: 风控 URL 或不支持的 step kind
    skipped --> running: continue 下一步
    failed --> [*]: 写 failureArtifacts + replay 报告
    passed --> [*]: 写 replay 报告
```

- **不可违反的业务不变量**：`report["status"]` 只有 `running` / `passed` / `failed` 三值（`src/octop_browser/record/replay.py:38`、`:290`、`:293`）；CLI 仅当 `status == "passed"` 才退出 0（`src/octop_browser/cli.py:623`），`skipped` 不计入通过（`:282-284` 要求至少一条非 skipped 步骤）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 回放总体异常 | `except Exception as exc`（`src/octop_browser/record/replay.py:292-295`） | `report.status="failed"` + `error=str(exc)` + `endedAt`，仍写报告 |
| 无可执行步骤（全 skipped） | `if not executed`（`:282-284`） | 抛 `RuntimeError("Recording has no executable steps")`，置 `failed` |
| 目标匹配失败 | `ref is None`（`:154-180`） | 先 JS selector/xpath/bbox 兜底；仍失败写 `dom_snapshot.json` 与截图并 `break` |
| 切 tab 失败 | `not switched.success`（`:95-108`） | 立即记 `failed`、写取证并 `break`，不继续后续步骤 |
| 截图取证失败 | `shot.error`（`:463-466`） | 改写 `screenshot_error.txt`，取证目录仍可用 |
| `dom_tree` 取快照失败 | `not dom.success`（`:115-116`） | 抛 `RuntimeError(dom.error or "Could not get DOM snapshot")`，进入总体异常分支 |
| 验证失败 | `entry["status"] == "failed"`（`:417-422`） | 写 `report.error` 并 `break`，`_run_verification` 返回 `True` 令总体 `failed` |
| 重复回放同一录制 | 每次 `_write_report` 用时间戳命名（`:651-653`） | 报告不覆盖；`recording_summary` 取字典序最新一份（`src/octop_browser/record/store.py:141-142`） |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **入向参数与权限入口**：`src/octop_browser/cli.py:390-402` 的 `replay run` 参数 → `_run_replay`（`src/octop_browser/cli.py:610-623`）→ `src/octop_browser/mcp_server.py:228-240` 的 `browser_replay_run` Schema → [`contracts/api/cli.md`](../contracts/api/cli.md)。
2. **下游字典拼装**：`browser_tool` 动作调用（`src/octop_browser/record/replay.py:56`、`:120-145`）与 `_selector_xpath_js`（`:499-557`）的注入 JS，契约见 [`chrome-cdp.md`](../integrations/downstream/chrome-cdp.md)；`match_target` 依赖 `structured` DOM 键（`src/octop_browser/dom/builder.py:359-399`）。
3. **状态枚举与前端 / 调用方展示**：`report.status` 与 CLI 退出码（`src/octop_browser/cli.py:623`）、`recording_summary.latestReplayReport`（`src/octop_browser/record/store.py:141-142`）联动；新增 `step.kind` 需同步 [`wf-03`](wf-03-record-and-semantic.md) 的 `SkillGenerator._workflow_md`。
4. **必跑流程闭环回归**：`pytest tests/unit/test_record_replay_replay_runner.py tests/unit/test_record_replay_semantic.py -q`；端到端 `python3 scripts/record_replay_smoke.py --json`，见 [构建与单测映射](../operations/dev-and-test.md)；排障决策树见 [Runbook](../operations/runbook-and-observability.md)。

以上规则与阈值均取自当前工作树字面源码，字段字典见 [语义步骤模型](domain-models/semantic-steps.md)，修改前须按 `路径:行号` 回读核验。
