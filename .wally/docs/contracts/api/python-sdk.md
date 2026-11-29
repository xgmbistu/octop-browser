---
kind: api-contract
scope: python-sdk
status: draft
origin: generated
source_paths: [src/octop_browser/__init__.py, src/octop_browser/session.py, src/octop_browser/tool_interface.py, src/octop_browser/settings.py, src/octop_browser/install.py]
symbols: [BrowserSession, browser_tool, OctopSettings, settings, BrowserMode, chromium_executable, ensure_chromium, install_chromium_stream]
upstream: [contracts/api-reference.md]
downstream: [business/domain-models/tool-result.md, contracts/configuration.md]
---

# Python SDK 精确契约（12 项导出）

`from octop_browser import ...` 可导入 12 个符号，定义于 `src/octop_browser/__init__.py:3-13`（`__all__` 见 `:15-28`）。本页给出每个导出的签名、返回与约束。

## 1. 导出符号与签名表

| 符号 | 类型 | 签名 / 关键参数 | 返回值 | 源码锚点 |
|---|---|---|---|---|
| `BrowserSession` | class | `await BrowserSession.create(profile="default", headless=None, mode=None, urls=None, profile_manager=None, settings=None)` | `BrowserSession` | `src/octop_browser/session.py:198-250` |
| `browser_tool` | async fn | `browser_tool(action, profile="default", headless=None, mode=None, urls=None, **kwargs)` | `ToolResult` | `src/octop_browser/tool_interface.py:91-212` |
| `BrowserMode` | `Literal` | `"auto" | "headed" | "headless"` | 类型别名 | `src/octop_browser/mode.py:21` |
| `OctopSettings` | dataclass | `OctopSettings(**overrides)`，字段逐项从环境读默认值 | 配置实例 | `src/octop_browser/settings.py:109-180` |
| `settings` | 实例 | 模块级单例，`import` 时构造 | `OctopSettings` | `src/octop_browser/settings.py:185` |
| `ToolResult` | Pydantic model | `success/content/error/metrics/metadata` | 结果包络 | `src/octop_browser/models.py:20-33` |
| `ActionMetrics` | Pydantic model | `action/duration_ms/dom_nodes_scanned/estimated_tokens/screenshot_size_kb` | 指标 | `src/octop_browser/models.py:10-17` |
| `TabInfo` | Pydantic model | `tab_id/url/title/active` | 标签信息 | `src/octop_browser/models.py:36-42` |
| `InstallEvent` | TypedDict | `log/done/success/error`，前两者互斥 | 安装事件 | `src/octop_browser/install.py:81-91` |
| `chromium_executable` | fn | `chromium_executable()` | `str | None`（Playwright 缓存中的二进制路径） | `src/octop_browser/install.py:94-100` |
| `ensure_chromium` | fn | `ensure_chromium(quiet=True)` | `bool`（验证通过为真） | `src/octop_browser/install.py:280-369` |
| `install_chromium_stream` | async gen | `install_chromium_stream(is_disconnected=None)` | `AsyncGenerator[InstallEvent, None]` | `src/octop_browser/install.py:486-620` |

## 2. `BrowserSession` 实例方法全集

