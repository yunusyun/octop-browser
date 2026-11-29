---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop_browser/settings.py, src/octop_browser/mode.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/launch_prep.py, src/octop_browser/record/settings.py, src/octop_browser/mcp_server.py, src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/linux_deps.py, pyproject.toml, Makefile]
symbols: [OctopSettings, settings, _env_path, _env_float, _env_int, _env_str, normalize_mode, has_desktop_environment, _env_tristate, _should_disable_sandbox, RecordReplaySettings, prepare_chrome_launch, build_download_candidates]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, operations/pitfalls-and-adr.md]
---

# 配置项、环境变量与动态开关全集

本仓配置全部来自进程环境变量与代码默认值，无数据库持久化配置、无 `.env` 加载器。`OctopSettings` 是唯一配置对象（`src/octop_browser/settings.py:109-185`），每个字段用 `default_factory` 在**每次实例化**时重读环境变量；模块级 `settings` 单例仅在导入时求值（`:183-185`）。

## 1. 配置覆盖优先级链

`BrowserSession.create(settings=显式对象)`（`src/octop_browser/session.py:226`）> `browser_tool(mode=...)` 显式参数（`src/octop_browser/tool_interface.py:95`）> 进程环境变量 `os.environ.get`（`src/octop_browser/settings.py:66-106`）> `OctopSettings` 字段默认值（`src/octop_browser/settings.py:128-180`）> 代码硬编码常量。解析入口为 `_env_path` / `_env_float` / `_env_int` / `_env_str`（`src/octop_browser/settings.py:66-106`）；三态开关另由 `_env_tristate`（`src/octop_browser/cdp/launcher.py:235-249`）解析。

