---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, .githooks/pre-commit, .github/workflows/ci.yml, tests/unit/conftest.py, tests/integration/conftest.py, scripts/record_replay_smoke.py, .pre-commit-config.yaml]
symbols: [make_all, make_lint, make_typecheck, make_test, make_build, make_mcp, make_publish, pytest_collection_modifyitems, _isolate_octop_env, run_smoke]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/pitfalls-and-adr.md, operations/boundary.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

运行时约束为 Python 3.11+（`pyproject.toml:14`），依赖以 `uv` 为主、pip 兜底；所有命令经 `Makefile` 收敛。提交门禁 `make all`（format + lint + typecheck + test）由 `.githooks/pre-commit` 强制执行，CI 只对 PR 跑三道检查。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 / 前置环境变量 |
|---|---|---|---|
| 安装依赖 | `make install`（`uv sync --extra dev`，无 uv 时 `pip install -e ".[dev]"`） | `Makefile:156-163`、`pyproject.toml:33-42` | Python 3.11+；`pytest-asyncio` 为 `asyncio_mode="auto"`（`pyproject.toml:78-80`） |
| 全量质量门禁 | `make all` = `format` + `lint` + `typecheck` + `test` | `Makefile:120-121` | 提交前必须全绿；`format` 会改写文件 |
| Lint | `make lint` → `ruff check src tests` + `ruff format --check src tests` | `Makefile:123-128`、`pyproject.toml:55-59` | `line-length=88`，select `E F I N W` |
| 类型检查 | `make typecheck` → `mypy src` | `Makefile:136-139`、`pyproject.toml:73-76` | `strict=true`，`python_version="3.11"` |
| 全量单测 | `make test` → `pytest --cov=octop_browser --cov-report=term-missing` | `Makefile:141-144`、`pyproject.toml:78-86` | 集成测试无 Chrome 时自动 skip |
| 单元专属 | `uv run pytest tests/unit/ -q` | `tests/integration/conftest.py:6-11` | 无需 Chrome |
| 单文件 / 单用例 | `uv run pytest tests/unit/test_mode.py -q`、`uv run pytest tests/unit/test_settings.py::test_env_override_browser_mode -q` | `CODEBUDDY.md` 命令段 | 改单模块优先跑精准用例 |
| 构建产物 | `make build` → `uv build --out-dir dist .` 生成 wheel + sdist | `Makefile:64-77`、`pyproject.toml:1-6`、`:52-53` | hatchling 打包 `src/octop_browser` |
| 启动 MCP | `make mcp` → `python -m octop_browser.mcp_server` | `Makefile:114-116`、`pyproject.toml:49-50` | 默认 stdio；设 `MCP_PORT` 切 SSE |
| 本地发布 | `make publish`（`PYPI_TOKEN` 或交互输入） | `Makefile:81-102` | 公共发布改用 `/publish` skill 与 Actions |
| 端到端冒烟 | `python3 scripts/record_replay_smoke.py --json` | `scripts/record_replay_smoke.py:133-164` | 需真实 Chrome；`--headed` / `--base-dir` / `--cdp-port-start` 可选 |
| 提交门禁安装 | `make install-hooks` → `git config core.hooksPath .githooks` | `Makefile:148-154`、`.githooks/pre-commit:1-40` | 每 clone 一次；`SKIP_PRECOMMIT=1` 或 `--no-verify` 仅紧急绕过 |
| CI 检查 | PR 触发 `make install` → 装 Chromium → `make lint` → `make typecheck` → `make test` | `.github/workflows/ci.yml:1-44` | Python 3.11 / 3.12 矩阵；`fail-fast: false` |
| 备用门禁 | `.pre-commit-config.yaml`（ruff + ruff-format + mypy） | `.pre-commit-config.yaml:1-12` | `core.hooksPath` 覆盖 `.git/hooks`，`make all` 是其超集 |

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

> Agent 改代码后必查此表，精准运行受影响模块的回归套件。

