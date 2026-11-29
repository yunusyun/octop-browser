---
kind: workflow
scope: WF-05
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/linux_deps.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/launch_prep.py]
symbols: [main, ensure_chromium, install_chromium_stream, verify_chromium, race_download_sources, build_install_steps, prepare_chrome_launch, recover_profile, _build_flags, launch_or_attach]
upstream: [business/index.md, contracts/api/cli.md]
downstream: [integrations/downstream/playwright-installer.md, architecture/installer.md, operations/pitfalls-and-adr.md]
---

# `WF-05` · Chromium 安装与启动自愈

触发条件：`install-browser`（CLI）、`install_browser`（MCP）或首次动作发现 Chrome 不可用。子进程编排 + 启动前文件自愈；最终产物是可执行且通过 `--version` 校验的 Chromium 二进制，以及一个可写、无残留锁的 profile 目录。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: octop-browser install-browser --quiet -> src/octop_browser/cli.py:637-643
  ├─ [fast path] chromium_executable() 非空 -> 打印路径退出 0 (:638-641)
  └─ ensure_chromium(quiet=args.quiet) -> src/octop_browser/install.py:280-369
       ├─ [已有但损坏] verify_chromium 失败 -> _run_install_deps -> 再校验，仍失败返回 False (:301-313)
       ├─ [1. pip] _playwright_available() (find_spec + invalidate_caches) (:108-120)
       │    ├─ _skip_pip_bootstrap() 命中 OCTOP_SKIP_PLAYWRIGHT_PIP -> 报手工安装返回 False (:317-325)
       │    └─ _run_pip_install：uv pip install --python sys.executable 优先 (:128-175)
       ├─ [2. CDN 竞速] build_download_candidates (playwright_download.py:46-80)
       │    └─ race_download_sources：ThreadPoolExecutor(max_workers<=3) 并行 probe_source (:108-148)
       ├─ [3. 下载] 逐个 cand 执行 _playwright_install_cmd，env_for_candidate 注入 PLAYWRIGHT_DOWNLOAD_HOST (:332-358)
       ├─ [4. 系统依赖] _run_install_deps：Linux 才执行 build_install_steps 顺序 (:186-222, :360-361)
       │    ├─ apt/Debian：先 playwright install-deps，再原生 apt 兜底 (linux_deps.py:236-248)
       │    └─ RPM/其他：跳过 Playwright，直接原生管理器 + 可选 CJK 字体 (:263-285)
       └─ [5. 校验] verify_chromium -> [exe, "--version"]，timeout=10 (:230-272, :364)

[启动自愈，随 WF-01 触发] launch_or_attach -> src/octop_browser/cdp/launcher.py:497-615
  ├─ prepare_chrome_launch(profile) -> src/octop_browser/cdp/launch_prep.py:207-228
  │    ├─ ensure_xdg_runtime_dir(env)：Linux 写 /tmp/runtime-octop-browser-<uid> (:63-79)
  │    ├─ ensure_profile_writable：/root 下或不可写则重定位到 /tmp/octop-browser-profiles-<uid> (:144-186)
  │    ├─ env["BROWSER_USE_PROFILES_DIR"] = profile.data_dir.parent (:216)
  │    ├─ pkill_chrome_profile：pkill -9 -f user-data-dir=<dir> (:189-204)
  │    └─ clear_profile_locks：删 SingletonLock / SingletonCookie / SingletonSocket (:82-98)
  ├─ _build_flags(profile, headless) -> argv (launcher.py:190-232)
  ├─ Popen([chrome, *flags, "about:blank"], start_new_session=True) (:566-578)
  ├─ [if returncode=21 / ProcessSingleton / SingletonLock] recover_profile -> 重命名旧目录 + 重试一次 (:583-613)
  └─ _get_ws_url 轮询 /json/version 至多 launch_retries 次 (:350-398)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝 / 降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 幂等快速路径 | `main`（`src/octop_browser/cli.py:638-641`） | `chromium_executable() is not None` | 直接打印路径退出 0，不重新下载 | 无 |