## 2. 进程环境变量全集（100% 扫描 `getenv` / `environ`）

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `BROWSER_USE_PROFILES_DIR` | `Path` | `state_dir()/profiles`，即 `~/.octop-browser/profiles` | 否 | Chrome `--user-data-dir` 根目录；`ProfileManager` 端口表也落在此 | `src/octop_browser/settings.py:129-131`、`src/octop_browser/profile.py:116` |
| `BROWSER_USE_SCREENSHOTS_DIR` | `Path` | `state_dir()/screenshots` | 否 | `screenshot` 落盘目录；相对 `path` 在此解析 | `src/octop_browser/settings.py:134-137`、`src/octop_browser/actions/capture.py:51-59` |
| `BROWSER_USE_CDP_HOST` | `str` | `"localhost"` | 否 | 所有 CDP HTTP 探测主机；非回环时追加 `--remote-debugging-address`；禁止硬编码 localhost | `src/octop_browser/settings.py:140-142`、`src/octop_browser/cdp/launcher.py:219-220` |
| `BROWSER_USE_CDP_PORT_START` | `int` | `9222` | 否 | profile 端口分配起点，冲突时自增 | `src/octop_browser/settings.py:145`、`src/octop_browser/profile.py:158-160` |
| `BROWSER_USE_CHROME_BIN` | `str \| None` | 自动探测 | 否 | `find_chrome()` 最高优先级显式路径 | `src/octop_browser/settings.py:148`、`src/octop_browser/cdp/launcher.py:163-164` |
| `BROWSER_USE_CDP_TIMEOUT` | `float` | `30.0` | 否 | `CDPClient.send` 的 `asyncio.wait_for` 超时秒数 | `src/octop_browser/settings.py:151`、`src/octop_browser/cdp/client.py:48`、`:99` |
| `BROWSER_USE_LAUNCH_RETRIES` | `int` | `20` | 否 | `/json/version` 启动轮询次数 | `src/octop_browser/settings.py:154`、`src/octop_browser/cdp/launcher.py:367` |
| `BROWSER_USE_LAUNCH_DELAY` | `float` | `0.25` | 否 | 启动轮询间隔秒数 | `src/octop_browser/settings.py:157`、`src/octop_browser/cdp/launcher.py:368` |
| `BROWSER_USE_CDP_WS_URL` | `str \| None` | `None` | 否 | 非空则跳过 launcher 直连；同时禁止切页与本地终止 Chrome | `src/octop_browser/settings.py:160`、`src/octop_browser/session.py:55-57`、`:107-110` |
| `BROWSER_USE_IDLE_TIMEOUT_MINUTES` | `float` | `0.0`（关闭） | 否 | 空闲看门狗超时分钟；`<=0` 或直连 / 非本地 host 时不启动 | `src/octop_browser/settings.py:163`、`src/octop_browser/idle.py:137-139` |
| `BROWSER_USE_VIEWPORT_WIDTH` | `int` | `1440` | 否 | `Emulation.setDeviceMetricsOverride.width`，`max(...,1)` | `src/octop_browser/settings.py:166`、`src/octop_browser/session.py:83` |
| `BROWSER_USE_VIEWPORT_HEIGHT` | `int` | `900` | 否 | 同上 `height` | `src/octop_browser/settings.py:169`、`src/octop_browser/session.py:84` |
| `BROWSER_USE_CDP_MAX_MESSAGE_SIZE` | `int \| None` | `33554432`（32 MiB）；`0` → `None`（禁用上限） | 否 | `websockets.connect(max_size=...)`，防大截图 1009 | `src/octop_browser/settings.py:171-176`、`src/octop_browser/cdp/client.py:67-70` |
| `BROWSER_USE_MODE` | `BrowserMode` | `"auto"` | 否 | 经 `normalize_mode` 校验三态；非法值抛 `ValueError` | `src/octop_browser/settings.py:179`、`src/octop_browser/mode.py:26-40` |
| `BROWSER_USE_NO_SANDBOX` | `str`（三态） | 自动探测 | 否 | `1/true/yes/on` 强制 `--no-sandbox`；`0/false/no/off` 禁用自动探测；未设时 root 或内核不允许 user namespace 才加 | `src/octop_browser/cdp/launcher.py:302-309` |
| `BROWSER_USE_DISABLE_GPU` | `str`（三态） | 无头时为 `true` | 否 | `_env_tristate` 覆盖默认；决定 `--disable-gpu` | `src/octop_browser/cdp/launcher.py:235-266` |
| `BROWSER_USE_DISABLE_DEV_SHM_USAGE` | `str`（三态） | Linux 为 `true` | 否 | 决定 `--disable-dev-shm-usage` | `src/octop_browser/cdp/launcher.py:269-280` |
| `DISPLAY` | `str` | 无 | 否 | Linux 下 `has_desktop_environment()` 判据之一，影响 `auto` 是否有头 | `src/octop_browser/mode.py:52`、`:72` |
| `WAYLAND_DISPLAY` | `str` | 无 | 否 | 同上，第二个判据 | `src/octop_browser/mode.py:52`、`:73` |
| `PLAYWRIGHT_BROWSERS_PATH` | `str` | 平台默认缓存 | 否 | Playwright 下载 / 查找 Chromium 的根目录 | `src/octop_browser/cdp/launcher.py:95-98` |
| `LOCALAPPDATA` | `str` | 无 | 否 | Windows 下 Playwright 缓存与 Chrome 安装路径探测 | `src/octop_browser/cdp/launcher.py:102`、`:140` |
| `PROGRAMFILES` / `PROGRAMFILES(X86)` | `str` | 无 | 否 | Windows Chrome/Edge 安装路径拼接 | `src/octop_browser/cdp/launcher.py:138-139` |
| `USERNAME` / `USER` | `str` | `"default"` | 否 | 无 `getuid()` 的平台（Windows）用作临时目录稳定后缀 | `src/octop_browser/cdp/launch_prep.py:38-53` |
| `XDG_RUNTIME_DIR` | `str` | `/tmp/runtime-octop-browser-<uid>`（Linux） | 否 | 由 `ensure_xdg_runtime_dir` **写入** env 并同步 `os.environ`，非用户读取项 | `src/octop_browser/cdp/launch_prep.py:63-79`、`:217-218` |
| `BROWSER_RECORD_REPLAY_DIR` | `Path` | `state_dir()/record-replay` | 否 | 录制产物根目录（含 `recordings/` 与 `daemon.sock`） | `src/octop_browser/record/settings.py:24-29` |
| `BROWSER_RECORD_MAX_EVENT_BYTES` | `int` | `65536` | 否 | 单条注入事件字节上限，超限丢弃 | `src/octop_browser/record/settings.py:30-32`、`src/octop_browser/record/recorder.py:265` |
| `BROWSER_RECORD_MAX_EVENTS_PER_SECOND` | `int` | `100` | 否 | 每秒事件限流，超限丢弃 | `src/octop_browser/record/settings.py:33-35`、`src/octop_browser/record/recorder.py:232-238` |
| `MCP_PORT` | `int` | 未设（走 stdio） | 否 | 设了才启动 uvicorn SSE HTTP 服务 | `src/octop_browser/mcp_server.py:491-498` |
| `MCP_HOST` | `str` | `"0.0.0.0"` | 否 | SSE 服务绑定地址，仅 `MCP_PORT` 存在时生效 | `src/octop_browser/mcp_server.py:499` |
| `OCTOP_SKIP_PLAYWRIGHT_PIP` | `str`（三态） | 未设 | 否 | 为真时跳过 `pip install playwright` 引导 | `src/octop_browser/install.py:76`、`:123-125` |
| `HARNESS_SKIP_PLAYWRIGHT_PIP` | `str`（三态） | 未设 | 否 | 上一项的旧名，仍兼容读取 | `src/octop_browser/install.py:78`、`:124` |
| `OCTOP_MULTI_PIP_BOOTSTRAP` | `str`（三态） | 未设 | 否 | 为真时尝试 `uv` 与 `python -m pip` 两条引导命令 | `src/octop_browser/install.py:145-149` |
| `HARNESS_MULTI_PIP_BOOTSTRAP` | `str`（三态） | 未设 | 否 | 上一项的旧名 | `src/octop_browser/install.py:146-147` |
| `PLAYWRIGHT_DOWNLOAD_HOST` | `str` | 无（回退官方 CDN） | 否 | CDN 竞速 `custom` 候选；官方别名会自动去重 | `src/octop_browser/playwright_download.py:18`、`:51` |
| `PYPI_TOKEN` / `PYPI_REPO` | `str` | `""` / `pypi` | 发布时必填令牌 | Makefile `publish` 目标读取；`PYPI_REPO=testpypi` 切测试源 | `Makefile:20-21`、`:88-101` |

