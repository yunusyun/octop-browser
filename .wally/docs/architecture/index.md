---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/dom/builder.py, src/octop_browser/profile.py, src/octop_browser/record/store.py, src/octop_browser/record/daemon.py, src/octop_browser/record/semantic.py, src/octop_browser/record/replay.py, src/octop_browser/install.py, src/octop_browser/idle.py, pyproject.toml]
symbols: [browser_tool, BrowserSession, main, call_tool, CDPClient, launch_or_attach, DOMBuilder, ProfileManager, RecordingStore, RecordDaemon, SemanticProcessor, ReplayRunner, ensure_chromium, BrowserIdleController]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, operations/boundary.md]
---

# 组件技术架构总表

按运行时框架模型（Archetype）汇总全仓 7 个成篇组件，并把不单独成篇的工具文件、配置与脚本归入 Tier 3 兜底表；末尾给出全仓目录零遗漏对账，确保 `git ls-files` 中任一源码目录都能 O(1) 反查到知识文档。核心技术栈为 `websockets` + `aiohttp` + `pydantic` + `mcp`（`pyproject.toml:24-31`），运行时无 Playwright 驱动。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `api-service` | `API Service` | `src/octop_browser/tool_interface.py`、`src/octop_browser/session.py` | `browser_tool`（`src/octop_browser/tool_interface.py:91`）、`BrowserSession.create`（`src/octop_browser/session.py:198`） | 按 profile 复用会话、动作动态分发、钩子计量、错误兜底 | CLI / MCP / Python 调用方 | `core-engine`、`data-and-adapter` | [`api-service.md`](api-service.md) |
| `ui-and-cli` | `UI & CLI` | `src/octop_browser/cli.py`、`src/octop_browser/mcp_server.py` | `main`（`src/octop_browser/cli.py:631`）、`call_tool`（`src/octop_browser/mcp_server.py:391`） | argparse 命令树、MCP Tool Schema、stdio/SSE 双传输、JSON 输出归一 | 终端用户 / MCP Client | `api-service` | [`ui-and-cli.md`](ui-and-cli.md) |
| `core-engine` | `Core Engine` | `src/octop_browser/cdp/`、`src/octop_browser/dom/`、`src/octop_browser/actions/` | `CDPClient.send`（`src/octop_browser/cdp/client.py:75`）、`launch_or_attach`（`src/octop_browser/cdp/launcher.py:497`）、`DOMBuilder.build`（`src/octop_browser/dom/builder.py:160`） | CDP 帧编解码、Chrome 进程自愈、DOM 四级输出与 ref、输入事件 | `api-service` | Chromium CDP | [`core-engine.md`](core-engine.md) |
| `data-and-adapter` | `Data & Adapter` | `src/octop_browser/settings.py`、`src/octop_browser/profile.py`、`src/octop_browser/record/store.py` | `ProfileManager.get_or_create`（`src/octop_browser/profile.py:165`）、`RecordingStore.write_manifest`（`src/octop_browser/record/store.py:64`） | 环境变量单例、profile 端口/目标粘连、录制产物 JSON 原子写 | `api-service`、`record-replay-engine` | 磁盘状态文件 | [`data-and-adapter.md`](data-and-adapter.md) |
| `async-job-worker` | `Async/Cron Worker` | `src/octop_browser/idle.py`、`src/octop_browser/record/daemon.py`、`src/octop_browser/record/recorder.py` | `BrowserIdleController._run`（`src/octop_browser/idle.py:111`）、`RecordDaemon.run`（`src/octop_browser/record/daemon.py:107`） | 空闲看门狗、Unix socket 守护进程、多页签轮询 task | `ui-and-cli`、`api-service` | `core-engine`、`record-replay-engine` | [`async-job-worker.md`](async-job-worker.md) |
| `record-replay-engine` | `Core Engine` | `src/octop_browser/record/semantic.py`、`src/octop_browser/record/replay.py`、`src/octop_browser/record/injected/recorder.js` | `SemanticProcessor.process`（`src/octop_browser/record/semantic.py:338`）、`ReplayRunner.run`（`src/octop_browser/record/replay.py:25`） | 事件折叠、变量抽取、目标打分匹配、回放验证与失败取证 | `async-job-worker`、`ui-and-cli` | `api-service`、`data-and-adapter` | [`record-replay-engine.md`](record-replay-engine.md) |
| `installer` | `Async/Subprocess Orchestrator` | `src/octop_browser/install.py`、`src/octop_browser/playwright_download.py`、`src/octop_browser/linux_deps.py` | `ensure_chromium`（`src/octop_browser/install.py:280`）、`install_chromium_stream`（`src/octop_browser/install.py:486`） | pip 引导、CDN 竞速、下载与系统依赖子进程、版本校验、流式事件 | `ui-and-cli` | Playwright CDN / 包管理器 | [`installer.md`](installer.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

以下文件数少、无需独立成篇，登记核心导出与调用方，禁止重复造轮子：

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `src/octop_browser/models.py` | `ActionMetrics`、`ToolResult`、`TabInfo` | 全仓动作层 | Pydantic 结果包络与计量载体（`src/octop_browser/models.py:10-42`） |
| `src/octop_browser/hooks.py` | `HooksMixin`、`_VALID_EVENTS` | `src/octop_browser/session.py` | 四个事件注册与 `_fire`，异常不阻断动作（`src/octop_browser/hooks.py:14-53`） |
| `src/octop_browser/mode.py` | `BrowserMode`、`normalize_mode`、`has_desktop_environment`、`resolve_headless` | `src/octop_browser/settings.py`、`src/octop_browser/session.py`、`src/octop_browser/record/recorder.py` | 三态模式归一与桌面环境探测（`src/octop_browser/mode.py:21-75`） |
| `src/octop_browser/dom/refs.py` | `RefCache` | `src/octop_browser/dom/builder.py`、`src/octop_browser/actions/interact.py` | ref 到 CDP `nodeId` 映射与导航失效（`src/octop_browser/dom/refs.py:6-29`） |
| `src/octop_browser/actions/navigate.py` | `navigate` / `go_back` / `go_forward` / `reload` | `src/octop_browser/session.py` | 四个导航动作与 `_LOAD_EVENT_TIMEOUT_SECONDS = 5.0`（`src/octop_browser/actions/navigate.py:13`、`:25-87`） |
| `src/octop_browser/actions/interact.py` | `click` / `type_text` / `fill_text` / `press_key` / `scroll` / `hover` / `select_value` | `src/octop_browser/session.py` | 坐标解析与 `Input.dispatch*` 事件组装（`src/octop_browser/actions/interact.py:32-273`） |
| `src/octop_browser/actions/capture.py` | `screenshot`、`_resolve_path`、`_page_context` | `src/octop_browser/session.py` | PNG 落盘与 `metadata` 富化（`src/octop_browser/actions/capture.py:46-228`） |
| `src/octop_browser/actions/js_eval.py` | `eval_js` | `src/octop_browser/session.py`、`src/octop_browser/record/replay.py` | `Runtime.evaluate` 求值并序列化返回值（`src/octop_browser/actions/js_eval.py:12-59`） |
| `src/octop_browser/cdp/launch_prep.py` | `prepare_chrome_launch`、`ensure_xdg_runtime_dir`、`clear_profile_locks`、`recover_profile` | `src/octop_browser/cdp/launcher.py` | 启动前 XDG/锁/可写目录自愈（`src/octop_browser/cdp/launch_prep.py:63-251`） |
| `src/octop_browser/record/models.py` | `PrivacySettings`、`RecordingManifest`、`StepsDocument`、`SemanticStep` | `record/*` | 录制产物模型与 camelCase 别名（`src/octop_browser/record/models.py:9-87`） |
| `src/octop_browser/record/settings.py` | `RecordReplaySettings` | `src/octop_browser/record/store.py`、`src/octop_browser/record/daemon.py`、`src/octop_browser/record/recorder.py` | 录制目录与限流阈值（`src/octop_browser/record/settings.py:22-38`） |
| `src/octop_browser/record/privacy.py` | `redact_url`、`is_sensitive_target`、`redact_event` | `src/octop_browser/record/recorder.py`、`src/octop_browser/record/semantic.py` | URL 查询键与敏感输入脱敏（`src/octop_browser/record/privacy.py:11-81`） |
| `src/octop_browser/record/url_filter.py` | `is_transient_auth_or_risk_url`、`is_replayable_page_url` | `src/octop_browser/record/semantic.py`、`src/octop_browser/record/replay.py` | 剔除风控跳转与浏览器内部页（`src/octop_browser/record/url_filter.py:11-53`） |
| `src/octop_browser/record/matcher.py` | `match_target` | `src/octop_browser/record/replay.py` | 结构化 DOM 元素加权打分匹配（`src/octop_browser/record/matcher.py:19-62`） |
| `src/octop_browser/record/skill_generator.py` | `SkillGenerator.generate` | `src/octop_browser/record/recorder.py`、`src/octop_browser/cli.py` | 由 steps 生成 `draft.skill.md`（`src/octop_browser/record/skill_generator.py:19-187`） |
| `src/octop_browser/cdp/__init__.py`、`src/octop_browser/actions/__init__.py`、`src/octop_browser/dom/__init__.py` | 空包标记 | 各子包 | 仅作包路径声明，无导出逻辑 |
| `src/octop_browser/py.typed` | PEP 561 标记 | 打包配置 | 声明包内类型信息可被 mypy 消费 |

## 3. 全仓目录零遗漏对账（Source-to-Doc Coverage）

| 仓库目录（`git ls-files` 二级前缀） | 目录性质 | 归档位置 |
|---|---|---|
| `src/octop_browser/`（根模块） | 应用源码 | 本页 Tier 1 矩阵 + [`api-service.md`](api-service.md) |
| `src/octop_browser/actions/`、`src/octop_browser/cdp/`、`src/octop_browser/dom/` | 应用源码 | 本页 Tier 2/3 + [`core-engine.md`](core-engine.md) |
| `src/octop_browser/record/`、`src/octop_browser/record/injected/` | 应用源码 | 本页 Tier 1/3 + [`async-job-worker.md`](async-job-worker.md)、[`record-replay-engine.md`](record-replay-engine.md) |
| `tests/`、`tests/unit/`、`tests/integration/` | 测试源码 | [构建与单测映射](../operations/dev-and-test.md) |
| `scripts/` | 冒烟脚本 | [构建与单测映射](../operations/dev-and-test.md) |
| `skills/octop-browser/`、`skills/octop-browser-zh/` | Agent Skill 资产 | [部署与运行时](../operations/deployment-and-runtime.md) |
| `.github/workflows/`、`.githooks/` | CI / 提交门禁 | [构建与单测映射](../operations/dev-and-test.md) |
| `.agents/skills/`、`.codebuddy/`、`.claude/`、`.codex/`、`.cursor/`、`.windsurf/`、`.agent/` | IDE 协作配置（非运行时源码） | [认知边界声明](../operations/boundary.md) |
| `.wally/`、`assets/images/` | SOP 配置与静态资产 | [认知边界声明](../operations/boundary.md) |
| `pyproject.toml`、`Makefile`、`uv.lock`、`.python-version`、`.pre-commit-config.yaml` | 构建与依赖配置 | [构建与单测映射](../operations/dev-and-test.md)、[配置手册](../contracts/configuration.md) |

依赖边明细见 [模块依赖矩阵](module-dep-matrix.md)，外部下游清单见 [上下游集成总览](../integrations/index.md)；以上目录均取自当前工作树 `git ls-files`，新增目录须同步补登本表。

## 4. 目录覆盖维护约定

新增源码目录或文件必须同步登记第 2 节 Tier 3 表与第 3 节对账表，并更新 [模块依赖矩阵](module-dep-matrix.md) 与 [认知边界声明](../operations/boundary.md)；目录层级超过两级时须重新评估路由结构。