| pip 引导跳过 | `_skip_pip_bootstrap`（`src/octop_browser/install.py:123-125`） | `OCTOP_SKIP_PLAYWRIGHT_PIP` 或 `HARNESS_SKIP_PLAYWRIGHT_PIP` 为真值 | 不 pip install；未装则报手工安装并返回 `False` | 无 |
| 多 pip 候选 | `_multi_pip_bootstrap_enabled`（`:145-149`） | `OCTOP_MULTI_PIP_BOOTSTRAP`/`HARNESS_MULTI_PIP_BOOTSTRAP` 为真 | 才尝试「uv → python -m pip」两条候选；默认仅首条（`uv` 存在时） | 无 |
| CDN 探测 | `probe_source`（`src/octop_browser/playwright_download.py:83-105`） | `status >= 500` 抛 `OSError`；`HTTPError.code >= 500` 重抛 | 失败候选剔除；全失败回落目录顺序（`:138-140`） | `ordered` 候选列表 |
| 下载成功判定 | `ensure_chromium`（`src/octop_browser/install.py:349-351`） | `result.returncode == 0` | 命中即 `downloaded=True` 并 `break`；否则记录 warning 试下一源 | 无 |
| 系统依赖平台门 | `_run_install_deps`（`:198-199`） | `sys.platform not in ("linux",)` | 非 Linux 直接返回 `True`（不适用） | 无 |
| 库 / 字体步骤 | `build_install_steps`（`src/octop_browser/linux_deps.py:220-248`） | 库步骤首胜即 `libs_ok=True` 并跳过后续库步骤；字体 `optional=True` | 字体缺失不失败流水线 | 无 |
| 最终校验 | `verify_chromium`（`src/octop_browser/install.py:230-272`） | `returncode == 0` 成功；`127` 或 stderr 含 `shared libraries` 给缺库诊断；`TimeoutExpired` 返回超时 | 失败则整体安装报 `False` | 无 |
| profile 可写探测 | `ensure_profile_writable`（`src/octop_browser/cdp/launch_prep.py:144-186`） | Linux 且路径在 `/root` 下，或 `_probe_writable` 失败（含符号链接探测） | 重定位到 `/tmp/octop-browser-profiles-<uid>/<name>`，不修改全局 `settings.profiles_dir` | 旧目录改名 `.stale-<stamp>` |
| XDG 修复 | `ensure_xdg_runtime_dir`（`src/octop_browser/cdp/launch_prep.py:63-79`） | 仅 Linux | 建 `/tmp/runtime-octop-browser-<uid>` 并 `chmod 0o700`，写入 env 与 `os.environ` | 环境变量注入 |
| 启动失败重试 | `launch_or_attach`（`src/octop_browser/cdp/launcher.py:583-613`） | 错误信息含 `returncode=21` / `ProcessSingleton` / `SingletonLock` | `recover_profile` 后重新 `prepare_chrome_launch` + `Popen` 一次；其他错误直接抛 | 旧目录改名 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> missing: chromium_executable 返回 None
    missing --> bootstrapped: pip 引导成功
    bootstrapped --> downloaded: playwright install returncode 0
    downloaded --> deps_done: 系统依赖步骤结束（可失败）
    deps_done --> verified: chrome --version 成功
    deps_done --> broken: 校验失败
    missing --> verified: 已有二进制且校验通过
    broken --> [*]: 返回 False / FAILED 事件
    verified --> launch_ready: prepare_chrome_launch 清锁完成
    launch_ready --> [*]: Chrome 绑定 CDP 端口
```

- **不可违反的业务不变量**：中间步骤（pip、下载、依赖）任一成功都不代表安装成功，唯一门禁是 `verify_chromium`（`src/octop_browser/install.py:364`）；`prepare_chrome_launch` 不得修改进程全局 `BROWSER_USE_PROFILES_DIR`（`src/octop_browser/cdp/launch_prep.py:147-151`），否则多 profile 宿主会串目录。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 二进制存在但缺库 | `returncode == 127 or "shared libraries" in stderr`（`src/octop_browser/install.py:257`） | 尝试 `_run_install_deps` 后再校验；仍失败给出含 `.so` 行与 `manual_hint()` 的精确诊断 |
| CDN 全失败 | `if not ranked`（`src/octop_browser/playwright_download.py:138-140`） | 回落目录顺序仍尝试完整下载，不直接放弃 |
| 所有源下载失败 | `if not downloaded`（`src/octop_browser/install.py:357-358`） | 返回 `False`；stream 发 `{"done":True,"success":False,"error":last_error}` |
| 系统依赖全失败 | `return libs_ok`（`src/octop_browser/install.py:222`） | 不阻断，仍继续 `verify_chromium` 以便精确报错 |
| sudo 需密码 | `with_privileges`（`src/octop_browser/linux_deps.py:190-206`） | 用 `sudo -n --` 立即失败，不挂起等待 TTY |
| Chrome 启动残留锁 | `clear_profile_locks`（`src/octop_browser/cdp/launch_prep.py:82-98`） | 删 3 个 Singleton 文件；`recover_profile` 兜底重命名整个目录（`:231-251`） |
| `/root` 下 profile 被宿主代理拦截 | `_under_root_home`（`src/octop_browser/cdp/launch_prep.py:135-141`） | 重定位到 `/tmp`，`profile.data_dir` 就地更新，仅本次启动生效 |
| macOS headed 窗口失焦 | `if sys.platform != "darwin" or headless`（`src/octop_browser/cdp/launcher.py:575-576`） | macOS 有头模式不设 `start_new_session`，避免窗口被隐藏 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **入向参数与权限入口**：`src/octop_browser/cli.py:125-138` 的 `install-browser --quiet` → `src/octop_browser/mcp_server.py:332-346` 的 `install_browser` → [`contracts/api/cli.md`](../contracts/api/cli.md) 与 [`contracts/api/mcp-tools.md`](../contracts/api/mcp-tools.md)。
2. **下游字典拼装**：`_pip_install_candidates` / `_playwright_install_cmd` / `_playwright_install_deps_cmd`（`src/octop_browser/install.py:128-183`）、`env_for_candidate`（`src/octop_browser/playwright_download.py:165-172`）与 `_build_flags`（`src/octop_browser/cdp/launcher.py:190-232`），完整 argv/env 见 [`playwright-installer.md`](../integrations/downstream/playwright-installer.md)。
3. **状态枚举与调用方展示**：`InstallEvent` 四键（`src/octop_browser/install.py:81-92`）与 MCP 汇总行（`src/octop_browser/mcp_server.py:386-388`）联动；`_USER_NS_CACHE`（`src/octop_browser/cdp/launcher.py:312`）进程级缓存，新增探测须考虑测试隔离。
4. **必跑流程闭环回归**：`pytest tests/unit/test_install.py tests/unit/test_playwright_download.py tests/unit/test_linux_deps.py tests/unit/test_launcher.py tests/unit/test_launch_prep.py -q`，精确映射见 [构建与单测映射](../operations/dev-and-test.md)；历史兼容陷阱见 [高危雷区](../operations/pitfalls-and-adr.md)。

以上规则与阈值均取自当前工作树字面源码，修改前须按 `路径:行号` 回读核验。
