---
kind: domain-model
scope: tool-result-and-metrics
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/session.py, src/octop_browser/actions/capture.py, src/octop_browser/cli.py]
symbols: [ToolResult, ActionMetrics, TabInfo, _record, metrics_summary, screenshot, _format_result]
upstream: [business/domain-models/index.md, architecture/api-service.md]
downstream: [contracts/api/python-api.md, operations/dev-and-test.md]
---

# 返回值与计量模型：`ToolResult` / `ActionMetrics` / `TabInfo`

三者是纯内存态 Pydantic `BaseModel`，不落盘；`ToolResult` 是 `BrowserSession` 全部方法与 `browser_tool()` 的统一返回包络，`ActionMetrics` 是每次动作的计量载体，`TabInfo` 是 `list_tabs` 的页签描述。权威定义集中于 `src/octop_browser/models.py:1-42`。

## 1. 实体与存储关系图

```mermaid
classDiagram
    class ToolResult {
        +bool success
        +content
        +error
        +ActionMetrics metrics
        +metadata
    }
    class ActionMetrics {
        +str action
        +int duration_ms
        +int dom_nodes_scanned
        +int estimated_tokens
        +int screenshot_size_kb
    }
    class TabInfo {
        +str tab_id
        +str url
        +str title
        +bool active
    }
    class BrowserSession {
        +metrics_summary() dict
        -_record(result)
    }
    ToolResult --> ActionMetrics : metrics 内嵌
    BrowserSession ..> ToolResult : 每次动作构造
    BrowserSession ..> TabInfo : list_tabs 构造
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义 / 校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `ActionMetrics.action` | `str` | 必填 | 动作名，通常等于 `_KNOWN_ACTIONS` 中的字面量 | `src/octop_browser/models.py:13`、`src/octop_browser/tool_interface.py:20-43` |
| `ActionMetrics.duration_ms` | `int` | 必填 | `int((time.monotonic() - start) * 1000)` | `src/octop_browser/models.py:14`、`src/octop_browser/session.py:330` |
| `ActionMetrics.dom_nodes_scanned` | `int` | 必填 | 多数动作固定 0 或 1；并非真实扫描计数 | `src/octop_browser/models.py:15`、`src/octop_browser/actions/interact.py:12-18` |
| `ActionMetrics.estimated_tokens` | `int` | 必填 | `len(content) // 4` 统一口径 | `src/octop_browser/models.py:16`、`src/octop_browser/session.py:327` |
| `ActionMetrics.screenshot_size_kb` | `int` | `0` | `len(img_bytes) // 1024` | `src/octop_browser/models.py:17`、`src/octop_browser/actions/capture.py:220-226` |
| `ToolResult.success` | `bool` | 必填 | `False` 表示动作失败，须查 `error` | `src/octop_browser/models.py:29`、`src/octop_browser/session.py:342-344` |
| `ToolResult.content` | `Union[str, dict[str, object]]` | 必填 | 字符串（DOM 文本 / PNG 路径）或字典（结构化 JS 结果） | `src/octop_browser/models.py:30`、`src/octop_browser/actions/js_eval.py:42-48` |
| `ToolResult.error` | `str \| None` | `None` | 失败原因；成功时恒为 `None` | `src/octop_browser/models.py:31` |
| `ToolResult.metrics` | `ActionMetrics` | 必填 | 每次动作必带，即使失败也带零值指标 | `src/octop_browser/models.py:32`、`src/octop_browser/tool_interface.py:46-54` |
| `ToolResult.metadata` | `dict[str, object] \| None` | `None` | 可选旁路；截图与 `list_tabs` 使用 | `src/octop_browser/models.py:33` |
| `metadata.path` / `url` / `title` / `full_page` / `element_ref` / `width` / `height` / `size_kb`（截图） | `str` / `bool` / `str` / `int` | 由 `screenshot` 构造 | `full_page = bool(full_page and element_ref is None)` | `src/octop_browser/actions/capture.py:206-215` |
| `metadata.tabs[].{tab_id,url,title,active}`（list_tabs） | `list[dict]` | 由 `list_tabs` 构造 | 与 `TabInfo` 字段一一对应 | `src/octop_browser/session.py:846-856` |
| `metadata.target_id`（new_tab） | `str \| None` | 仅当 `target_id` 非空 | 新建页签的 CDP target id | `src/octop_browser/session.py:611-612` |
| `TabInfo.tab_id` / `url` / `title` / `active` | `str` / `str` / `str` / `bool` | 四字段全必填 | `active` 由 sticky target 与回退首个 page 共同判定 | `src/octop_browser/models.py:36-42`、`src/octop_browser/session.py:814-829` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确载体 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| 内存 Pydantic 实例 | `ToolResult` / `ActionMetrics` / `TabInfo` | `BrowserSession.dom_tree`（`src/octop_browser/session.py:334`）、`screenshot`（`src/octop_browser/actions/capture.py:217-228`）、`list_tabs`（`src/octop_browser/session.py:842-857`）、`_error_result`（`src/octop_browser/tool_interface.py:46-54`） | `_format_result`（`src/octop_browser/cli.py:502-511`）、MCP `call_tool`（`src/octop_browser/mcp_server.py:476-479`）、`_record`（`src/octop_browser/session.py:895-903`） | 每动作独立实例，无共享可变态 |
| 会话级聚合字典 | `metrics_summary()` 返回 `total_actions` / `total_duration_ms` / `total_estimated_tokens` / `errors` | `_record` 累加四个私有字段（`src/octop_browser/session.py:895-901`） | `metrics_summary()`（`src/octop_browser/session.py:875-881`） | 纯内存，进程退出即清空 |
| 磁盘 PNG（副作用） | `BROWSER_USE_SCREENSHOTS_DIR` 下 `octop-<ms>.png` 或指定 `path` | `screenshot` 的 `target.write_bytes(img_bytes)`（`src/octop_browser/actions/capture.py:185-187`） | 调用方按 `ToolResult.content` 路径读取 | 同名 `path` 覆盖写，无锁 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 改 `ToolResult` 字段必须同步：`src/octop_browser/models.py:20-33` → 所有构造点（`src/octop_browser/session.py`、`actions/*.py`、`src/octop_browser/tool_interface.py:46-54`）→ `_format_result`（`src/octop_browser/cli.py:502-511`）与 MCP 文本拼装（`src/octop_browser/mcp_server.py:476-479`）→ `ReplayRunner` 读取 `res.success` / `res.error` / `res.content`（`src/octop_browser/record/replay.py:56-63`、`:115-116`）→ `tests/unit/test_models.py` 与 `tests/unit/test_tool_interface.py`。
- `metadata` 是可选旁路：调用方可忽略（`src/octop_browser/models.py:23-26` 注释），但截图与 `list_tabs` 的调用方依赖其键；新增键不得破坏忽略它的老调用方。
- `estimated_tokens = len(content) // 4` 是全局口径（`src/octop_browser/session.py:327`、`:840`、`src/octop_browser/actions/js_eval.py:49`），新增输出动作必须沿用，否则 `metrics_summary()` 的 `total_estimated_tokens` 失真。
- `dom_nodes_scanned` 当前是固定占位值（`src/octop_browser/actions/interact.py:12-18` 写死 1，多数 `src/octop_browser/session.py` 动作写死 0），不要把它当作真实扫描规模做业务判断。

以上字段与读写方 100% 取自当前工作树字面源码；对外导出清单见 [Python API 契约](../../contracts/api/python-api.md)，字段总览见 [核心数据模型总览](index.md)，修改前须按 `路径:行号` 回读核验。