**由本仓注入子进程、非用户配置项**：`NO_COLOR=1` / `FORCE_COLOR=0` / `NODE_DISABLE_COLORS=1`（`src/octop_browser/playwright_download.py:158-162`）、`DEBIAN_FRONTEND=noninteractive`（`src/octop_browser/linux_deps.py:256`、`:277`）、`BROWSER_USE_PROFILES_DIR=<profile.data_dir.parent>`（`src/octop_browser/cdp/launch_prep.py:216`）。

**硬编码常量（非环境变量，禁止按配置猜测）**：`PLAYWRIGHT_CDN_OFFICIAL = "https://cdn.playwright.dev"`、`PLAYWRIGHT_CDN_MIRROR = "https://cdn.npmmirror.com/binaries/playwright"`（`src/octop_browser/playwright_download.py:16-17`），以及 `_OFFICIAL_HOST_ALIASES` 去重集合（`:21-27`）；它们是 CDN 候选的默认值，只能通过 `PLAYWRIGHT_DOWNLOAD_HOST` 追加自定义源，不能改写为环境变量。

## 3. 动态运行时 / 单实例策略开关表

| 所属配置域 | 配置键 | 类型 | 默认值 | 允许取值范围 | 生效时机与副作用 | 读写校验锚点（`路径:行号`） |
|---|---|---|---|---|---|---|
| `OctopSettings` | `browser_mode` | `BrowserMode` | `auto` | `auto` / `headed` / `headless` | `BrowserSession.create` 决议 `--headless=new` | `src/octop_browser/settings.py:178-180`、`src/octop_browser/session.py:229-235` |
| `OctopSettings` | `cdp_ws_url` | `str \| None` | `None` | 任意 WebSocket URL | 非空时跳过 launcher、禁切页、禁本地终止 | `src/octop_browser/settings.py:159-161`、`src/octop_browser/session.py:55-57` |
| `OctopSettings` | `cdp_max_message_size` | `int \| None` | `33554432` | `0` 或正整数 | `0` 转 `None` 禁用帧上限 | `src/octop_browser/settings.py:171-176` |
| `PrivacySettings` | `input_policy` / `url_query_policy` / `screenshot_policy` | `str` | `mask-sensitive` / `mask-sensitive` / `off` | 见 [领域模型总览](../business/domain-models/index.md) | 录制期间脱敏，写入 manifest | `src/octop_browser/record/models.py:14-17` |
| `RecordReplaySettings` | `base_dir` / `max_event_bytes` / `max_events_per_second` | `Path` / `int` / `int` | 见第 2 节 | 见第 2 节 | 录制目录与限流，实例化时读取 | `src/octop_browser/record/settings.py:22-38` |
| MCP 传输 | `MCP_PORT` 存在与否 | `bool` 语义 | stdio | stdio / SSE HTTP | 仅 `_main()` 启动时判定一次 | `src/octop_browser/mcp_server.py:491-530` |
| 构建 / 质量 | `ruff.line-length` / `mypy.strict` / `pytest.asyncio_mode` | 静态 | `88` / `true` / `auto` | — | `make lint` / `typecheck` / `test` | `pyproject.toml:55-59`、`:73-83` |
| 依赖上界 | `mcp>=1.9,<3` / `hatchling>=1.25,<1.33` | 静态 | — | — | 保住低层 `list_tools`/`call_tool` 装饰器与 Core Metadata 2.4 | `pyproject.toml:5`、`:28-31` |

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址 / 模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 源码锚点 |
|---|---|---|---|---|
| Chrome CDP | `BROWSER_USE_CDP_HOST` + profile 端口，或 `BROWSER_USE_CDP_WS_URL` | 无凭据；不硬编码 localhost | 本地拉起 / 回退 Playwright 缓存 | `src/octop_browser/settings.py:139-160`、`src/octop_browser/cdp/launcher.py:517-523` |
| Playwright CDN | `PLAYWRIGHT_DOWNLOAD_HOST` > npmmirror > 官方 CDN | 无凭据；`Range` 探测只读 1 KiB | 全失败回落目录顺序 | `src/octop_browser/playwright_download.py:46-80` |
| 系统包管理器 | `detect_package_manager()` 探测 `apt-get`/`dnf`/`yum`/`zypper`/`pacman`/`apk` | `sudo -n --` 免交互，不回显密码 | 非 Linux 直接跳过；失败仍继续校验 | `src/octop_browser/linux_deps.py:25`、`:182-206` |
| PyPI 发布 | `PYPI_REPO` + `PYPI_TOKEN`（或 `secrets.PYPI_API_TOKEN`） | 令牌不进源码、不回显；Makefile 用 `read -r` 交互读取 | 无令牌中止发布 | `Makefile:20-21`、`:88-101`、`.github/workflows/release.yml:70-72` |
| 录制敏感值 | `--input key=value` / `--privacy` | `{{sensitive_value}}` / `***` 脱敏，明文不落盘 | `mask-sensitive` 默认 | `src/octop_browser/record/privacy.py:11-81`、`src/octop_browser/cli.py:361-365` |

