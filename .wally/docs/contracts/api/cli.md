---
kind: api-contract
scope: cli-commands
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, pyproject.toml, src/octop_browser/install.py, src/octop_browser/record/daemon.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/record/store.py]
symbols: [_build_parser, _add_common_args, _add_mode_args, _ACTION_ALIAS, _action_kwargs, _format_result, _run_action, _run_record, _run_replay, main, ensure_chromium, send_request, RecordController, ReplayRunner, RecordingStore]
upstream: [contracts/api-reference.md, architecture/ui-and-cli.md]
downstream: [integrations/downstream/record-daemon.md, business/wf-03-record-and-semantic.md, business/wf-04-replay-and-verification.md]
---

# CLI 命令契约全集（`octop-browser`）

入口由 `pyproject.toml:49-50` 的 `[project.scripts] octop-browser = "octop_browser.cli:main"` 绑定；`_build_parser()`（`src/octop_browser/cli.py:96-404`）注册 24 个顶层命令、`record` 下 10 个子命令、`replay` 下 1 个子命令。本页逐一列出全部命令的参数，无省略。

## 1. 公共参数与输出约定

| 参数 / 行为 | 精确规则 | 锚点（`路径:行号`） |
|---|---|---|
| `--version` | `importlib.metadata.version("octop-browser")`，找不到返回 `"unknown"` | `src/octop_browser/cli.py:47-52`、`:111-116` |
| `--profile` | 默认 `"default"`，所有动作命令共享 | `src/octop_browser/cli.py:57-61` |
| `--json` (`dest="as_json"`) | 输出完整 `ToolResult.model_dump(mode="json")`；否则成功打印 `content`、失败打印 `ERROR:` | `src/octop_browser/cli.py:62-67`、`:502-511` |
| `--headed` / `--headless` / `--auto` | 互斥组，仅每个 profile 首次调用生效 | `src/octop_browser/cli.py:70-93` |
| `_ACTION_ALIAS` | 9 条连字符→下划线映射（dom-tree/eval-js/go-back/go-forward/new-tab/switch-tab/close-tab/list-tabs/close-session） | `src/octop_browser/cli.py:412-423` |
| `open` 特例 | `urls` 参数走 `browser_tool(list_tabs, urls=...)`，动作名被改为 `list_tabs` | `src/octop_browser/cli.py:520-521` |
| 退出码 | 动作 0/1；`record` 按 `data.get("ok", True)`；`replay run` 仅 `status=="passed"` 退 0 | `src/octop_browser/cli.py:531-534`、`:606-607`、`:623` |

## 2. 动作命令全表（22 个，`src/octop_browser/cli.py:124-317`）