| 方法 | 签名 | 返回 | 源码锚点 |
|---|---|---|---|
| `navigate` | `navigate(url: str)` | `ToolResult` | `src/octop_browser/session.py:262-270` |
| `go_back` / `go_forward` / `reload` | 无参 | `ToolResult` | `src/octop_browser/session.py:272-294` |
| `dom_tree` | `dom_tree(level: DOMLevel = "interactive")` | `ToolResult` | `src/octop_browser/session.py:300-346` |
| `screenshot` | `screenshot(crop=False, element_ref=None, full_page=False, path=None)` | `ToolResult`（content 为路径） | `src/octop_browser/session.py:348-371` |
| `click` | `click(ref=None, selector=None, x=None, y=None)` | `ToolResult` | `src/octop_browser/session.py:377-394` |
| `type` / `fill` | `(text, ref=None, selector=None)` | `ToolResult` | `src/octop_browser/session.py:396-434` |
| `press` | `press(key: str)` | `ToolResult` | `src/octop_browser/session.py:436-440` |
| `select` | `select(value, ref=None, selector=None)` | `ToolResult` | `src/octop_browser/session.py:442-460` |
| `scroll` | `scroll(direction="down", amount=300)` | `ToolResult` | `src/octop_browser/session.py:462-471` |
| `hover` | `hover(ref: str)` | `ToolResult` | `src/octop_browser/session.py:473-479` |
| `eval_js` | `eval_js(expression: str)` | `ToolResult` | `src/octop_browser/session.py:485-489` |
| `wait` | `wait(url_contains=None, text=None, selector=None, timeout_ms=10000)` | `ToolResult` | `src/octop_browser/session.py:491-557` |
| `new_tab` | `new_tab(url=None, force_new=False)` | `ToolResult`（metadata.target_id） | `src/octop_browser/session.py:563-649` |
| `switch_tab` / `close_tab` | `(tab_id)` / `(tab_id=None)` | `ToolResult` | `src/octop_browser/session.py:735-797` |
| `list_tabs` | `list_tabs()` | `ToolResult`（metadata.tabs） | `src/octop_browser/session.py:799-869` |
| `metrics_summary` | `metrics_summary()` | `dict`（total_actions/total_duration_ms/total_estimated_tokens/errors） | `src/octop_browser/session.py:875-881` |
| `close` | `close(kill=False)` | `None` | `src/octop_browser/session.py:887-889` |
| `on` | `on(event)` 装饰器 | 注册 `before_action/after_action/action_error/page_navigated` 回调 | `src/octop_browser/hooks.py:27-43` |

## 3. 使用约定与边界

- **异步上下文**：`BrowserSession.create` 为 async classmethod，支持 `async with await BrowserSession.create(...)`；`__aexit__` 调 `close()` 但不杀 Chrome（`src/octop_browser/session.py:252-256`）。
- **无状态调用**：`browser_tool` 按 profile 复用会话，action 必须是 `_KNOWN_ACTIONS` 成员（`src/octop_browser/tool_interface.py:20-43`），否则返回错误结果而非抛异常。
- **配置覆盖优先级**：显式 `settings=` > 环境变量 > 代码默认；模块级 `settings` 单例在 import 时固定，测试应新建 `OctopSettings()`（`src/octop_browser/settings.py:183-185`）。
- **Hook 行为**：回调可同步或异步，异常只记日志不影响动作（`src/octop_browser/hooks.py:45-53`）；`page_navigated` 被接受但当前不触发。
- **返回模型**：字段字典见 [工具返回模型](../../business/domain-models/tool-result.md)；配置项见 [配置手册](../configuration.md)。

## 4. 共变耦合与修改清单（Co-Change Playbook）

1. 新增导出：`__init__.py` 的 import 与 `__all__` 必须同步（`src/octop_browser/__init__.py:3-28`），否则 `from octop_browser import *` 不一致。
2. 修改 `BrowserSession.create` 参数：`browser_tool._get_or_create_session`（`src/octop_browser/tool_interface.py:57-68`）、CLI `_run_action`（`src/octop_browser/cli.py:514-534`）与 README 示例都要更新。
3. 修改 `ToolResult`/`ActionMetrics` 字段：所有构造点与 CLI JSON 输出（`src/octop_browser/cli.py:502-511`）同步，跑 `tests/unit/test_models.py`、`tests/unit/test_cli.py`。
4. 修改安装器导出签名：MCP `_handle_install_browser`（`src/octop_browser/mcp_server.py:372-388`）与 CLI `main`（`src/octop_browser/cli.py:637-643`）同步。
