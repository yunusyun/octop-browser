---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [src/octop_browser/settings.py, src/octop_browser/cdp/launcher.py, src/octop_browser/mcp_server.py, pyproject.toml]
symbols: [state_dir, find_chrome, _find_playwright_chromium, _main, project.dependencies]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

界定本套 `.wally/docs/` 已核验的源码快照边界、仓库外不可见的黑盒、静态分析局限与生成物可信度等级，防止 Agent 脑补仓外实现或把语义弱命中当作字面证据。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c22421` @ `c73d64bbce9177278ac547187ba91b71a3ac8679`。
- **生成模式与覆盖目录**：`full`（无有效 `.wiki-meta.json` 基线）；已完整扫描 `src/octop_browser/` 全部根模块与 `actions/` / `cdp/` / `dom/` / `record/` / `record/injected/` 二级目录，以及 `tests/`、`scripts/`、`skills/`、`.github/workflows/`、`.githooks/`、构建配置。目录零遗漏对账见 [组件技术架构总表](../architecture/index.md) 第 3 节。
- **SOP 外部引用页**：`.wally/docs/` 下 `apis/`（2 篇）、`devops/`（2 篇）、`integration_test/`（1 篇）、`sqls/`（1 篇）、`unittest/`（1 篇）共 7 篇由 `wally-init` 预置的 SOP 权威模板，属于外部引用页：本知识库只在 INDEX 与下文链接，不复制正文、不改写其格式、不纳入 `pageOrder` 统计。`overview/system-architecture.md` 与 `integrations/index.md` 原为 `status: draft` / `origin: generated` 的 thin 占位页，本次已按 Mode B 增量覆盖为正式内容；全库无 `origin: human` 或 `status: verified` 页面，故无跳过页与漂移提醒。
- **生成物可信度声明**：除上述 SOP 外部页外，所有 codewiki 管理页均为 `status: draft` / `origin: generated`；Agent 改动核心逻辑前必须按页内 `路径:行号` 回读源码字面核验，近邻词命中不等于原词被覆盖。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| Chrome / Chromium 浏览器进程 | `src/octop_browser/cdp/client.py:56-116`、`src/octop_browser/cdp/launcher.py:497-615` | CDP 帧 `{"id","method","params"}` 与 `result` 解包、HTTP `/json*` 端点、启动 argv 旗标；逐键见 [`chrome-cdp.md`](../integrations/downstream/chrome-cdp.md) | Chrome 内部渲染 / 网络栈、CDP 服务端实现、真实限流与崩溃恢复策略 |
| Playwright CDN 与 `playwright install` 子进程 | `src/octop_browser/playwright_download.py:46-105`、`src/octop_browser/install.py:128-183` | 候选 host、`Range` 探测头、argv、env 注入、`InstallEvent` 字典；逐键见 [`playwright-installer.md`](../integrations/downstream/playwright-installer.md) | CDN 内容分发、Playwright Node 安装器内部逻辑、Chromium 构建版本选择 |
| 宿主 OS 包管理器 | `src/octop_browser/linux_deps.py:25-169` | 6 种管理器的安装前缀与包名表、`sudo -n --` 免交互 | 发行版仓库可用性、包版本、EPOL/EPEL 源开关、`/dev/shm` 实际大小 |
| MCP 客户端 / Agent 宿主 | `src/octop_browser/mcp_server.py:367-530` | 25 个 Tool 的 `inputSchema`、stdio / SSE 传输、`TextContent` 响应格式 | MCP 客户端如何注入 `mcpServers.<name>.env`、宿主 Agent 的编排与权限模型 |
| PyPI / GitHub Actions 发布平台 | `.github/workflows/release.yml:57-72`、`Makefile:81-102` | tag 触发条件、构建命令、`secrets.PYPI_API_TOKEN` 引用位置 | 平台内部审核、凭据值、OIDC 颁发细节、发布后的不可逆传播 |
| 宿主桌面环境 | `src/octop_browser/mode.py:43-52` | 仅探测 `sys.platform` 与 `DISPLAY` / `WAYLAND_DISPLAY` 两个环境变量 | 真实 X11/Wayland 会话、GPU 能力、窗口管理器行为 |

## 3. 动态分发与运行期注入边界

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop_browser/tool_interface.py:179-181` | `getattr(sess, action)` 按字符串动态分发到 `BrowserSession` 方法 | 静态 `callers` 搜索在此断链；动作名集合以 `_KNOWN_ACTIONS`（`:20-43`）为准，见 [主干调用链全景](../overview/callchain-panorama.md) 第 3 节桥接表 |
| `src/octop_browser/cdp/launcher.py:566-578` | `subprocess.Popen` 拉起外部 Chrome，argv 由 `_build_flags`（`:190-232`）运行期拼装 | 真实旗标取决于三态环境变量与内核探测结果，不能只看静态列表 |
| `src/octop_browser/record/daemon.py:114`、`:176-187` | Unix socket 与独立 Python 子进程，协议为单行 JSON | `daemon.sock` 内容不在 Git 仓内；测试用临时 `base_dir` 模拟 |
| `src/octop_browser/record/recorder.py:152-175` | `Page.addScriptToEvaluateOnNewDocument` 把 `src/octop_browser/record/injected/recorder.js` 注入浏览器上下文 | 注入 JS 运行期行为不在 Python 仓静态可见；采集 kind 与 Python 白名单须双改 |
| `src/octop_browser/settings.py:78-92` | `state_dir()` 运行期判断 `~/.octop-browser` 是否存在，否则回退 `~/.harness-browser` | 宿主 HOME 内容不在 Git 仓内；单测必须注入显式 `OctopSettings` |
| `src/octop_browser/mcp_server.py:491-525` | `MCP_PORT` 存在与否决定 stdio / SSE 两种传输 | 客户端 env 块内容不可见；`BROWSER_USE_*` 不进 `inputSchema`，禁止在 Schema 里找配置键 |
| `pyproject.toml:24-31` | 运行期依赖声明（不含 Playwright） | `install-browser` 会临时 `pip install playwright`（`src/octop_browser/install.py:128-138`），该包是否存在取决于宿主环境，不属静态依赖 |

