# octop-browser · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档；可先 `Read(limit=15)` 看顶部 YAML 头确认 `source_paths`、`symbols`、`status`。
> 2. **弱命中与草稿核验纪律**：全部 codewiki 管理页为 `status: draft` / `origin: generated`；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须 `Read(path, offset, limit)` 复核源码字面实现，语义近邻词命中不等于原词被覆盖。
> 3. **人工精修保护**：标为 `origin: human` 或 `status: verified` 的页面严禁覆盖；本次快照中此类页面为 0 篇。基准提交：`chore/wally-init-20261129-c22421` @ `c73d64bbce9177278ac547187ba91b71a3ac8679`，模式 `full`，语言 `zh-CN`。
> 4. **SOP 外部引用页**：`apis/`、`devops/`、`integration_test/`、`sqls/`、`unittest/` 下 7 篇为 `wally-init` 预置的 SOP 权威模板，本知识库只在第 5 节链接，不复制正文、不改写格式、不计入 `pageOrder`。

本仓是 Python 3.11+ 库形态的 Agent-first 浏览器自动化工具：通过纯 CDP（WebSocket，无 Playwright 运行时）驱动真实 Chromium，以稳定 DOM `ref` 与四级低 token 视图提升点选命中率，并按 `profile` 复用 `--user-data-dir` 保持登录态；对外暴露 Public SDK、无状态 `browser_tool`、CLI 命令树与 MCP Server 四套等价入口，附带录制→语义步骤→回放→Skill 生成闭环。全仓无 HTTP 服务端、无 SQL、无 MQ、无跨仓依赖。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传 / 组装给下游** | [参数组装与字段映射](integrations/topology-and-mapping.md) → [`chrome-cdp.md`](integrations/downstream/chrome-cdp.md) → [入向接口参考](contracts/api-reference.md) |
| **新增 / 修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [`api-service.md`](architecture/api-service.md) 与 [`ui-and-cli.md`](architecture/ui-and-cli.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → 对应 [`integrations/downstream/<target>.md`](integrations/downstream/chrome-cdp.md) → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力总表](business/index.md) → 对应 [`business/wf-*.md`](business/wf-01-session-bootstrap.md) → [核心数据模型](business/domain-models/index.md) |
| **新增 / 修改定时任务或后台异步队列** | [`async-job-worker.md`](architecture/async-job-worker.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **改造录制 / 回放 / 目标匹配** | [`record-replay-engine.md`](architecture/record-replay-engine.md) → [`wf-03`](business/wf-03-record-and-semantic.md) 与 [`wf-04`](business/wf-04-replay-and-verification.md) → [语义步骤模型](business/domain-models/semantic-steps.md) |
| **排查 Chrome 启动 / 安装 / 沙箱问题** | [`installer.md`](architecture/installer.md) → [`playwright-installer.md`](integrations/downstream/playwright-installer.md) → [`wf-05`](business/wf-05-install-and-selfheal.md) |
| **理解配置优先级与环境变量** | [配置手册](contracts/configuration.md) → [系统技术架构](overview/system-architecture.md) → [领域术语表](overview/glossary.md) |

---

## 2. 源码目录 / 核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游 / 业务文档 |
|---|---|---|---|
| `src/octop_browser/__init__.py`、`src/octop_browser/models.py` | `Public SDK` / 模型 | [`contracts/api/python-api.md`](contracts/api/python-api.md) | [返回值与计量模型](business/domain-models/tool-result-and-metrics.md) |
| `src/octop_browser/tool_interface.py`、`src/octop_browser/session.py`、`src/octop_browser/hooks.py` | `API Service`（分发 + 会话编排） | [`architecture/api-service.md`](architecture/api-service.md) | [`wf-01`](business/wf-01-session-bootstrap.md)、[`wf-02`](business/wf-02-browser-action.md) |
| `src/octop_browser/cli.py`、`src/octop_browser/mcp_server.py` | `UI & CLI`（命令树 / MCP Tools） | [`architecture/ui-and-cli.md`](architecture/ui-and-cli.md) | [`contracts/api/cli.md`](contracts/api/cli.md)、[`contracts/api/mcp-tools.md`](contracts/api/mcp-tools.md) |
| `src/octop_browser/cdp/`、`dom/`、`actions/`、`src/octop_browser/mode.py` | `Core Engine`（CDP / DOM / 输入事件） | [`architecture/core-engine.md`](architecture/core-engine.md) | [`chrome-cdp.md`](integrations/downstream/chrome-cdp.md) |
| `src/octop_browser/settings.py`、`src/octop_browser/profile.py`、`src/octop_browser/record/models.py`、`src/octop_browser/record/settings.py`、`src/octop_browser/record/store.py` | `Data & Adapter`（配置 / 持久化） | [`architecture/data-and-adapter.md`](architecture/data-and-adapter.md) | [领域模型总览](business/domain-models/index.md) |
| `src/octop_browser/idle.py`、`src/octop_browser/record/daemon.py`、`src/octop_browser/record/recorder.py` | `Async/Cron Worker`（守护 / 看门狗） | [`architecture/async-job-worker.md`](architecture/async-job-worker.md) | [`record-daemon.md`](integrations/downstream/record-daemon.md) |
| `src/octop_browser/record/semantic.py`、`src/octop_browser/record/replay.py`、`src/octop_browser/record/matcher.py`、`src/octop_browser/record/skill_generator.py`、`src/octop_browser/record/privacy.py`、`src/octop_browser/record/url_filter.py`、`src/octop_browser/record/injected/recorder.js` | `Core Engine`（事件折叠 / 回放） | [`architecture/record-replay-engine.md`](architecture/record-replay-engine.md) | [`wf-03`](business/wf-03-record-and-semantic.md)、[`wf-04`](business/wf-04-replay-and-verification.md) |
| `src/octop_browser/install.py`、`src/octop_browser/playwright_download.py`、`src/octop_browser/linux_deps.py` | `Subprocess Orchestrator`（安装编排） | [`architecture/installer.md`](architecture/installer.md) | [`playwright-installer.md`](integrations/downstream/playwright-installer.md) |
| `tests/`、`tests/unit/`、`tests/integration/`、`scripts/` | 验证与冒烟 | [`operations/dev-and-test.md`](operations/dev-and-test.md) | [Runbook](operations/runbook-and-observability.md) |
| `pyproject.toml`、`Makefile`、`.githooks/`、`.github/workflows/`、`.pre-commit-config.yaml` | 构建 / CI / 发布 | [`operations/dev-and-test.md`](operations/dev-and-test.md) | [部署与运行时](operations/deployment-and-runtime.md) |
| `skills/octop-browser*/SKILL.md`、`.agents/skills/`、`.codebuddy/`、`.claude/`、`.codex/`、`.cursor/`、`.windsurf/`、`.agent/` | Agent 资产 / IDE 协作配置 | [部署与运行时](operations/deployment-and-runtime.md) | [认知边界声明](operations/boundary.md) |
| `.wally/`、`assets/images/`、`uv.lock` | SOP 配置 / 静态资产 / 锁文件 | [认知边界声明](operations/boundary.md) | [配置手册](contracts/configuration.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `api-service` | `API Service` | `src/octop_browser/tool_interface.py` / `src/octop_browser/session.py` | `browser_tool` (`src/octop_browser/tool_interface.py:91`) | CLI / MCP / Python | `core-engine` / `data-and-adapter` | [查看](architecture/api-service.md) |
| `ui-and-cli` | `UI & CLI` | `src/octop_browser/cli.py` / `src/octop_browser/mcp_server.py` | `main` (`src/octop_browser/cli.py:631`) / `call_tool` (`src/octop_browser/mcp_server.py:391`) | 终端 / MCP Client | `api-service` | [查看](architecture/ui-and-cli.md) |
| `core-engine` | `Core Engine` | `cdp/` / `dom/` / `actions/` | `CDPClient.send` (`src/octop_browser/cdp/client.py:75`) | `api-service` | Chromium CDP | [查看](architecture/core-engine.md) |
| `data-and-adapter` | `Data & Adapter` | `src/octop_browser/settings.py` / `src/octop_browser/profile.py` / `src/octop_browser/record/store.py` | `ProfileManager.get_or_create` (`src/octop_browser/profile.py:165`) | `api-service` / `record-replay-engine` | 磁盘状态文件 | [查看](architecture/data-and-adapter.md) |
| `async-job-worker` | `Async/Cron Worker` | `src/octop_browser/idle.py` / `src/octop_browser/record/daemon.py` / `src/octop_browser/record/recorder.py` | `RecordDaemon.run` (`src/octop_browser/record/daemon.py:107`) | `ui-and-cli` | `core-engine` / `record-replay-engine` | [查看](architecture/async-job-worker.md) |
| `record-replay-engine` | `Core Engine` | `src/octop_browser/record/semantic.py` / `src/octop_browser/record/replay.py` / `src/octop_browser/record/injected/recorder.js` | `SemanticProcessor.process` (`src/octop_browser/record/semantic.py:338`) | `async-job-worker` / `ui-and-cli` | `api-service` / `data-and-adapter` | [查看](architecture/record-replay-engine.md) |
| `installer` | `Subprocess Orchestrator` | `src/octop_browser/install.py` / `src/octop_browser/playwright_download.py` / `src/octop_browser/linux_deps.py` | `ensure_chromium` (`src/octop_browser/install.py:280`) | `ui-and-cli` | CDN / 包管理器 | [查看](architecture/installer.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [`chrome-cdp`](integrations/downstream/chrome-cdp.md) · [`playwright-installer`](integrations/downstream/playwright-installer.md) · [`record-daemon`](integrations/downstream/record-daemon.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [核心领域与数据模型](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

---

## 5. SOP 外部引用页（External References · 不计入 `pageOrder`）

以下 7 篇由 `wally-init` 预置，属 SOP 流程权威文档，本知识库只做链接与排除理由说明，不复制正文、不改写其英文格式、不强加 8 键 YAML 头：

| 外部页 | 用途 | 排除理由 |
|---|---|---|
| [apis/index.md](apis/index.md) / [apis/_template.md](apis/_template.md) | API 契约索引与单接口模板 | SOP 专用模板，业务 API 事实由 [`contracts/api-reference.md`](contracts/api-reference.md) 按源码锚定 |
| [devops/env.md](devops/env.md) / [devops/test-env-deploy.md](devops/test-env-deploy.md) | 开发环境与测试环境部署 | SOP 执行指引；运行时配置以 [配置手册](contracts/configuration.md) 为准 |
| [integration_test/integration_test.md](integration_test/integration_test.md) | 集成测试规范 | SOP 六阶段产物；实际测试映射见 [构建与单测映射](operations/dev-and-test.md) |
| [sqls/README.md](sqls/README.md) | 数据库 / SQL 文档模板 | 本仓无 SQL 数据库，磁盘 JSON/JSONL 契约见 [领域模型总览](business/domain-models/index.md) |
| [unittest/unittest.md](unittest/unittest.md) | 单元测试规范 | SOP 规范页；精确命令与隔离约定见 [构建与单测映射](operations/dev-and-test.md) |

---

## 6. 知识库元数据

`.wiki-meta.json` 与磁盘 codewiki 管理页 1:1 对齐（共 42 篇，含本页）；`fileToDocs` 聚合全部 `source_paths`，`moduleTree` 登记 42 个页面节点，`verification` 记录 G1–G5 五道门禁结论。本页为第一跳入口，任何 Agent 任务都应从此处按意图路由，不要全量加载目录。