## 5. 源码锚点对账（source_paths 逐项落地）

| 源码文件 | 本页引用的符号 / 行号 |
|---|---|
| `src/octop_browser/settings.py` | `_env_*`（`:66-106`）、`OctopSettings`（`:109-180`）、`settings`（`:185`） |
| `src/octop_browser/mode.py` | `normalize_mode`（`:26-40`）、`has_desktop_environment`（`:43-52`） |
| `src/octop_browser/cdp/launcher.py` | `_env_tristate`（`:235-249`）、三个 `_should_*`（`:252-309`）、`PLAYWRIGHT_BROWSERS_PATH`（`:95-98`） |
| `src/octop_browser/cdp/launch_prep.py` | `_temp_scope_token`（`:38-53`）、`ensure_xdg_runtime_dir`（`:63-79`）、`prepare_chrome_launch`（`:207-228`） |
| `src/octop_browser/record/settings.py` | `RecordReplaySettings`（`:22-38`） |
| `src/octop_browser/mcp_server.py` | `_main` 的 `MCP_PORT` / `MCP_HOST`（`:491-499`） |
| `src/octop_browser/install.py` | `_SKIP_PIP_ENV`（`:76-78`）、`_skip_pip_bootstrap`（`:123-125`）、`_multi_pip_bootstrap_enabled`（`:145-149`） |
| `src/octop_browser/playwright_download.py` | `DOWNLOAD_HOST_ENV`（`:18`）、`build_download_candidates`（`:46-80`）、`plain_cli_env`（`:151-162`） |
| `src/octop_browser/linux_deps.py` | `_MANAGERS`（`:25`）、`with_privileges`（`:190-206`）、`DEBIAN_FRONTEND`（`:256`、`:277`） |
| `pyproject.toml` | `dependencies`（`:24-31`）、ruff / mypy / pytest（`:55-83`） |
| `Makefile` | `PYPI_REPO` / `PYPI_TOKEN`（`:20-21`）、`publish`（`:81-102`） |

单测隔离约定见 [构建与单测映射](../operations/dev-and-test.md)；以上变量 100% 取自当前工作树 `os.environ` 字面扫描，未出现的配置键绝不推测，修改前须按 `路径:行号` 回读核验。
