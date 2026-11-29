---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, .github/workflows/release.yml, .github/workflows/ci.yml, src/octop_browser/record/store.py, src/octop_browser/settings.py, src/octop_browser/cdp/launcher.py, skills/octop-browser/SKILL.md]
symbols: [project.scripts, make_build, make_publish, release_workflow, state_dir, RecordingStore.create, ensure_base, find_chrome, terminate_browser]
upstream: [INDEX.md, contracts/configuration.md, operations/dev-and-test.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md]
---

# 部署产物、进程拓扑与持久化目录契约

本仓是 **Python 库 / CLI 工具**，无常驻服务镜像、无 Dockerfile、无 docker-compose；部署产物为 PyPI wheel + sdist，运行期由调用方进程拉起并按需派生 Chromium 子进程与录制守护进程。本节记录打包资产、运行期磁盘目录树与进程 / 网络边界，不虚构服务拓扑。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与运行用户约束 | 锚点 |
|---|---|---|---|
| `pyproject.toml`（hatchling，`packages=["src/octop_browser"]`） | wheel + sdist | `[project.scripts] octop-browser = "octop_browser.cli:main"`；`requires-python>=3.11` | `pyproject.toml:1-6`、`:14`、`:49-53` |
| `Makefile:64-77` `build` | `dist/*.whl` + `dist/*.tar.gz` | `uv build --out-dir dist .`，先清 `dist/` 与 `build/` | `Makefile:64-77` |
| `Makefile:81-102` `publish` | 上传 PyPI / TestPyPI | `PYPI_TOKEN` 或交互输入；`PYPI_REPO=testpypi` 切测试源 | `Makefile:81-106` |
| `.github/workflows/release.yml` | 测包 → PyPI → GitHub Release → 级联 sync develop | `v*` tag 或 `workflow_dispatch` 触发；`environment: pypi`，`secrets.PYPI_API_TOKEN` | `.github/workflows/release.yml:1-140` |
| `.github/workflows/ci.yml` | PR 质量检查（无产物） | Python 3.11 / 3.12 矩阵，`make lint` / `typecheck` / `test` | `.github/workflows/ci.yml:13-44` |
| `skills/octop-browser/SKILL.md`、`skills/octop-browser-zh/SKILL.md` | 可 `cp -r` 的 Agent Skill 资产 | YAML frontmatter `name` / `description` / `allowed-tools`；需与公开动作 / env 变更同步 | `skills/octop-browser/SKILL.md:1-138` |
| `scripts/record_replay_smoke.py` | 无构建产物，端到端冒烟脚本 | 需真实 Chrome，默认临时目录隔离 | `scripts/record_replay_smoke.py:1-168` |

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

> Agent 编写涉及文件读写的逻辑前，必须严格对齐以下层次；`state_dir()`（`src/octop_browser/settings.py:78-92`）优先 `~/.octop-browser`，若旧目录 `~/.harness-browser`（`:75`）已存在则复用。

```text
<state_dir()> = ~/.octop-browser   （或 legacy ~/.harness-browser）
├── profiles/                                   # BROWSER_USE_PROFILES_DIR
│   ├── .octop-browser-profiles.json            # profile 名 → cdp_port 全量表 (profile.py:120-121)
│   └── <profile>/
│       ├── .octop-browser-target.json          # sticky page target id (profile.py:45-47)
│       ├── SingletonLock / SingletonCookie / SingletonSocket   # Chrome 自有，启动前清理
│       └── <Chrome 自有 user-data-dir 内容>    # cookies / storage，登录态持久化
├── screenshots/                                # BROWSER_USE_SCREENSHOTS_DIR
│   └── octop-<timestamp_ms>.png                # 默认截图名 (capture.py:59)
└── record-replay/                             # BROWSER_RECORD_REPLAY_DIR
    ├── daemon.sock / daemon.pid                # 录制守护进程 IPC (daemon.py:132-137)
    └── recordings/<recordingId>/
        ├── manifest.json                       # RecordingManifest (store.py:31-32)
        ├── events.jsonl                        # 注入 JS 原始事件流 (store.py:34-35)
        ├── steps.json                          # 语义步骤 (store.py:37-38)
        ├── draft.skill.md / final.skill.md     # Skill 草稿/终稿 (store.py:40-43)
        ├── screenshots/  snapshots/  replay-reports/   # create 建三目录 (store.py:49-50)
        └── replay-reports/
            ├── replay_<YYYYmmdd_HHMMSS>.json   # 回放报告 (replay.py:651-653)
            └── failure_<stamp>_<step_id>/      # reason.txt / dom_snapshot.json / screenshot.png
```