| 命令 | 位置参数 | 专属 flag / 选项 | 映射到 `browser_tool` 的 kwargs | 定义锚点 |
|---|---|---|---|---|
| `install-browser` | 无 | `--quiet` | 不走 `browser_tool`；`chromium_executable()` / `ensure_chromium(quiet=...)`（`src/octop_browser/install.py:94`、`:280`） | `src/octop_browser/cli.py:125-138`、`:637-643` |
| `navigate` | `url`（必填） | 公共参数 + 模式组 | `url` | `src/octop_browser/cli.py:141-144`、`:434` |
| `open` | `urls`（1+ 个） | 公共参数 + 模式组 | `urls`（`src/octop_browser/cli.py:431-432`） | `src/octop_browser/cli.py:147-164` |
| `dom-tree` | 无 | `--level` 枚举 `minimal`/`interactive`/`full`/`structured`，默认 `interactive` | `level` | `src/octop_browser/cli.py:167-185`、`:436` |
| `screenshot` | 无 | `--full-page`、`--element-ref`、`--path` | `full_page` / `element_ref` / `path` | `src/octop_browser/cli.py:188-198`、`:437-443` |
| `click` | 无 | 互斥必填 `--ref` / `--selector` / `--xy X Y` | `ref` / `selector` / `x`,`y` | `src/octop_browser/cli.py:201-209`、`:444-450` |
| `type` | `text`（必填） | `--ref` / `--selector`（互斥） | `text` + 可选 `ref`/`selector` | `src/octop_browser/cli.py:212-218`、`:451-456` |
| `fill` | `text`（必填） | `--ref` / `--selector`（互斥） | `text` + 可选 `ref`/`selector` | `src/octop_browser/cli.py:220-227`、`:457-462` |
| `press` | `key`（必填） | 公共参数 + 模式组 | `key` | `src/octop_browser/cli.py:230-233`、`:463-464` |
| `wait` | 无 | `--url-contains`、`--text`、`--selector`、`--timeout-ms`（默认 10000） | 四个同名 kwargs | `src/octop_browser/cli.py:236-242`、`:465-472` |
| `select` | `value`（必填） | 互斥必填 `--ref` / `--selector` | `value` + `ref`/`selector` | `src/octop_browser/cli.py:245-251`、`:473-478` |
| `scroll` | 无 | `--direction`（枚举 up/down/left/right，默认 down）、`--amount`（默认 300） | `direction` / `amount` | `src/octop_browser/cli.py:254-260`、`:479-481` |
| `hover` | `ref`（必填） | 公共参数 + 模式组 | `ref` | `src/octop_browser/cli.py:263-266`、`:482-483` |
| `eval-js` | `expression`（必填） | 公共参数 + 模式组 | `expression` | `src/octop_browser/cli.py:269-272`、`:484-485` |
| `go-back` | 无 | 公共参数 + 模式组 | 无 | `src/octop_browser/cli.py:275-282`、`:497` |
| `go-forward` | 无 | 公共参数 + 模式组 | 无 | `src/octop_browser/cli.py:275-282`、`:497` |
| `reload` | 无 | 公共参数 + 模式组 | 无 | `src/octop_browser/cli.py:275-282`、`:497` |
| `new-tab` | 无 | `--url`（默认 `None`） | `url`（仅非 None 时） | `src/octop_browser/cli.py:285-288`、`:486-488` |
| `switch-tab` | `tab_id`（必填） | 公共参数 + 模式组 | `tab_id` | `src/octop_browser/cli.py:290-293`、`:489-490` |
| `close-tab` | 无 | `--tab-id`（默认 `None`） | `tab_id`（仅非空时） | `src/octop_browser/cli.py:295-298`、`:491-493` |
| `list-tabs` | 无 | 公共参数 + 模式组 | 无 | `src/octop_browser/cli.py:300-302`、`:497` |
| `close-session` | 无 | `--kill`（默认 False） | `kill`（仅 True 时） | `src/octop_browser/cli.py:305-317`、`:494-496` |

## 3. `record` 子命令全表（10 个，`src/octop_browser/cli.py:319-388`）

