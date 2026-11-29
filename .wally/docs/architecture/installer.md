---
kind: component
scope: installer
status: draft
origin: generated
source_paths: [src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/linux_deps.py, src/octop_browser/cdp/launcher.py]
symbols: [ensure_chromium, install_chromium_stream, verify_chromium, chromium_executable, InstallEvent, build_download_candidates, race_download_sources, env_for_candidate, build_install_steps, detect_package_manager, manual_hint, _find_playwright_chromium]
upstream: [architecture/ui-and-cli.md, contracts/configuration.md]
downstream: [integrations/downstream/playwright-installer.md, business/wf-05-install-and-selfheal.md]
---

# Chromium 安装与依赖自愈组件（Subprocess Orchestrator）

本组件是纯子进程编排器：一次性引导 `playwright` 包、竞速 CDN 下载 Chromium、按发行版装系统库与 CJK 字体，最终以 `chrome --version` 作为唯一成功门禁。Playwright **不是运行时依赖**（`pyproject.toml:24-31` 未列入），仅作下载器；安装位置与 `src/octop_browser/cdp/launcher.py` 的 Playwright 缓存回退查找是同一套路径约定。

## 1. 安装流水线任务全集（Job Registry）

| 任务标识（Kind） | 触发源 | 间隔 / 超时阈值（配置键） | 执行主函数（`路径:行号`） | 最终状态 / 产物落点 |
|---|---|---|---|---|
| `pip-bootstrap` | `ensure_chromium` / `install_chromium_stream` 检测 `find_spec("playwright")` 为空 | `OCTOP_SKIP_PLAYWRIGHT_PIP=1` 时跳过；`OCTOP_MULTI_PIP_BOOTSTRAP=1` 时尝试多条候选命令 | `_run_pip_install`（`src/octop_browser/install.py:152-175`）、`_pip_install_candidates`（`:128-138`） | `playwright` 包可导入 |
| `cdn-race` | 下载前并行探测 3 个候选源 | `_PROBE_TIMEOUT_S = 4.0`（`src/octop_browser/playwright_download.py:20`） | `race_download_sources`（`:108-148`）、`probe_source`（`:83-105`） | 按 TTFB 升序返回候选列表；全失败则回落目录顺序（`:138-140`） |
| `chromium-download` | 竞速结果逐个尝试 | 无超时，子进程 returncode 判定 | `_playwright_install_cmd()` = `[python, -m, playwright, install, chromium]`（`src/octop_browser/install.py:178-179`） | Playwright 缓存中的 Chromium 二进制 |
| `system-deps` | 仅 Linux | 非 root 时 `sudo -n --` 免交互（`src/octop_browser/linux_deps.py:190-206`） | `build_install_steps` / `_run_install_deps`（`src/octop_browser/install.py:186-222`、`src/octop_browser/linux_deps.py:220-248`） | 共享库 + 可选 CJK 字体；字体失败不回滚库安装 |
| `verify` | 流水线末步 | `subprocess.run([exe, "--version"], timeout=10)`（`src/octop_browser/install.py:241-246`） | `verify_chromium`（`:230-272`） | `(ok, message)`；缺库时精确报 `.so` 行与 `manual_hint()` |
| `profile-selfheal` | `launch_or_attach` 启动 Chrome 前 | `pkill` 超时 5s（`src/octop_browser/cdp/launch_prep.py:195-201`） | `prepare_chrome_launch`（`src/octop_browser/cdp/launch_prep.py:207-228`）、`recover_profile`（`:231-251`） | 可写 user-data-dir + 已清 `SingletonLock` |

## 2. 执行流与并发控制调用树

```text
ensure_chromium(quiet=True) -> src/octop_browser/install.py:280-369
  ├─ [fast path] chromium_executable() 非空且 verify_chromium() 成功 -> 直接 True (:294-300)
  ├─ [broken path] 二进制存在但校验失败 -> _run_install_deps -> 再校验，仍失败返回 False (:301-313)
  ├─ [1. pip] _playwright_available() (find_spec + invalidate_caches) (:108-120)
  │    ├─ _skip_pip_bootstrap() 命中 OCTOP_SKIP_PLAYWRIGHT_PIP -> 报手工安装并返回 False (:317-325)
  │    └─ _run_pip_install：uv pip install --python sys.executable 优先，退 pip (:128-175)
  ├─ [2. race] build_download_candidates() (playwright_download.py:46-80)
  │    ├─ custom = PLAYWRIGHT_DOWNLOAD_HOST（非官方别名才加）
  │    ├─ npmmirror = https://cdn.npmmirror.com/binaries/playwright
  │    └─ official = https://cdn.playwright.dev
  ├─ [3. download] 逐个 cand 执行 _playwright_install_cmd()，env_for_candidate 注入 PLAYWRIGHT_DOWNLOAD_HOST (:332-358)
  ├─ [4. deps] _run_install_deps：Linux 才执行，按 build_install_steps 顺序 (:186-222, :360-361)
  └─ [5. verify] verify_chromium() -> 失败打印精确诊断 (:364-369)

install_chromium_stream() -> src/octop_browser/install.py:486-620
  ├─ 同上五步，但每步经 _stream_subprocess 逐行 yield {"log": ...} (:377-420)
  ├─ 仅最终步骤 yield {"done": True, "success": bool, "error": ...} (:615-620)
  └─ is_disconnected 回调为真时 proc.kill() 提前中止 (:401-407)
```