- **权限约定**：`RecordingStore.ensure_base` 对 `record-replay/` 与 `recordings/` `chmod 0o700`，`events.jsonl` `chmod 0o600`（`src/octop_browser/record/store.py:20-26`、`:59`）；profile 目录 `chmod 0o700`（`src/octop_browser/cdp/launch_prep.py:154-156`）。
- **原子写约定**：`manifest.json` 用 `.json.tmp` + `replace()`（`src/octop_browser/record/store.py:67-76`）；其余文件为全量覆盖或追加写，见 [录制清单模型](../business/domain-models/recording-manifest.md)。
- **临时目录**：Linux 下 `XDG_RUNTIME_DIR` 指向 `/tmp/runtime-octop-browser-<uid>`，不可写 profile 重定位到 `/tmp/octop-browser-profiles-<uid>`（`src/octop_browser/cdp/launch_prep.py:56-60`、`:123-132`）；Chrome stderr 写入 `tempfile.TemporaryFile(prefix="octop-browser-chrome-")`（`src/octop_browser/cdp/launcher.py:554`），进程退出后回收。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与端口 / 协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| CLI / MCP 入向 | 本地进程 argv 或 MCP stdio；`MCP_PORT` 存在时 uvicorn SSE HTTP | `src/octop_browser/cli.py:631-649`、`src/octop_browser/mcp_server.py:482-530` | 无鉴权层，信任本地调用方；SSE 默认 `MCP_HOST=0.0.0.0`（`:499`），暴露需自行加网络边界 |
| Chrome CDP WebSocket | 出向 `ws://<cdp_host>:<cdp_port>/devtools/page/...` | `src/octop_browser/cdp/client.py:56-73`、`src/octop_browser/settings.py:139-146` | `max_size=cdp_max_message_size`（默认 32 MiB）；`cdp_timeout` 30s；绝不硬编码 localhost |
| Chrome HTTP 探测 | 出向 `http://<cdp_host>:<cdp_port>/json/version`、`/json`、`/json/new` | `src/octop_browser/cdp/launcher.py:369`、`:677`、`:695` | `ClientTimeout(total=2)` / `5` / `1`；无 TLS、无鉴权 |
| Chromium 子进程 | 本地 `subprocess.Popen([chrome, *flags, "about:blank"])` | `src/octop_browser/cdp/launcher.py:543`、`:566-578` | 固定 argv 列表，不用 `shell=True`；`start_new_session=True` 脱离短命 CLI（macOS headed 例外，`:575-576`） |
| 录制守护子进程 | 本地 `Popen([python, -m, octop_browser.record.daemon])` | `src/octop_browser/record/daemon.py:176-187` | `stdin/stdout/stderr=DEVNULL`；Unix domain socket 单行 JSON，无 TCP 端口 |
| Playwright / pip 子进程 | 出向 `playwright install chromium`、`install-deps`、`pip install` | `src/octop_browser/install.py:128-183`、`src/octop_browser/linux_deps.py:220-285` | `sudo -n --` 免交互；`pkill` 固定 argv `shell=False`（`src/octop_browser/cdp/launch_prep.py:195-201`） |
| Playwright CDN | 出向 HTTPS `cdn.playwright.dev` / `cdn.npmmirror.com` / `PLAYWRIGHT_DOWNLOAD_HOST` | `src/octop_browser/playwright_download.py:16-18`、`:46-80` | `Range: bytes=0-1023` 探测，超时 4s；无凭据 |
| 包管理器 | 出向本地 apt/dnf/yum/zypper/pacman/apk | `src/octop_browser/linux_deps.py:25`、`:160-169` | 仅 Linux；库步骤首胜即止，字体步骤 optional |
| 发布出向 | GitHub Actions → PyPI（OIDC / `PYPI_API_TOKEN`） | `.github/workflows/release.yml:57-72` | 令牌存 secrets，不进源码、不回显 |

## 4. 发布链路与运行期注意事项

- **发布触发**：`v*` tag 或 `workflow_dispatch`（`.github/workflows/release.yml:7-11`）；`build` job 先 `make install` + 装 Chromium + `make test` + `make build`（`:23-55`），再 `publish` → `github-release` → `sync-develop`（`:57-139`）。`GITHUB_TOKEN` 推的 tag 不自动级联，需显式 `gh workflow run`（`:125-139`）。
- **不可逆边界**：PyPI 发布不可撤销，仓库无回滚命令；`.wally/config.json` 的 `deploy.readiness: "pending"` 已记录该缺口，见 [认知边界声明](boundary.md)。
- **Skill 资产同步**：`skills/octop-browser/SKILL.md:1-138` 与中文版编码了安全用法（点选前先 `dom-tree`、用 ref 而非坐标、复用 profile）；公开动作 / env / 模式变更时必须同步两个 Skill 文件。
- **无 Playwright 运行时**：`pyproject.toml:24-31` 的依赖只有 `websockets` / `pydantic` / `aiohttp` / `mcp`；Playwright 仅在 `install-browser` 时作为下载器被引导（`src/octop_browser/install.py:20-41`），不是运行期驱动。

以上磁盘与进程契约 100% 取自当前工作树字面源码；排障信号见 [Runbook](runbook-and-observability.md)，修改前须按 `路径:行号` 回读核验。