## 4. 静态分析局限与诚实规则

- **无跨仓依赖边**：`git ls-files` 中不含第二个纳管仓库，`repo_deps` 为空；不得凭 README 的 Related projects 链接伪造跨仓调用边（见 [模块依赖矩阵](../architecture/module-dep-matrix.md) 第 4 节）。
- **无 SQL / 无 HTTP 服务端 / 无 MQ**：本仓持久化只有 JSON / JSONL 文件与 Chrome 自有 user-data-dir，出向只有 WebSocket / 本地 HTTP 探测 / 子进程 / Unix socket；模板中出现的 SQLite、路由鉴权、Cron 队列等概念在本仓无字面实现，文档中已如实标注「未找到」或等价边界说明。
- **弱命中纪律**：`README.md` / `README_CN.md` / `CODEBUDDY.md` 属权威说明但非源码；本知识库所有 `路径:行号` 均已 `Read` 回读字面确认，未把「~20 actions」之类的概述当作精确集合（精确为 20 个 `_KNOWN_ACTIONS`、12 个 `__all__` 导出、24 个 CLI 顶层命令、25 个 MCP Tools）。
- **生成物状态**：本页及全部 codewiki 管理页为 `status: draft`；与 SOP 外部权威页冲突时以 SOP 页为业务权威、以本知识库 `路径:行号` 为源码事实锚点，两者不互相覆盖。

以上边界均取自当前工作树与 `.wally/docs/` 现状；返回总路由见 [INDEX.md](../INDEX.md)，修改前须按 `路径:行号` 回读核验。
