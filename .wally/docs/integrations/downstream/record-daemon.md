---
kind: downstream-contract
scope: record-daemon
status: draft
origin: generated
source_paths: [src/octop_browser/record/daemon.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py]
symbols: [RecordDaemon.dispatch, send_request, ensure_daemon, is_running, start_daemon_process, socket_path, pid_path, _run_record, call_tool]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：录制守护进程（Unix Socket IPC）

录制守护进程是本仓内拉起、但跨进程边界的独立 Python 进程（`python -m octop_browser.record.daemon`）。CLI 与 MCP 通过 Unix domain socket 发单行 JSON 请求，daemon 以单行 JSON 响应；它是唯一能让短命 CLI 调用共享长期 `RecordSession` 的桥接层，协议字典在 `src/octop_browser/record/daemon.py:39-91` 组装与解包。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_browser/record/daemon.py`（协议两端）、`src/octop_browser/cli.py:537-607`、`src/octop_browser/mcp_server.py:395-457`（请求字典组装） | 请求字典组装与响应解包层 |
| 底层传输基类 | `asyncio.open_unix_connection` / `asyncio.start_unix_server` | `src/octop_browser/record/daemon.py:149-151`、`:114` |
| 端点与超时配置键 | socket 路径 `settings.base_dir / "daemon.sock"`、pid 文件 `daemon.pid`；`send_request` 默认 `timeout=5.0`，`is_running` 用 `1.0` | `src/octop_browser/record/daemon.py:132-137`、`:140`、`:168-173` |
| 公共请求信封格式 | 单行 JSON + `\n`：`json.dumps(request, ensure_ascii=False)` | `src/octop_browser/record/daemon.py:160`、`src/octop_browser/cli.py:549-556` |
| 公共响应信封格式 | 单行 JSON + `\n`；业务成功 `ok=True`，失败 `ok=False` + `error` | `src/octop_browser/record/daemon.py:34`、`:41-91` |
| 下游成功判定条件 | `response.get("ok")` 为真；CLI `_run_record` 以 `data.get("ok", True)` 决定退出码 | `src/octop_browser/cli.py:606-607`、`src/octop_browser/record/daemon.py:168-171` |
| 进程启动 | `Popen([sys.executable, "-m", "octop_browser.record.daemon"], start_new_session=True)`，`stdin/stdout/stderr=DEVNULL` | `src/octop_browser/record/daemon.py:176-187` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `ensure_daemon` / `send_request({"command":"start"})` | CLI `_run_record`（`record start` 默认分支） | [`wf-03`](../../business/wf-03-record-and-semantic.md) | `src/octop_browser/cli.py:573-585` |
| `send_request({"command":"stop"})` | CLI `_run_record`（`record stop`） | [`wf-03`](../../business/wf-03-record-and-semantic.md) | `src/octop_browser/cli.py:548-556` |
| `send_request({"command":"status"})` | CLI `record status` | [`wf-03`](../../business/wf-03-record-and-semantic.md) | `src/octop_browser/cli.py:547` |
| `send_request({"command":"shutdown"})` | CLI `record daemon-stop` | [`wf-03`](../../business/wf-03-record-and-semantic.md) | `src/octop_browser/cli.py:545` |
| `ensure_daemon` | CLI `record daemon-start` | [`wf-03`](../../business/wf-03-record-and-semantic.md) | `src/octop_browser/cli.py:543` |
| `send_request` (start/stop/status) | MCP `call_tool` 的 `browser_record_*` 分支 | [`wf-03`](../../business/wf-03-record-and-semantic.md) | `src/octop_browser/mcp_server.py:400-427` |
| `is_running` | `ensure_daemon` 内部探测 | [`wf-03`](../../business/wf-03-record-and-semantic.md) | `src/octop_browser/record/daemon.py:191-196` |
| `RecordDaemon.dispatch` | `RecordDaemon.handle` 收到 socket 行后调用 | 协议服务端 | `src/octop_browser/record/daemon.py:25-37`、`:39` |

## 3. 封装方法总清单（5 个命令）

| 序号 | 请求 `command` 值 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|
| 1 | `ping` | 读 | 幂等；`is_running` 以 `timeout=1.0` 调用一次 | `src/octop_browser/record/daemon.py:41-42` |
| 2 | `start` | 写 | **非幂等**：已有 active 时拒绝 | `src/octop_browser/record/daemon.py:43-63` |
| 3 | `stop` | 写 | 需匹配 `recording_id`；成功后清空 active | `src/octop_browser/record/daemon.py:64-81` |
| 4 | `status` | 读 | 幂等 | `src/octop_browser/record/daemon.py:82-83` |
| 5 | `shutdown` | 写 | 关服务器前先 stop 活跃录制 | `src/octop_browser/record/daemon.py:84-90` |
| — | 未知命令 | — | 返回 `{"ok": False, "error": f"Unknown command: {command}"}` | `src/octop_browser/record/daemon.py:91` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 请求字典（Outbound Payload Dict）

```json
{"command": "start", "profile": "work", "name": "login-flow", "privacy": "mask-sensitive", "screenshots": "off"}
```

| 下游字典键 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `command` | `str` | 必填 | — | 由 CLI 分支或 MCP 分支写死 | `src/octop_browser/cli.py:545`、`:551`、`:579`、`src/octop_browser/mcp_server.py:407`、`:418`、`:426` |
| `profile` | `str` | `start` 可选 | `request.get("profile", "default")`；MCP 用 `arguments.get("profile","default")` | CLI `--profile` 默认 `default` | `src/octop_browser/cli.py:580`、`src/octop_browser/record/daemon.py:56`、`src/octop_browser/mcp_server.py:408` |
| `name` | `str \| None` | `start` / `stop` / `generate-skill` 可选 | `request.get("name")`；stop 时回退 `self.active_name` | CLI `--name` | `src/octop_browser/cli.py:554`、`:581`、`src/octop_browser/record/daemon.py:58`、`:75` |
| `privacy` | `str` | `start` 可选 | `"mask-sensitive"`（枚举 `none` / `mask-sensitive` / `mask-all`） | CLI `--privacy` 默认 `mask-sensitive`（`src/octop_browser/cli.py:361-365`） | `src/octop_browser/record/daemon.py:51`、`src/octop_browser/mcp_server.py:410` |
| `screenshots` | `str` | `start` 可选 | `"off"` | CLI 固定写 `off`；映射为 `PrivacySettings.screenshot_policy` | `src/octop_browser/cli.py:583`、`src/octop_browser/record/daemon.py:53` |
| `recording_id` | `str \| None` | `stop` 可选 | `None` | CLI `--recording-id`；MCP `arguments.get("recording_id")` | `src/octop_browser/cli.py:552`、`src/octop_browser/mcp_server.py:419` |
| `generate_steps` | `bool` | `stop` 可选 | `True` | CLI `not args.no_generate_steps`；MCP `arguments.get("generate_steps", True)` | `src/octop_browser/cli.py:553`、`src/octop_browser/mcp_server.py:421` |
| `url_query_policy` / `screenshot_policy`（内部派生） | `str` | 内部 | `"mask-sensitive"` / `request.screenshots` | `PrivacySettings` 构造，不来自客户端键 | `src/octop_browser/record/daemon.py:50-54` |
| `daemon`（响应侧附加） | `bool` | `start` 成功时 | `True` | `data["daemon"] = True` 标出守护进程路径 | `src/octop_browser/record/daemon.py:62` |

### 4.2 响应字典与解包规则表（Response Unpacking）

| 响应键路径 | 类型 | 判空 / 兜底 / 格式转换逻辑 | 回填目标 | 解包行号 |
|---|---|---|---|---|
| `ok` | `bool` | 缺失时 CLI 按 `data.get("ok", True)` 兜底为成功 | 退出码 0/1 | `src/octop_browser/cli.py:607`、`src/octop_browser/record/daemon.py:41-91` |
| `error` | `str` | 失败时必带；CLI/MCP 直接回显 | `json.dumps(data)` 输出 | `src/octop_browser/record/daemon.py:33`、`:47`、`:66`、`:71`、`:91` |
| `active` | `dict \| None` | `_active_info()` 返回 `recordingId` / `profile` / `startUrl` / `events` 四键；无 active 为 `None` | `ping` / `status` 响应 | `src/octop_browser/record/daemon.py:93-101` |
| `recordingId` | `str` | 来自 `RecordSession.manifest.recording_id` | `start` / `stop` 数据 | `src/octop_browser/record/daemon.py:97`、`src/octop_browser/record/recorder.py:114` |
| `events` | `int` | `manifest.stats.events` | `active` 子字典 | `src/octop_browser/record/daemon.py:100` |
| `recording_id` 不匹配 | — | 返回 `f"Active recording is <id>, not <rid>"` | `stop` 拒绝 | `src/octop_browser/record/daemon.py:68-72` |
| `shutdown` | `bool` | 固定 `True` | `shutdown` 响应 | `src/octop_browser/record/daemon.py:90` |
| `alreadyRunning` / `socket` | `bool` / `str` | `ensure_daemon` 命中已运行守护时返回 | CLI `daemon-start` 输出 | `src/octop_browser/record/daemon.py:192` |
| `pid` / `socket` | `int` / `str` | `start_daemon_process` 返回 | `ensure_daemon` 数据 | `src/octop_browser/record/daemon.py:187` |

### 4.3 下游错误字典与翻译

| 下游条件 | 原始字面量 | 本仓转换 / 兜底 | 代码行号 |
|---|---|---|---|
| daemon 不可达 | `[Errno 2] No such file or directory`（被吞） | `{"ok": False, "error": "Record daemon is not running. Start it with `octop-browser record daemon-start`."}` | `src/octop_browser/record/daemon.py:152-159` |
| 启动后 30 次轮询仍不可达 | `"Daemon did not start"` | `{"ok": False, "error": "Daemon did not start", **data}` | `src/octop_browser/record/daemon.py:198` |
| 重复 start | `"A recording is already active"` | `ok=False` 并附当前 `active` | `src/octop_browser/record/daemon.py:44-49` |
| stop 时无 active | `"No active recording"` | `ok=False` | `src/octop_browser/record/daemon.py:65-66` |
| handle 解析异常 | `str(exc)` | `{"ok": False, "error": str(exc)}` | `src/octop_browser/record/daemon.py:32-33` |
| 未知命令 | `f"Unknown command: {command}"` | `ok=False` | `src/octop_browser/record/daemon.py:91` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增命令**：在 `RecordDaemon.dispatch`（`src/octop_browser/record/daemon.py:39-91`）加分支 → CLI `_run_record`（`src/octop_browser/cli.py:537-607`）加 `_build_parser` 子命令与请求键 → MCP `call_tool`（`src/octop_browser/mcp_server.py:395-457`）加 `browser_record_*` 分支 → 更新 [`contracts/api/cli.md`](../../contracts/api/cli.md) 与 [`contracts/api/mcp-tools.md`](../../contracts/api/mcp-tools.md) → 跑 `pytest tests/unit/test_record_daemon_client.py -q`。
- **改请求键**：`privacy` / `screenshots` 在 CLI（`src/octop_browser/cli.py:583`）、MCP（`src/octop_browser/mcp_server.py:410`）、daemon（`src/octop_browser/record/daemon.py:50-54`）三处出现，且与 `PrivacySettings`（`src/octop_browser/record/models.py:14-17`）字段联动；漏改一处会出现「客户端传了但服务端按默认值走」。
- **改响应键**：`_active_info()`（`src/octop_browser/record/daemon.py:93-101`）的四个键被 `ping` / `status` 与录制流程共用；`ok` 缺省语义（`src/octop_browser/cli.py:607`）不可改成严格必填，否则 `RecordingStore` 类命令（如 `list`）的 `{"recordings": [...]}` 会被误判失败。
- **协议陷阱**：单行 JSON 必须带 `\n` 且用 `readline()` 读取（`src/octop_browser/record/daemon.py:29`、`:34`、`:162`），请求里含裸换行会截断协议；socket 与 pid 文件在退出 `finally` 中清理（`:121-129`），强杀进程会留下陈旧文件，下次启动靠 `sock.unlink()` 自愈。
- **端到端验证**：`record daemon-start` → `record start` → 操作 → `record stop` → `record generate-steps` → `replay run`，精确命令见 [构建与单测映射](../../operations/dev-and-test.md)；错误字面量全表见 [错误码字典](../../contracts/error-codes.md)。

以上请求 / 响应键 100% 取自当前工作树字面源码；daemon 是仓内独立进程而非外部服务，其服务端实现已在本仓 `src/octop_browser/record/daemon.py` 完整可见，修改前须回读核验。
