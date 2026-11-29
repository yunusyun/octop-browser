---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/install.py, src/octop_browser/tool_interface.py, src/octop_browser/hooks.py, src/octop_browser/actions/capture.py, src/octop_browser/settings.py, src/octop_browser/profile.py, src/octop_browser/dom/refs.py, src/octop_browser/record/store.py, pyproject.toml]
symbols: [send_passive, _have_npx, _global_hooks, page_navigated, crop, _LEGACY_STATE_DIR, _LEGACY_TARGET_STATE_FILE, _LEGACY_PROFILE_PORTS_FILE, HARNESS_SKIP_PLAYWRIGHT_PIP, HARNESS_MULTI_PIP_BOOTSTRAP, write_manifest, RefCache.invalidate, _save_ports]
upstream: [INDEX.md, overview/system-architecture.md, architecture/module-dep-matrix.md]
downstream: [operations/boundary.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

汇总决定本仓代码结构的硬性设计权衡，以及 Agent 修改代码时极易误踩的隐式耦合雷区；第 3 节专门列出源码中仍存在、但主链路未挂载或仅作历史兼容回退的代码，防止「搜到同名符号后改错地方、修改在运行态完全不生效」。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 纯 CDP、无 Playwright 运行时驱动 | `pyproject.toml:24-31` 依赖只有 `websockets` / `pydantic` / `aiohttp` / `mcp`；`install-browser` 仅一次性引导 Playwright 下载器（`src/octop_browser/install.py:20-41`） | 禁止引入 Playwright / Selenium 作为运行时浏览器驱动；`find_chrome` 的 Playwright 缓存只是最后回退（`src/octop_browser/cdp/launcher.py:187`） |
| `ADR-02` | 单一分发入口 + 双别名表 | `browser_tool`（`src/octop_browser/tool_interface.py:91`）是 CLI / MCP / Python API 唯一收敛点；`_ACTION_ALIAS`（`src/octop_browser/cli.py:412-423`）与 `_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）是别名层 | 新增动作必须同时补 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）、两张别名表、`BrowserSession` 方法与 4 篇 `contracts/api/*` 文档，缺一即静默分叉 |
| `ADR-03` | 配置单例「导入时固化 + 实例化重读」 | `OctopSettings` 每字段 `default_factory`（`src/octop_browser/settings.py:128-180`），模块级 `settings` 仅导入时求值（`:183-185`） | 单测必须新建 `OctopSettings()` 而非修改单例；`tests/unit/conftest.py` 已按此清空 `BROWSER_USE_*` |
| `ADR-04` | ref 跨导航失效 | `RefCache.invalidate()`（`src/octop_browser/dom/refs.py:23-25`）在四个导航动作首行调用（`src/octop_browser/actions/navigate.py:28`、`:63`、`:73`、`:83`） | 任何新增导航类动作（含切页 `src/octop_browser/session.py:141`）必须清 ref，否则向 Agent 交付过期 `nodeId` |
| `ADR-05` | 录制产物全量覆盖写 + manifest 原子替换 | `write_manifest` 用 `.json.tmp` + `replace()`（`src/octop_browser/record/store.py:64-76`）；`steps.json` / `draft.skill.md` / `events.jsonl` 分别为覆盖 / 覆盖 / 追加 | 禁止把 manifest 当增量日志读；新增字段必须在构造时赋值，否则被后续覆盖写抹成默认值 |
| `ADR-06` | 依赖版本上界锁 | `mcp>=1.9,<3`（`pyproject.toml:28-30`，`list_tools`/`call_tool` 装饰器）、`hatchling>=1.25,<1.33`（`:5`，Core Metadata 2.4） | 不得随意放宽上界；升级 mcp 2.x 会令 `src/octop_browser/mcp_server.py:367-369` 的导入期注册失效 |
| `ADR-07` | 本地 host 一律走配置项 | 所有 CDP HTTP 探测拼 `cfg.cdp_host`（`src/octop_browser/cdp/launcher.py:369`、`:421-437`） | `localhost` 只允许作为 `OctopSettings.cdp_host` 默认值出现（`src/octop_browser/settings.py:141`），禁止在探测代码硬编码 |
| `ADR-08` | 直连模式不拥有 Chrome 生命周期 | `BROWSER_USE_CDP_WS_URL` 非空时跳过 launcher（`src/octop_browser/session.py:55-57`）、禁切页（`:107-110`）、不启动空闲回收（`src/octop_browser/idle.py:138`）、不本地终止（`src/octop_browser/cdp/launcher.py:452`） | 远程 Chrome 的启停由外部负责，本仓不得越界管理 |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制 | 安全修改标准动作 |
|---|---|---|---|
| `src/octop_browser/record/store.py:64-76`、`:143-149` | `write_manifest` / `_save_ports` | **全量覆盖写**：`RecordSession._append`（`src/octop_browser/record/recorder.py:254`）每记录一条事件就整份回写 manifest；`ProfileManager._save_ports`（`src/octop_browser/profile.py:143-149`）同理 | 新增字段必须在 `RecordingManifest` 构造（`src/octop_browser/record/recorder.py:368-377`）与 `_assign_port` 两处都赋值，先读完整存量再写回 |
| `src/octop_browser/tool_interface.py:83-88` | `_is_disconnected_error` | 依赖 `CDPSessionError` 的字面量 `not connected` / `connection lost`（`src/octop_browser/cdp/client.py:84`、`:176`）做重连判定 | 改错误文案必须同步这两个字面量，否则断线自动恢复静默失效 |
| `src/octop_browser/dom/builder.py:12-61`、`:359-399` | `_INTERACTIVE_TAGS` / `_build_structured` | `structured` 输出的键名是回放匹配契约；`match_target`（`src/octop_browser/record/matcher.py:19-62`）按 `selectorCandidates` / `accessibleName` / `nameAttr` 打分 | 改 DOM 键必须同步打分器、`_compact_target`（`src/octop_browser/record/semantic.py:44-79`）、注入 JS 的 `describeElement`（`src/octop_browser/record/injected/recorder.js:201-232`）与 `tests/unit/test_dom_builder.py` |
| `src/octop_browser/record/privacy.py:11-24` 与 `src/octop_browser/record/injected/recorder.js:13-17` | `SENSITIVE_RE` / `URL_KEYS` | 脱敏规则 Python 侧与 JS 侧**各有一份** | 双改，否则出现「JS 已脱敏但 Python 又按旧规则判定」或反之；跑 `tests/unit/test_record_replay_semantic.py` |
| `src/octop_browser/settings.py:74-92` | `_LEGACY_STATE_DIR` / `state_dir()` | `~/.harness-browser` 旧目录优先复用，避免旧 profile / 录制孤立 | 新增状态文件名必须同时登记旧名回退（`src/octop_browser/profile.py:29-30`），否则升级后旧数据读不到 |
| `src/octop_browser/cdp/launcher.py:190-232`、`:312` | `_build_flags` / `_USER_NS_CACHE` | 旗标由 3 个 `_should_*` 三态开关与 `getuid()` / `unshare` 探测共同决定；`_USER_NS_CACHE` 进程级缓存 | 新增旗标补 `_env_tristate`（`:235-249`）与文档；测试需考虑缓存不清零的影响 |
| `src/octop_browser/actions/capture.py:130-168` | `element_ref` vs `full_page` | `element_ref` 优先级高于 `full_page`（`:130` 先行分支）；`full_page` PNG 常达数 MB，默认 `False` | 保持优先级；新增裁剪逻辑沿用 `clip.{x,y,width,height,scale=1}` 结构 |
| `src/octop_browser/record/recorder.py:20-36` | `RecordController.__init__` | 不传 `settings` / `profile_manager` 时会按环境变量解析端口，可能 attach 到**另一个** Chrome | 宿主已有会话时必须显式注入两者（docstring 明确警告） |
| `src/octop_browser/record/daemon.py:140-165` | `send_request` | 单行 JSON + `\n` + `readline()` 协议 | 请求值不得含裸换行；`ok` 缺省语义（`src/octop_browser/cli.py:607`）不可改成严格必填 |
| `pyproject.toml:28-30`、`:5` | `mcp<3` / `hatchling<1.33` | 版本上界是功能正确性约束而非保守偏好 | 升级前先验证 `src/octop_browser/mcp_server.py:367-369` 装饰器与 wheel 元数据 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

> 以下符号 `Grep` 能搜到，但主链路未挂载或仅作历史回退；搜到同名函数后直接改它们，修改在运行态完全不生效。

| 存量代码位置（`路径:行号`） | 符号 / 配置名 | 当前真实状态 | 当前真正生效的主入口位置 |
|---|---|---|---|
| `src/octop_browser/cdp/client.py:118-122` | `send_passive` | 定义了「不刷新空闲时间戳」的被动探针，但**生产主链路无调用点**；仅 `tests/unit/test_idle.py:108` 使用 | 常规命令走 `CDPClient.send`（`src/octop_browser/cdp/client.py:75-116`，`track_activity=True`） |
| `src/octop_browser/install.py:623-625` | `_have_npx` | 注释明写 "Test helper; kept for symmetry with finnie's installer probes"，全仓（含 tests）无调用 | 安装流水线探测走 `shutil.which("uv")`（`src/octop_browser/install.py:131`）与 `_playwright_available()`（`:108-120`） |
| `src/octop_browser/tool_interface.py:18` | `_global_hooks` | 模块级空字典，声明后无任何读写点 | 钩子实际由 `HooksMixin._hooks`（`src/octop_browser/hooks.py:22-25`）按实例管理 |
| `src/octop_browser/hooks.py:14-16`、`:33-34` | `page_navigated` 事件 | **预留状态**：`on()` 接受该名称，但 `_fire` 全仓无触发点，docstring 明确 "no code path emits it yet" | 实际触发的只有 `before_action` / `after_action` / `action_error`（`src/octop_browser/session.py:901-903`） |
| `src/octop_browser/actions/capture.py:101`、`:90` | `crop` 参数 | docstring 明写 "Reserved for future use; currently has no independent effect"，`src/octop_browser/session.py:364` 原样透传 | 裁剪实际由 `element_ref` / `full_page` 分支决定（`src/octop_browser/actions/capture.py:130-168`） |
| `src/octop_browser/settings.py:75` | `_LEGACY_STATE_DIR = ".harness-browser"` | 仅当 `~/.octop-browser` 不存在时作历史回退（`:89-91`） | 新装默认 `~/.octop-browser`（`src/octop_browser/settings.py:74`） |
| `src/octop_browser/profile.py:29-30` | `_LEGACY_TARGET_STATE_FILE` / `_LEGACY_PROFILE_PORTS_FILE` | 旧文件名回退读取（`load_target` :57-60、`_load_ports` :126-129） | 新写入用 `.octop-browser-target.json` / `.octop-browser-profiles.json`（`:24-25`） |
| `src/octop_browser/install.py:78`、`:147` | `HARNESS_SKIP_PLAYWRIGHT_PIP` / `HARNESS_MULTI_PIP_BOOTSTRAP` | 旧环境变量名，仅为兼容部署脚本保留 | 新名 `OCTOP_SKIP_PLAYWRIGHT_PIP`（`:76`）、`OCTOP_MULTI_PIP_BOOTSTRAP`（`:146`）优先读取 |
| `src/octop_browser/cli.py:557-571` | `record start --duration>0` 分支 | 绕过 daemon 的进程内录制路径，仅定时冒烟用 | 常规 `record start` 走 `ensure_daemon` + `send_request`（`:572-585`） |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 改 ADR 相关机制前，先按 [模块依赖矩阵](../architecture/module-dep-matrix.md) 评估高扇入底座（`src/octop_browser/settings.py` / `src/octop_browser/cdp/client.py` / `src/octop_browser/models.py` / `src/octop_browser/tool_interface.py`）。
- 触及第 3 节任一符号时，先 `Read` 其相邻主入口确认「改这里是否会生效」；若只是历史兼容，修改应落在主入口而非死路径。
- 每次改动按 [构建与单测映射](dev-and-test.md) 第 2 节跑对应回归，再跑 `make all`；错误文案改动必须回归 [错误码字典](../contracts/error-codes.md) 的字面量清单。

以上 ADR、雷区与死路径 100% 取自当前工作树字面源码与 docstring；生成物可信度见 [认知边界声明](boundary.md)，修改前须按 `路径:行号` 回读核验。
