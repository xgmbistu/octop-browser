---
kind: domain-model
scope: tool-result
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/session.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/dom/refs.py]
symbols: [ToolResult, ActionMetrics, TabInfo, RefCache, _format_result]
upstream: [business/domain-models/index.md]
downstream: [business/wf-browser-action.md, contracts/api-reference.md]
---

# 工具返回模型：`ToolResult` / `ActionMetrics` / `TabInfo`

三个 Pydantic 模型定义于 `src/octop_browser/models.py:10-42`，是所有浏览器动作、CLI 输出与 MCP 响应的统一数据契约。本页逐字段记录类型、默认值与消费方式。

## 1. 实体与存储关系图

```mermaid
erDiagram
    TOOL_RESULT ||--|| ACTION_METRICS : "metrics"
    TOOL_RESULT ||--o| TAB_INFO : "metadata.tabs"
    DOM_BUILDER ||--o| REF_CACHE : "stores ref to nodeId"
    SESSION ||--o{ TOOL_RESULT : "returns"
```

`ToolResult` 不落盘，仅在内存与进程间（CLI stdout / MCP TextContent）传递；`RefCache` 是配套的短生命周期映射（`src/octop_browser/dom/refs.py:6-29`）。

## 2. 精确字段字典（Exact Schema Dictionary）

### `ActionMetrics`（`src/octop_browser/models.py:10-17`）

| 字段 | 类型 | 必填 / 默认值 | 业务约束 | 定义/校验源码锚点 |
|---|---|---|---|---|
| `action` | `str` | 必填 | 动作名字面量，如 `dom_tree`/`click`/`screenshot` | `src/octop_browser/models.py:13` |
| `duration_ms` | `int` | 必填 | `int((time.monotonic() - start) * 1000)` | `src/octop_browser/session.py:330` |
| `dom_nodes_scanned` | `int` | 必填 | 交互类动作填 `1`（`src/octop_browser/actions/interact.py:16`），其余多填 `0` | `src/octop_browser/models.py:15` |
| `estimated_tokens` | `int` | 必填 | 文本类动作按 `len(content) // 4`，导航类固定 `20`，交互类固定 `10` | `src/octop_browser/session.py:327`, `src/octop_browser/actions/navigate.py:21`, `src/octop_browser/actions/interact.py:17` |
| `screenshot_size_kb` | `int` | 默认 `0` | 仅截图动作写 `len(img_bytes)//1024` | `src/octop_browser/actions/capture.py:225` |

### `ToolResult`（`src/octop_browser/models.py:20-33`）

| 字段 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点 |
|---|---|---|---|---|
| `success` | `bool` | 必填 | `False` 表示失败，必须配合 `error` | `src/octop_browser/models.py:29` |
| `content` | `str | dict[str, object]` | 必填 | 主载荷：DOM 文本、截图绝对路径、JS 返回值、标签列表文本 | `src/octop_browser/models.py:30` |
| `error` | `str | None` | 默认 `None` | 失败原因；成功时应为 `None` | `src/octop_browser/models.py:31` |
| `metrics` | `ActionMetrics` | 必填 | 每次调用必有，错误路径也构造零值指标 | `src/octop_browser/models.py:32`, `src/octop_browser/tool_interface.py:46-54` |
| `metadata` | `dict[str, object] | None` | 默认 `None` | 旁路结构化数据：截图 `path/url/title/full_page/element_ref/width/height/size_kb`；`list_tabs` 的 `tabs[]`；`new_tab` 的 `target_id` | `src/octop_browser/models.py:33`, `src/octop_browser/actions/capture.py:206-215`, `src/octop_browser/session.py:846-857` |

### `TabInfo`（`src/octop_browser/models.py:36-42`）

| 字段 | 类型 | 必填 / 默认值 | 业务约束 | 定义/校验源码锚点 |
|---|---|---|---|---|
| `tab_id` | `str` | 必填 | CDP target id | `src/octop_browser/models.py:39` |
| `url` | `str` | 必填 | 缺失时为 `""` | `src/octop_browser/session.py:823` |
| `title` | `str` | 必填 | 缺失时为 `""` | `src/octop_browser/session.py:824` |
| `active` | `bool` | 必填 | 等于当前 `active_id`，失效时回退首个页面 | `src/octop_browser/session.py:825`, `src/octop_browser/session.py:814-819` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 载体 | 写入方 | 读取方 | 机制 |
|---|---|---|---|
| 进程内 `ToolResult` | `BrowserSession._record` 前的各动作（`src/octop_browser/session.py:334`, `:528` 等） | `browser_tool` 直接返回（`src/octop_browser/tool_interface.py:182`） | 函数调用 |
| CLI stdout/stderr | `_format_result` (`src/octop_browser/cli.py:502-511`) | 调用方 shell / 脚本 | 成功写 stdout，失败写 stderr（`src/octop_browser/cli.py:532-534`） |
| MCP `TextContent` | `call_tool` (`src/octop_browser/mcp_server.py:476-479`) | MCP 客户端 | 失败文本前缀 `ERROR: ` |
| `RefCache._refs` | `DOMBuilder._walk` (`src/octop_browser/dom/builder.py:230`) | `click`/`hover`/`select`/`screenshot` 的目标解析 | 导航时全清（`src/octop_browser/actions/navigate.py:28`） |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增 `ToolResult` 字段：改 `src/octop_browser/models.py:20-33` → 所有构造点需显式或默认赋值 → 更新 CLI JSON 输出（`src/octop_browser/cli.py:505`）与 [入向接口参考](../../contracts/api-reference.md)。
- 调整 `estimated_tokens` 算法：影响 `session.metrics_summary()`（`src/octop_browser/session.py:875-881`）与 Hook `after_action` 载荷，需同步 `tests/unit/test_models.py`、`tests/unit/test_hooks.py`。
- 修改 `metadata` 键集合：截图与标签页两类消费者都要检查，参见 [CDP 契约](../../integrations/downstream/chrome-cdp.md) 的截图解包表。