| 被修改的源码文件 / 目录 | 必跑测试文件 | 关键测试函数 / 覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `src/octop_browser/settings.py`、`src/octop_browser/mode.py` | `tests/unit/test_settings.py`、`tests/unit/test_mode.py` | 环境变量覆盖、`normalize_mode` 非法值、`has_desktop_environment` | `uv run pytest tests/unit/test_settings.py tests/unit/test_mode.py -q` |
| `src/octop_browser/tool_interface.py` | `tests/unit/test_tool_interface.py` | 20 动作白名单、`_error_result`、断线重连、profile 复用 | `uv run pytest tests/unit/test_tool_interface.py -q` |
| `src/octop_browser/session.py` | `tests/unit/test_tool_interface.py`、`tests/integration/test_session.py` | 动作分发、计量汇总、tab 切换、CDP 装配 | `uv run pytest tests/unit/test_tool_interface.py tests/integration/test_session.py -q` |
| `src/octop_browser/cli.py` | `tests/unit/test_cli.py` | 24 顶层命令、`_ACTION_ALIAS`、`--json` 渲染、退出码 | `uv run pytest tests/unit/test_cli.py -q` |
| `src/octop_browser/mcp_server.py` | `tests/unit/test_mcp_server.py` | 25 Tool 注册、`_ACTION_MAP`、call_tool 分发 | `uv run pytest tests/unit/test_mcp_server.py -q` |
| `src/octop_browser/cdp/launcher.py`、`src/octop_browser/cdp/launch_prep.py` | `tests/unit/test_launcher.py`、`tests/unit/test_launch_prep.py` | `find_chrome`、`_build_flags`、XDG/锁自愈、returncode 21 重试 | `uv run pytest tests/unit/test_launcher.py tests/unit/test_launch_prep.py -q` |
| `src/octop_browser/cdp/client.py` | `tests/unit/test_idle.py`、`tests/unit/test_tool_interface.py` | `send` 帧 ID、`send_passive`、断线异常 | `uv run pytest tests/unit/test_idle.py -q` |
| `src/octop_browser/dom/builder.py`、`src/octop_browser/dom/refs.py` | `tests/unit/test_dom_builder.py`、`tests/unit/test_refs.py` | 四级输出、ref 前缀、导航失效 | `uv run pytest tests/unit/test_dom_builder.py tests/unit/test_refs.py -q` |
| `src/octop_browser/actions/*.py` | `tests/unit/test_capture.py`、`tests/unit/test_navigate_actions.py` | 参数字典、CDP 命令组装、错误短路 | `uv run pytest tests/unit/test_capture.py tests/unit/test_navigate_actions.py -q` |
| `src/octop_browser/models.py`、`src/octop_browser/hooks.py`、`src/octop_browser/idle.py`、`src/octop_browser/profile.py` | `tests/unit/test_models.py`、`tests/unit/test_hooks.py`、`tests/unit/test_idle.py`、`tests/unit/test_profile.py` | 模型字段、钩子事件、空闲回收、端口分配 | `uv run pytest tests/unit/test_models.py tests/unit/test_hooks.py tests/unit/test_idle.py tests/unit/test_profile.py -q` |
| `src/octop_browser/install.py`、`src/octop_browser/playwright_download.py`、`src/octop_browser/linux_deps.py` | `tests/unit/test_install.py`、`tests/unit/test_playwright_download.py`、`tests/unit/test_linux_deps.py` | pip 引导、CDN 竞速、包管理器矩阵、verify 门禁 | `uv run pytest tests/unit/test_install.py tests/unit/test_playwright_download.py tests/unit/test_linux_deps.py -q` |
| `src/octop_browser/record/semantic.py`、`src/octop_browser/record/matcher.py` | `tests/unit/test_record_replay_semantic.py` | 事件折叠、变量抽取、目标打分阈值 45 | `uv run pytest tests/unit/test_record_replay_semantic.py -q` |
| `src/octop_browser/record/replay.py` | `tests/unit/test_record_replay_replay_runner.py` | step.kind 分支、验证类型、失败取证 | `uv run pytest tests/unit/test_record_replay_replay_runner.py -q` |
| `src/octop_browser/record/store.py`、`src/octop_browser/record/skill_generator.py`、`src/octop_browser/record/daemon.py` | `tests/unit/test_record_replay_store_skill.py`、`tests/unit/test_record_daemon_client.py` | manifest 原子写、Skill 生成、daemon 请求字典 | `uv run pytest tests/unit/test_record_replay_store_skill.py tests/unit/test_record_daemon_client.py -q` |
| 录制回放闭环 | `tests/integration/test_record_replay_e2e.py`、`scripts/record_replay_smoke.py` | 真实 Chrome 下录制→折叠→换参回放→URL 校验 | `python3 scripts/record_replay_smoke.py --json` |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

从 `tests/unit/conftest.py`、`tests/integration/conftest.py` 与 CI 提取的硬约定，新增单测必须严格复用：

1. **环境变量隔离**：`tests/unit/conftest.py:23-35` 的 `_isolate_octop_env` 是 `autouse` fixture，删除所有 `BROWSER_USE_*` 环境变量并逐字段重置模块级 `settings` 单例（`src/octop_browser/settings.py:185`）；禁止在单测里直接改单例而不重置。
2. **集成测试自动跳过**：`tests/integration/conftest.py:6-11` 的 `pytest_collection_modifyitems` 在 `find_chrome()` 返回 `None` 时给所有路径含 `integration` 的用例打 `skip`；无 Chrome 的机器上单元套件仍保持全绿。
3. **异步测试无需装饰器**：`pyproject.toml:78-80` 设 `asyncio_mode = "auto"`，`pytest-asyncio` 自动识别 async 测试函数。
4. **临时目录注入**：`scripts/record_replay_smoke.py:57-73` 用 `TemporaryDirectory` + 显式 `OctopSettings` / `ProfileManager(base_dir=...)` / `RecordingStore(RecordReplaySettings(base_dir=...))` 隔离，禁止复用 `$HOME` 真实状态目录。
5. **Mock 边界**：CDP 交互用 fake `CDPClient` 桩，不启动真实 Chrome 即可跑单元；`tests/unit/test_install.py` 用 `monkeypatch` 替身 `subprocess.run` 与 `urlopen`，不产生真实下载。
6. **提交禁令**：`.githooks/pre-commit:16-38` 会先记录暂存文件、`make all` 的 `format` 改写后 `git add` 回暂存；禁止提交测试生成的临时数据库、日志、向量快照、录制产物或本机会话记录。
7. **CI 版本矩阵**：`.github/workflows/ci.yml:19-23` 固定 Python 3.11 / 3.12；`pyproject.toml:5` 与 `:28-31` 的 `hatchling<1.33` / `mcp<3` 上界不可随意放宽，否则打包元数据或 MCP 装饰器注册会失效，见 [高危雷区](pitfalls-and-adr.md)。

以上命令与映射 100% 取自当前工作树构建配置；CI 发布链路见 [部署与运行时](deployment-and-runtime.md)，修改前须按 `路径:行号` 回读核验。

## 4. 验证映射维护约定

新增源码模块必须在第 2 节补必跑测试与运行命令的映射；新增测试须复用第 3 节的隔离夹具，禁止提交临时产物，详见 [高危雷区](pitfalls-and-adr.md) 与 [认知边界声明](boundary.md)。