| 子命令 | 位置参数 | 专属 flag | 执行分支（`路径:行号`） | 输出字典键 |
|---|---|---|---|---|
| `doctor` | 无 | `--profile`（默认 default）、`--json` | `RecordController.doctor`（`src/octop_browser/cli.py:540-541`、`src/octop_browser/record/recorder.py:341-348`） | `ok` / `profile` / `cdpPort` / `pageWsUrl` |
| `daemon-start` | 无 | `--json` | `ensure_daemon`（`src/octop_browser/cli.py:542-543`、`src/octop_browser/record/daemon.py:190-198`） | `ok` / `pid` / `socket` / `alreadyRunning` |
| `daemon-stop` | 无 | `--json` | `send_request({"command":"shutdown"})`（`src/octop_browser/cli.py:544-545`、`src/octop_browser/record/daemon.py:84-90`） | `ok` / `shutdown` |
| `status` | 无 | `--json` | `send_request({"command":"status"})`（`src/octop_browser/cli.py:546-547`、`src/octop_browser/record/daemon.py:82-83`） | `ok` / `active` |
| `stop` | 无 | `--recording-id`、`--name`、`--no-generate-steps`、`--json` | `send_request({"command":"stop", ...})`（`src/octop_browser/cli.py:548-556`、`src/octop_browser/record/daemon.py:64-81`） | `recordingId` / `events` / `steps` / `stepsPath` / `skillDraft` / `ok` |
| `start` | 无 | `--profile`、`--name`、`--duration`（默认 0.0）、`--privacy`（枚举 none/mask-sensitive/mask-all，默认 mask-sensitive）、`--json` | `--duration>0` 走进程内 `RecordController.start_in_process`（`src/octop_browser/cli.py:557-571`、`src/octop_browser/record/recorder.py:350-395`）；否则 `ensure_daemon` + `send_request({"command":"start"})`（`src/octop_browser/cli.py:572-585`） | `ok` / `recordingId` / `store` / `startUrl` / `name` / `daemon` |
| `list` | 无 | `--json` | `RecordingStore().list_recordings()`（`src/octop_browser/cli.py:586-592`、`src/octop_browser/record/store.py:121-133`） | `recordings`（每项 `model_dump(by_alias=True)`） |
| `show` | `recording_id`（必填） | `--json` | `RecordingStore().recording_summary(id)`（`src/octop_browser/cli.py:593-594`、`src/octop_browser/record/store.py:135-162`） | `recordingId` / `status` / `profile` / `createdAt` / `endedAt` / `startUrl` / `endUrl` / `events` / `steps` / 各路径键 / `hasSteps` / `hasSkillDraft` |
| `generate-steps` | `recording_id`（必填） | `--json` | `RecordController.generate_steps(id)`（`src/octop_browser/cli.py:595-596`、`src/octop_browser/record/recorder.py:397-409`） | `ok` / `recordingId` / `steps` / `stepsPath` |
| `generate-skill` | `recording_id`（必填） | `--name`、`--json` | `RecordController.generate_skill(id, skill_name)`（`src/octop_browser/cli.py:597-598`、`src/octop_browser/record/recorder.py:411-417`） | `ok` / `recordingId` / `skillDraft` |

## 4. `replay` 子命令（1 个，`src/octop_browser/cli.py:390-402`）

| 子命令 | 位置参数 | 专属 flag | 执行分支 | 输出字典键 |
|---|---|---|---|---|
| `run` | `recording_id`（必填） | `--profile`（默认 default）、`--input key=value`（可重复）、`--json` | `_run_replay` 解析 `inputs` dict → `ReplayRunner().run(...)`（`src/octop_browser/cli.py:610-623`、`src/octop_browser/record/replay.py:25-298`） | `recordingId` / `status` / `steps` / `verification` / `reportPath` / `error` / `failureArtifacts` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增命令**：`_build_parser`（`src/octop_browser/cli.py:96-404`）→ `_action_kwargs`（`:426-499`）或 `_run_record` / `_run_replay` 分支 → `_ACTION_ALIAS`（`:412-423`）→ [`api-reference.md`](../api-reference.md) 全量总表 → `tests/unit/test_cli.py`。
- **改 flag**：`_add_common_args` / `_add_mode_args`（`src/octop_browser/cli.py:55-93`）影响全部动作命令；`--json` 的渲染在 `_format_result`（`:502-511`），`record`/`replay` 走另一套 `json.dumps(indent=2)`（`:606`、`:622`）。
- **改 record 请求键**：CLI（`src/octop_browser/cli.py:549-584`）与 MCP（`src/octop_browser/mcp_server.py:400-457`）、daemon（`src/octop_browser/record/daemon.py:39-91`）三处必须同步，逐键契约见 [`record-daemon.md`](../../integrations/downstream/record-daemon.md)。
- **必跑回归**：`pytest tests/unit/test_cli.py tests/unit/test_record_daemon_client.py tests/unit/test_record_replay_replay_runner.py -q`，映射见 [构建与单测映射](../../operations/dev-and-test.md)。

以上命令与参数 100% 取自当前工作树字面源码；动作级 kwargs 语义见 [浏览器动作契约](browser-actions.md)，修改前须按 `路径:行号` 回读核验。
