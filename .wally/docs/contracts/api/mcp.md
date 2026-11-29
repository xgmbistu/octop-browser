---
kind: api-contract
scope: mcp-tools
status: draft
origin: generated
source_paths: [src/octop_browser/mcp_server.py]
symbols: [_TOOLS, _ACTION_MAP, list_tools, call_tool, _main]
upstream: [contracts/api-reference.md]
downstream: [contracts/error-codes.md, integrations/downstream/record-daemon-ipc.md]
---

# MCP Tool 精确契约（25 项）

接口全集见 [入向接口总表](../api-reference.md)。全部 Tool 在 `_TOOLS` 列表中静态声明（`src/octop_browser/mcp_server.py:24-347`），经 `list_tools` 返回（`:367-369`）；调用统一进 `call_tool(name, arguments)`（`:391-479`）。传输默认为 stdio，`MCP_PORT` 存在时切 SSE（`:482-530`）。

## 1. 浏览器动作工具（15 项）

| Tool 名 | 必填参数 | 可选参数（默认值） | 映射动作 | 源码锚点 |
|---|---|---|---|---|
| `browser_navigate` | `url` | `profile=default` | `navigate` | `src/octop_browser/mcp_server.py:25-36`, `:350` |
| `browser_dom_tree` | 无 | `level` 枚举 `minimal/interactive/full/structured`（`interactive`）, `profile` | `dom_tree` | `src/octop_browser/mcp_server.py:37-51`, `:351` |
| `browser_screenshot` | 无 | `profile`, `element_ref`, `full_page=false`, `path` | `screenshot` | `src/octop_browser/mcp_server.py:52-75`, `:352` |
| `browser_click` | 无 | `ref`, `selector`, `x`, `y`, `profile` | `click` | `src/octop_browser/mcp_server.py:76-89`, `:353` |
| `browser_type` | `text` | `ref`, `selector`, `profile` | `type` | `src/octop_browser/mcp_server.py:90-103`, `:354` |
| `browser_eval_js` | `expression` | `profile` | `eval_js` | `src/octop_browser/mcp_server.py:104-115`, `:355` |
| `browser_fill` | `text` | `ref`, `selector`, `profile` | `fill` | `src/octop_browser/mcp_server.py:116-129`, `:356` |
| `browser_press` | `key` | `profile` | `press` | `src/octop_browser/mcp_server.py:130-141`, `:357` |
| `browser_wait` | 无 | `url_contains`, `text`, `selector`, `timeout_ms=10000`, `profile` | `wait` | `src/octop_browser/mcp_server.py:142-155`, `:358` |
| `browser_new_tab` | 无 | `url`, `profile` | `new_tab` | `src/octop_browser/mcp_server.py:241-251`, `:359` |
| `browser_switch_tab` | `tab_id` | `profile` | `switch_tab` | `src/octop_browser/mcp_server.py:252-263`, `:360` |
| `browser_close_tab` | 无 | `tab_id`, `profile` | `close_tab` | `src/octop_browser/mcp_server.py:264-274`, `:361` |
| `browser_list_tabs` | 无 | `profile` | `list_tabs` | `src/octop_browser/mcp_server.py:275-284`, `:362` |
| `browser_close_session` | 无 | `profile`, `kill=false` | `close_session` | `src/octop_browser/mcp_server.py:285-303`, `:363` |
| `browser_open` | `urls`（array） | `profile`, `mode` 枚举 `auto/headed/headless` 默认 `auto` | 特判：`list_tabs` + `urls` | `src/octop_browser/mcp_server.py:304-331`, `:464-473` |

`browser_open` 的特判链路：取 `urls`/`mode`/`profile` 后调 `browser_tool(action="list_tabs", urls=..., mode=...)`，首次创建会话时由 `BrowserSession.create` 逐个开标签（第一个 navigate，其余 `new_tab(force_new=True)`，`src/octop_browser/session.py:240-248`）；若会话已存在则由 `browser_tool` 补开（`src/octop_browser/tool_interface.py:170-177`）。

## 2. 录制工具（8 项）