## 3. CDN 候选与包管理器矩阵

| 候选 / 管理器 | 精确值 | 判定与优先级 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| `custom` | `PLAYWRIGHT_DOWNLOAD_HOST` 环境变量 | 最高优先；值属于官方别名集合时不重复加入 | `src/octop_browser/playwright_download.py:18`、`:21-27`、`:51-60` |
| `npmmirror` | `https://cdn.npmmirror.com/binaries/playwright` | 次优先，国内镜像 | `src/octop_browser/playwright_download.py:17`、`:62-71` |
| `official` | `https://cdn.playwright.dev` | 兜底，`host=""` 表示不覆盖环境变量 | `src/octop_browser/playwright_download.py:16`、`:73-79` |
| `_MANAGERS` 探测顺序 | `apt-get` → `dnf` → `yum` → `zypper` → `pacman` → `apk` | `shutil.which` 首个命中 | `src/octop_browser/linux_deps.py:25`、`:182-187` |
| apt/Debian 路径 | `playwright install-deps` 优先，再原生 `apt-get install -y`（带 `DEBIAN_FRONTEND=noninteractive`） | `build_install_steps` 在 `manager in (None, "apt-get")` 时加入 Playwright 步骤 | `src/octop_browser/linux_deps.py:236-248`、`:251-260` |
| RPM/其他路径 | 跳过 Playwright 步骤，直接用原生前缀 + `_PACKAGES[manager]` | 库步骤首胜即跳过后续库步骤，字体步骤 `optional=True` | `src/octop_browser/linux_deps.py:160-169`、`:220-248`、`:263-285` |
| 缓存路径解析 | `$PLAYWRIGHT_BROWSERS_PATH` 或平台默认缓存，取 `chromium-<rev>` 最大修订号 | 与 `src/octop_browser/install.py` 下载位置一致 | `src/octop_browser/cdp/launcher.py:84-123` |

## 4. 流式安装事件契约（InstallEvent）

| 事件字典键 | 类型 | 产出位置（`路径:行号`） | 触发条件 | 消费方 |
|---|---|---|---|---|
| `log` | `str` | `src/octop_browser/install.py:81-92`、`:411-412` | 子进程每行 stdout/stderr，或阶段性提示 | MCP `_handle_install_browser` 聚合（`src/octop_browser/mcp_server.py:372-388`） |
| `done` | `bool` | `src/octop_browser/install.py:415`、`:395`、`:517` | 子进程结束或流水线终结 | 同上，`if event.get("done")` 判定终态 |
| `success` | `bool` | `src/octop_browser/install.py:415`、`:617`、`:620` | `returncode == 0` 或 `verify_chromium` 通过 | 汇总行 `OK` / `FAILED: <error>`（`src/octop_browser/mcp_server.py:386-388`） |
| `error` | `str` | `src/octop_browser/install.py:394-395`、`:543-544`、`:619` | 调用失败、跳过 pip 引导、校验失败 | CLI `install-browser --quiet` 与 MCP 文本回显 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改缓存路径**：`_find_playwright_chromium`（`src/octop_browser/cdp/launcher.py:84-123`）与 `chromium_executable`（`src/octop_browser/install.py:94-100`）是同一查找的薄封装；新增平台布局必须改 `_playwright_exe_candidates`（`src/octop_browser/cdp/launcher.py:51-81`）并跑 `pytest tests/unit/test_install.py -q`。
- **改 CDN 源**：`build_download_candidates`（`src/octop_browser/playwright_download.py:46-80`）→ `env_for_candidate`（`:165-172`）→ [下游契约](../integrations/downstream/playwright-installer.md) → `pytest tests/unit/test_playwright_download.py -q`。
- **改系统依赖包表**：`_PACKAGES` / `_FONT_PACKAGES` / `_INSTALL_PREFIX`（`src/octop_browser/linux_deps.py:28-169`）与 `manual_hint`（`:209-217`）联动，跑 `pytest tests/unit/test_linux_deps.py tests/unit/test_install.py -q`。
- **改环境变量开关**：`_SKIP_PIP_ENV` / `_SKIP_PIP_ENV_LEGACY` / `_MULTI_PIP`（`src/octop_browser/install.py:76-78`、`:123-149`）须同步 [配置手册](../contracts/configuration.md) 与 [错误码字典](../contracts/error-codes.md) 的 `OCTOP_SKIP_PLAYWRIGHT_PIP` 失败字面量。
- **改事件键**：`InstallEvent`（`src/octop_browser/install.py:81-92`）与 MCP 消费端（`src/octop_browser/mcp_server.py:377-388`）必须同步；`done` 事件只在终步产生，中途多 emit 会令调用方提前收尾。

以上锚点均取自当前工作树字面源码；完整出向字典与子进程入参见 [`playwright-installer.md`](../integrations/downstream/playwright-installer.md)，修改前须回读核验。
