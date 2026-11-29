---
kind: downstream-contract
scope: playwright-installer
status: draft
origin: generated
source_paths: [src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/linux_deps.py, src/octop_browser/cdp/launcher.py]
symbols: [ensure_chromium, install_chromium_stream, verify_chromium, build_download_candidates, race_download_sources, probe_source, env_for_candidate, plain_cli_env, build_install_steps, with_privileges, manual_hint, _find_playwright_chromium]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Playwright 安装器与系统包管理器

本下游不是常驻服务，而是「本地子进程 + CDN HTTP 探测 + 宿主包管理器」的组合边界：`src/octop_browser/install.py` 组装 argv 与 env 字典、竞速探测源、解析子进程输出并以 `chrome --version` 作最终门禁。`playwright` 仅作下载器，不是运行时依赖（`pyproject.toml:24-31`）。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_browser/install.py`（流水线）、`src/octop_browser/playwright_download.py`（CDN 竞速）、`src/octop_browser/linux_deps.py`（包管理器矩阵） | 子进程 argv / env 字典组装与返回解包层 |
| 底层传输基类 | `subprocess.run` / `asyncio.create_subprocess_exec`、`urllib.request.urlopen` | `src/octop_browser/install.py:159-164`、`:385-390`、`src/octop_browser/playwright_download.py:86-105` |
| 端点与超时配置键 | CDN 候选 `PLAYWRIGHT_DOWNLOAD_HOST`；探测超时 `_PROBE_TIMEOUT_S=4.0`；`--version` 10s；`pkill` 5s | `src/octop_browser/playwright_download.py:18-20`、`src/octop_browser/install.py:245`、`src/octop_browser/linux_deps.py:199` |
| 公共请求信封格式 | 子进程 `argv: list[str]` + `env: dict[str,str]`（由 `plain_cli_env` 注入 `NO_COLOR` / `FORCE_COLOR` / `NODE_DISABLE_COLORS`） | `src/octop_browser/install.py:338-345`、`src/octop_browser/playwright_download.py:151-172` |
| 下游成功判定条件 | 子进程 `returncode == 0`；最终 `chrome --version` returncode 0；HTTP 探测 `status < 500` 且有响应体 | `src/octop_browser/install.py:168`、`:252-254`、`src/octop_browser/playwright_download.py:92-96` |
| 缓存路径契约 | 下载到 `$PLAYWRIGHT_BROWSERS_PATH` 或平台默认 `ms-playwright` 缓存；查找时取 `chromium-<rev>` 最大修订号 | `src/octop_browser/cdp/launcher.py:84-123` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `ensure_chromium` | CLI `main` 的 `install-browser` 分支 | [`wf-05`](../../business/wf-05-install-and-selfheal.md) | `src/octop_browser/cli.py:637-643` |
| `install_chromium_stream` | MCP `_handle_install_browser` | [`wf-05`](../../business/wf-05-install-and-selfheal.md) | `src/octop_browser/mcp_server.py:377` |
| `chromium_executable` / `verify_chromium` | 包根导出 `src/octop_browser/__init__.py:15-28`、`ensure_chromium` 快速路径 | [`wf-05`](../../business/wf-05-install-and-selfheal.md) | `src/octop_browser/install.py:100`、`:294-300`、`:364` |
| `build_download_candidates` / `race_download_sources` | `ensure_chromium` 与 `install_chromium_stream` | [`wf-05`](../../business/wf-05-install-and-selfheal.md) | `src/octop_browser/install.py:332`、`:575-577` |
| `build_install_steps` / `_run_install_deps` | `ensure_chromium` 与 `_stream_install_deps` | [`wf-05`](../../business/wf-05-install-and-selfheal.md) | `src/octop_browser/install.py:202`、`:361`、`:439` |
| `_find_playwright_chromium` | `find_chrome()` 的最后回退 | [`wf-01`](../../business/wf-01-session-bootstrap.md) | `src/octop_browser/cdp/launcher.py:187` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令 / 端点 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_pip_install_candidates() -> list[list[str]]` | `uv pip install playwright --python <exe>` 或 `python -m pip install playwright` | 写 | `OCTOP_MULTI_PIP_BOOTSTRAP=1` 才尝试第二条；否则仅首条 | `src/octop_browser/install.py:128-138`、`:152-175` |
| 2 | `probe_source(url, timeout_s=4.0) -> float` | `GET <host>/` + `Range: bytes=0-1023` | 读 | 3 个候选并行探测，失败者剔除 | `src/octop_browser/playwright_download.py:83-105`、`:108-148` |
| 3 | `_playwright_install_cmd() -> list[str]` | `[python, -m, playwright, install, chromium]` | 写 | 按竞速胜者逐个尝试，`returncode==0` 即停 | `src/octop_browser/install.py:178-179`、`:332-358` |
| 4 | `_playwright_install_deps_cmd() -> list[str]` | `[python, -m, playwright, install-deps, chromium]` | 写 | 仅 apt/Debian 或未知管理器时加入 | `src/octop_browser/install.py:182-183`、`src/octop_browser/linux_deps.py:236-244` |
| 5 | `_native_batch_step(manager) -> InstallStep` | `<prefix> + _PACKAGES[manager]`（apt 另加 `env DEBIAN_FRONTEND=noninteractive`） | 写 | 库步骤首胜即跳过后续库步骤 | `src/octop_browser/linux_deps.py:251-260` |
| 6 | `_font_steps(manager) -> list[InstallStep]` | 逐个 `prefix + pkg`，`optional=True` | 写 | 每个字体包独立，缺失不回滚 | `src/octop_browser/linux_deps.py:263-285` |
| 7 | `verify_chromium() -> tuple[bool,str]` | `[exe, "--version"]` | 读 | `timeout=10`；`returncode=127` 或 stderr 含 `shared libraries` 时给缺库诊断 | `src/octop_browser/install.py:230-272` |
| 8 | `pkill_chrome_profile(profile_dir) -> bool` | `pkill -9 -f user-data-dir=<dir>` | 写 | `timeout=5`；非 POSIX 返回 `False` | `src/octop_browser/cdp/launch_prep.py:189-204` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 CDN 候选与探测（`src/octop_browser/playwright_download.py:46-148`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{"probe_url": "https://cdn.npmmirror.com/binaries/playwright/", "headers": {"Range": "bytes=0-1023"}, "method": "GET"}
```

| 下游字典键 / 字段 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `DownloadCandidate.kind` | `str` | 必填 | `custom` / `npmmirror` / `official` | 由环境变量与常量生成 | `:30-37`、`:53-79` |
| `DownloadCandidate.host` | `str` | 必填 | 官方为 `""` | `PLAYWRIGHT_DOWNLOAD_HOST` 经 `_normalize_host` 去尾斜杠 | `:42-44`、`:51` |
| `DownloadCandidate.probe_url` | `str` | 必填 | `f"{host}/"` 或官方常量 | 用于 `probe_source` | `:57`、`:68`、`:77` |
| `Request.headers["Range"]` | `str` | 必填 | `"bytes=0-1023"` | 只读 1 KiB 测 TTFB | `:87-90` |
| `env[PLAYWRIGHT_DOWNLOAD_HOST]` | `str` | 条件 | 官方候选时 `env.pop` 该键 | `env_for_candidate` 按 `cand.host` 注入或移除 | `:165-172` |
| `env[NO_COLOR]` / `env[FORCE_COLOR]` / `env[NODE_DISABLE_COLORS]` | `str` | 必填 | `"1"` / `"0"` / `"1"` | `plain_cli_env` 抑制 Node 安装器 ANSI 输出 | `:151-162` |

#### B. 下游返回与解包规则表

| 返回键 / 条件 | 本仓提取规则 | 回填目标 | 解包行号 |
|---|---|---|---|
| HTTP `status >= 500` | 抛 `OSError(f"HTTP {status}")`，该候选被剔除 | `race_download_sources` 的 ranked 列表 | `:94-96`、`:127-136` |
| `HTTPError.code >= 500` | 重新抛出；`<500` 读取 16 字节后忽略 | 同上 | `:97-104` |
| `ttfb` (`float`) | `time.monotonic() - started`；`<0` 丢弃；升序排序取首位为 winner | `ordered` 候选列表 | `:105`、`:134-148` |
| 全部探测失败 | 返回原始候选顺序，仍尝试完整下载 | `ordered` 兜底 | `:138-140` |

#### C. 下游错误码拦截与翻译

| 下游条件 | 本仓转换 | 代码行号 |
|---|---|---|
| 网络异常 / 5xx | `logger.info("Playwright CDN probe failed (%s): %s", ...)`，候选不进入 ranked | `:131-133` |
| 全失败 | `logger.info("Playwright CDN probes all failed; falling back to catalog order")` | `:139` |
| 下载子进程 `returncode != 0` | `logger.warning("Playwright download via %s failed (rc=%s)")` 后尝试下一候选 | `src/octop_browser/install.py:352-356` |
| 所有候选失败 | `ensure_chromium` 返回 `False`；stream 发 `{"done": True, "success": False, "error": last_error}` | `src/octop_browser/install.py:357-358`、`:600-602` |

### 4.2 系统依赖与字体步骤（`src/octop_browser/linux_deps.py:220-285`）

#### A. 发往下游的组装字典表

| 管理器 | `InstallStep.cmd` 精确 argv 结构 | 条件与固定值 | 组装行号 |
|---|---|---|---|
| `apt-get` | `["env","DEBIAN_FRONTEND=noninteractive","apt-get","install","-y", *16 个库名]` 或 Playwright `install-deps` 命令 | `manager in (None,"apt-get")` 时先加 Playwright 步骤；字体为 `fonts-noto-cjk` | `:29-46`、`:161`、`:239-244`、`:255-257` |
| `dnf` / `yum` | `["dnf"|"yum","install","-y", *16 个库名]`；字体三选一逐个 | 跳过 Playwright 步骤 | `:47-82`、`:164-165`、`:145-154` |
| `zypper` | `["zypper","--non-interactive","install","-y", *16 个库名]`；字体 `noto-sans-cjk-fonts` | — | `:83-100`、`:166`、`:155` |
| `pacman` | `["pacman","-S","--noconfirm","--needed", *16 个库名]`；字体 `noto-fonts-cjk` | — | `:101-118`、`:167`、`:156` |
| `apk` | `["apk","add","--no-cache", *16 个库名]`；字体 `font-noto-cjk` | — | `:119-137`、`:168`、`:157` |
| 非 root | `["sudo","-n","--", *cmd]` | `with_privileges` 在 `geteuid()!=0` 且 `sudo` 存在时前置 | `:190-206` |
| `InstallStep` 结构 | `label` / `cmd` / `env` / `optional` | 字体步骤 `optional=True`，库步骤 `False` | `:172-179` |

#### B. 返回与解包规则表

| 返回 / 条件 | 本仓提取规则 | 回填目标 | 解包行号 |
|---|---|---|---|
| 子进程 `returncode == 0` | `libs_ok=True`（库）或 `fonts_ok=True`（字体） | `build_install_steps` 后续步骤跳过判定 | `src/octop_browser/install.py:217-221` |
| 全部库步骤失败 | `_run_install_deps` 返回 `False`，但流水线仍继续到 `verify_chromium` | 精确缺库诊断 | `src/octop_browser/install.py:186-222`、`:360-364` |
| `manual_hint()` | 取 `_PACKAGES[mgr][:6]` 拼 `sudo <prefix> <libs> ...` | 失败提示文本 | `src/octop_browser/linux_deps.py:209-217` |
| `verify_chromium` returncode 127 | 扫 stderr 首个含 `.so` 的行作为 `lib_hint` | `(False, "Chromium binary exists but cannot start (missing system library<hint>). <manual_hint>")` | `src/octop_browser/install.py:256-267` |

### 4.3 流式安装事件（`src/octop_browser/install.py:377-420`、`:486-620`）

#### A. 事件字典（Outbound to MCP / SSE 消费方）

| 事件键 | 类型 | 必填条件 | 值来源 | 组装行号 |
|---|---|---|---|---|
| `log` | `str` | 每行子进程输出 | `line.decode("utf-8", errors="replace").rstrip("\n")` | `:411-412` |
| `done` | `bool` | 子进程结束或流水线终结 | 固定 `True` | `:415`、`:395`、`:517` |
| `success` | `bool` | 与 `done` 同出 | `returncode == 0` 或 `verify_chromium` 通过 | `:415`、`:617`、`:620` |
| `error` | `str` | 失败时可选 | `str(exc)` / 诊断消息 / `last_error` | `:394-395`、`:543-544`、`:619` |

#### B. 消费端解包

| 消费方 | 提取规则 | 回填目标 | 解包行号 |
|---|---|---|---|
| MCP `_handle_install_browser` | `if "log" in event` 收集；`if event.get("done")` 取 `success` / `error` | `TextContent(text=f"{summary}\n\n{body}")`，`summary` 为 `OK` 或 `FAILED: <error>` | `src/octop_browser/mcp_server.py:377-388` |
| CLI `install-browser` | 不用事件流，直接 `ensure_chromium(quiet=args.quiet)` 布尔 | 退出码 0/1 | `src/octop_browser/cli.py:637-643` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给安装步骤新增入参**：改 `_pip_install_candidates` / `_playwright_install_cmd` / `_playwright_install_deps_cmd`（`src/octop_browser/install.py:128-183`）→ 核对第 2 节全部上游调用点 → 更新 [`topology-and-mapping.md`](../topology-and-mapping.md) → 更新 `tests/unit/test_install.py` 与 `tests/unit/test_playwright_download.py` 的 mock → 执行 `pytest tests/unit/test_install.py tests/unit/test_linux_deps.py tests/unit/test_playwright_download.py -q`。
- **改缓存路径布局**：`_playwright_exe_candidates`（`src/octop_browser/cdp/launcher.py:51-81`）与 `_find_playwright_chromium`（`:84-123`）必须与 Playwright 实际目录名同步；新增 `chrome-<platform>` 布局时旧路径保留作历史兼容，见 [高危雷区](../../operations/pitfalls-and-adr.md)。
- **特殊协议陷阱**：`PLAYWRIGHT_DOWNLOAD_HOST` 指向官方别名集合时会去重（`src/octop_browser/playwright_download.py:21-27`）；字体步骤故意不用 dnf 的 `--skip-unavailable`（`src/octop_browser/linux_deps.py:269-271`）；`sudo -n` 永不交互以免 SSE 安装器挂起（`:190-206`）；`NO_COLOR` 三键缺一会让 Node 安装器输出带 ANSI 的 zip 名，污染日志行。
- **最终门禁不可跳过**：任何步骤失败都不构成「安装成功」，必须落到 `verify_chromium`（`src/octop_browser/install.py:364`）；改动流水线时不得把中间 `returncode==0` 当作成功对外上报。

以上 argv、env 与事件键 100% 取自当前工作树字面源码；CDN 服务端与宿主包管理器内部实现不在本仓，见 [认知边界声明](../../operations/boundary.md)，修改前须回读核验。