| Tool 名 | 参数 | 调用链 | 源码锚点 |
|---|---|---|---|
| `browser_record_doctor` | `profile=default` | `RecordController().doctor(profile)` | `src/octop_browser/mcp_server.py:156-163`, `:395-399` |
| `browser_record_start` | `profile=default`, `name`, `privacy=mask-sensitive` | `ensure_daemon()` → `send_request({"command":"start",...})` | `src/octop_browser/mcp_server.py:164-175`, `:400-414` |
| `browser_record_stop` | `recording_id`, `name`, `generate_steps=true` | `send_request({"command":"stop",...})` | `src/octop_browser/mcp_server.py:176-187`, `:415-424` |
| `browser_record_status` | 无 | `send_request({"command":"status"})` | `src/octop_browser/mcp_server.py:188-192`, `:425-427` |
| `browser_record_list` | 无 | `RecordingStore().list_recordings()` | `src/octop_browser/mcp_server.py:193-197`, `:428-436` |
| `browser_record_show` | `recording_id`（必填） | `RecordingStore().recording_summary(...)` | `src/octop_browser/mcp_server.py:198-206`, `:437-442` |
| `browser_record_generate_steps` | `recording_id`（必填） | `RecordController().generate_steps(...)` | `src/octop_browser/mcp_server.py:207-215`, `:443-445` |
| `browser_record_generate_skill` | `recording_id`（必填）, `name` | `RecordController().generate_skill(..., skill_name=name)` | `src/octop_browser/mcp_server.py:216-227`, `:446-450` |

## 3. 回放与安装工具（2 项）

| Tool 名 | 参数 | 调用链 | 源码锚点 |
|---|---|---|---|
| `browser_replay_run` | `recording_id`（必填）, `profile=default`, `inputs`（object） | `ReplayRunner().run(recording_id, profile, inputs or {})` | `src/octop_browser/mcp_server.py:228-240`, `:451-457` |
| `install_browser` | 无 | `_handle_install_browser()` 聚合 `install_chromium_stream()` 事件 | `src/octop_browser/mcp_server.py:332-346`, `:372-388` |

## 4. 响应、错误与传输约定

| 维度 | 精确规则 | 源码锚点 |
|---|---|---|
| 成功响应 | `ToolResult.content` 为 str 直接返回，否则 `str(content)` | `src/octop_browser/mcp_server.py:476` |
| 失败响应 | 文本前加 `ERROR: ` + `ToolResult.error` | `src/octop_browser/mcp_server.py:477-478` |
| 未知工具 | 返回文本 `Unknown tool: <name>` | `src/octop_browser/mcp_server.py:459-461` |
| 安装结果 | `OK` 或 `FAILED: <error>` 加换行加聚合日志；无日志填 `(no output)` | `src/octop_browser/mcp_server.py:386-388` |
| stdio 传输 | `async with stdio_server()` → `app.run(...)` | `src/octop_browser/mcp_server.py:526-530` |
| SSE 传输 | `MCP_PORT` 设置时注册 `/sse` 与 `/messages/` POST 路由，host 取 `MCP_HOST`（默认 `0.0.0.0`） | `src/octop_browser/mcp_server.py:491-525` |
| 配置注入 | 环境变量走客户端 `mcpServers.<name>.env`，不写入 Tool `inputSchema` | `CODEBUDDY.md` 配置节 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增 Tool：`_TOOLS` 加 `Tool` → `call_tool` 加分支或 `_ACTION_MAP` 登记 → 同步 [入向接口总表](../api-reference.md) 与 `tests/unit/test_mcp_server.py`。
2. 修改 `inputSchema`：参数必须能被 `browser_tool(**arguments)` 接受，否则返回 `Invalid parameters` 错误结果（`src/octop_browser/tool_interface.py:183-184`）。
3. 修改错误前缀：客户端可能依赖 `ERROR: ` 判定，改动需评估兼容性。
4. 修改传输层：stdio 与 SSE 两条路径均需验证；SSE 依赖可选包 `uvicorn`/`starlette`，未安装时运行时导入失败。
