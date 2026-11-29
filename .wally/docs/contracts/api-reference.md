---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/__init__.py, src/octop_browser/tool_interface.py]
symbols: [_build_parser, _TOOLS, call_tool, browser_tool, main]
upstream: [INDEX.md]
downstream: [contracts/api/cli.md, contracts/api/mcp.md, contracts/api/python-sdk.md, contracts/error-codes.md]
---

# 入向接口契约全集（CLI / MCP / Python SDK）

本仓不提供 HTTP REST 服务，对外暴露三类入向接口：33 个 CLI 命令、25 个 MCP Tool、12 个包级导出符号，共 70 项。三类接口最终都汇聚到 `browser_tool`（`src/octop_browser/tool_interface.py:91`）。因接口总数超过 20，本页保留公共协议与主清单，逐接口参数字典分拆至 [CLI](api/cli.md)、[MCP](api/mcp.md)、[Python SDK](api/python-sdk.md)。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 鉴权 | 无内建用户鉴权；CLI 靠本地进程权限，MCP 默认 stdio，SSE 模式靠宿主网络策略（`MCP_HOST` 默认 `0.0.0.0`） | `src/octop_browser/mcp_server.py:491-499` |
| 统一结果包络 | `ToolResult(success/content/error/metrics/metadata)`，所有动作一致 | `src/octop_browser/models.py:20-33` |
| CLI 输出 | `--json` 输出完整 `model_dump(mode="json")`；否则文本/JSON 化 content；失败写 stderr 且退出码 1 | `src/octop_browser/cli.py:502-534` |
| MCP 输出 | 每项结果为 `TextContent`；失败文本以 `ERROR: ` 开头 | `src/octop_browser/mcp_server.py:476-479` |
| 动作白名单 | 20 个合法 action，非法动作返回 `Unknown action` 错误结果 | `src/octop_browser/tool_interface.py:20-43`, `:120-123` |
| 会话复用 | 按 `profile` 名复用；`headless`/`mode`/`urls` 仅首次创建生效 | `src/octop_browser/tool_interface.py:57-68` |

## 2. 全量入向接口路由总表

### 2.1 CLI 命令（33 项，定义于 `src/octop_browser/cli.py:96-404`）

| 分组 | 命令 | Handler / 分支 | 源码锚点 |
|---|---|---|---|
| 安装 | `install-browser` | `main` | `src/octop_browser/cli.py:637` |
| 导航 | `navigate` | `_run_action` | `src/octop_browser/cli.py:141`, `:514` |
| 导航 | `open` | `_run_action`（动作强制 `list_tabs`） | `src/octop_browser/cli.py:147`, `:520` |
| 页面 | `dom-tree` | `_run_action` | `src/octop_browser/cli.py:167` |
| 页面 | `screenshot` | `_run_action` | `src/octop_browser/cli.py:188` |
| 交互 | `click` | `_run_action` | `src/octop_browser/cli.py:201` |
| 交互 | `type` | `_run_action` | `src/octop_browser/cli.py:212` |
| 交互 | `fill` | `_run_action` | `src/octop_browser/cli.py:221` |
| 交互 | `press` | `_run_action` | `src/octop_browser/cli.py:230` |
| 页面 | `wait` | `_run_action` | `src/octop_browser/cli.py:236` |
| 交互 | `select` | `_run_action` | `src/octop_browser/cli.py:245` |
| 页面 | `scroll` | `_run_action` | `src/octop_browser/cli.py:254` |
| 交互 | `hover` | `_run_action` | `src/octop_browser/cli.py:263` |
| 页面 | `eval-js` | `_run_action` | `src/octop_browser/cli.py:269` |
| 历史 | `go-back` | `_run_action` | `src/octop_browser/cli.py:275` |
| 历史 | `go-forward` | `_run_action` | `src/octop_browser/cli.py:275` |
| 历史 | `reload` | `_run_action` | `src/octop_browser/cli.py:275` |
| 标签 | `new-tab` | `_run_action` | `src/octop_browser/cli.py:285` |
| 标签 | `switch-tab` | `_run_action` | `src/octop_browser/cli.py:290` |
| 标签 | `close-tab` | `_run_action` | `src/octop_browser/cli.py:295` |
| 标签 | `list-tabs` | `_run_action` | `src/octop_browser/cli.py:300` |
| 生命周期 | `close-session` | `_run_action` | `src/octop_browser/cli.py:305` |
| 录制 | `record doctor` | `_run_record` | `src/octop_browser/cli.py:323` |
| 录制 | `record daemon-start` | `_run_record` | `src/octop_browser/cli.py:327` |
| 录制 | `record daemon-stop` | `_run_record` | `src/octop_browser/cli.py:332` |
| 录制 | `record status` | `_run_record` | `src/octop_browser/cli.py:337` |
| 录制 | `record stop` | `_run_record` | `src/octop_browser/cli.py:340` |
| 录制 | `record start` | `_run_record` | `src/octop_browser/cli.py:346` |
| 录制 | `record list` | `_run_record` | `src/octop_browser/cli.py:368` |
| 录制 | `record show` | `_run_record` | `src/octop_browser/cli.py:371` |
| 录制 | `record generate-steps` | `_run_record` | `src/octop_browser/cli.py:377` |
| 录制 | `record generate-skill` | `_run_record` | `src/octop_browser/cli.py:383` |
| 回放 | `replay run` | `_run_replay` | `src/octop_browser/cli.py:393` |

### 2.2 MCP Tools（25 项，定义于 `src/octop_browser/mcp_server.py:24-347`）

| 分组 | Tool 名 | 分发方式 | 源码锚点 |
|---|---|---|---|
| 浏览器动作 | `browser_navigate` | `_ACTION_MAP` → `browser_tool` | `src/octop_browser/mcp_server.py:25`, `:350` |
| 浏览器动作 | `browser_dom_tree` | 同上 | `src/octop_browser/mcp_server.py:37`, `:351` |
| 浏览器动作 | `browser_screenshot` | 同上 | `src/octop_browser/mcp_server.py:52`, `:352` |
| 浏览器动作 | `browser_click` | 同上 | `src/octop_browser/mcp_server.py:76`, `:353` |
| 浏览器动作 | `browser_type` | 同上 | `src/octop_browser/mcp_server.py:90`, `:354` |
| 浏览器动作 | `browser_eval_js` | 同上 | `src/octop_browser/mcp_server.py:104`, `:355` |
| 浏览器动作 | `browser_fill` | 同上 | `src/octop_browser/mcp_server.py:116`, `:356` |
| 浏览器动作 | `browser_press` | 同上 | `src/octop_browser/mcp_server.py:130`, `:357` |
| 浏览器动作 | `browser_wait` | 同上 | `src/octop_browser/mcp_server.py:142`, `:358` |
| 浏览器动作 | `browser_new_tab` | 同上 | `src/octop_browser/mcp_server.py:241`, `:359` |
| 浏览器动作 | `browser_switch_tab` | 同上 | `src/octop_browser/mcp_server.py:252`, `:360` |
| 浏览器动作 | `browser_close_tab` | 同上 | `src/octop_browser/mcp_server.py:264`, `:361` |
| 浏览器动作 | `browser_list_tabs` | 同上 | `src/octop_browser/mcp_server.py:275`, `:362` |
| 浏览器动作 | `browser_close_session` | 同上 | `src/octop_browser/mcp_server.py:285`, `:363` |
| 特殊 | `browser_open` | `urls` → `browser_tool("list_tabs", urls=...)` | `src/octop_browser/mcp_server.py:304`, `:464-473` |
| 录制 | `browser_record_doctor` | `RecordController.doctor` | `src/octop_browser/mcp_server.py:156`, `:395` |
| 录制 | `browser_record_start` | `ensure_daemon` + `send_request` | `src/octop_browser/mcp_server.py:164`, `:400` |
| 录制 | `browser_record_stop` | `send_request` | `src/octop_browser/mcp_server.py:176`, `:415` |
| 录制 | `browser_record_status` | `send_request` | `src/octop_browser/mcp_server.py:188`, `:425` |
| 录制 | `browser_record_list` | `RecordingStore.list_recordings` | `src/octop_browser/mcp_server.py:193`, `:428` |
| 录制 | `browser_record_show` | `RecordingStore.recording_summary` | `src/octop_browser/mcp_server.py:198`, `:437` |
| 录制 | `browser_record_generate_steps` | `RecordController.generate_steps` | `src/octop_browser/mcp_server.py:207`, `:443` |
| 录制 | `browser_record_generate_skill` | `RecordController.generate_skill` | `src/octop_browser/mcp_server.py:216`, `:446` |
| 回放 | `browser_replay_run` | `ReplayRunner.run` | `src/octop_browser/mcp_server.py:228`, `:451` |
| 安装 | `install_browser` | `_handle_install_browser` | `src/octop_browser/mcp_server.py:332`, `:393` |

### 2.3 Python SDK 导出（12 项，定义于 `src/octop_browser/__init__.py:15-28`）

| 符号 | 类型 | 源码锚点 |
|---|---|---|
| `BrowserSession` | class | `src/octop_browser/__init__.py:11`, `src/octop_browser/session.py:174` |
| `browser_tool` | async fn | `src/octop_browser/__init__.py:13`, `src/octop_browser/tool_interface.py:91` |
| `BrowserMode` | Literal 类型 | `src/octop_browser/__init__.py:9`, `src/octop_browser/mode.py:21` |
| `OctopSettings` | dataclass | `src/octop_browser/__init__.py:12`, `src/octop_browser/settings.py:109` |
| `settings` | 单例实例 | `src/octop_browser/__init__.py:12`, `src/octop_browser/settings.py:185` |
| `ToolResult` | Pydantic model | `src/octop_browser/__init__.py:10`, `src/octop_browser/models.py:20` |
| `ActionMetrics` | Pydantic model | `src/octop_browser/__init__.py:10`, `src/octop_browser/models.py:10` |
| `TabInfo` | Pydantic model | `src/octop_browser/__init__.py:10`, `src/octop_browser/models.py:36` |
| `InstallEvent` | TypedDict | `src/octop_browser/__init__.py:3-8`, `src/octop_browser/install.py:81` |
| `chromium_executable` | fn | `src/octop_browser/__init__.py:3-8`, `src/octop_browser/install.py:94` |
| `ensure_chromium` | fn | `src/octop_browser/__init__.py:3-8`, `src/octop_browser/install.py:280` |
| `install_chromium_stream` | async gen | `src/octop_browser/__init__.py:3-8`, `src/octop_browser/install.py:486` |

## 3. 分组契约索引

- [CLI 逐命令参数与退出码](api/cli.md)
- [MCP 逐工具 inputSchema 与调用分支](api/mcp.md)
- [Python SDK 逐导出签名与返回](api/python-sdk.md)
- 错误分支统一见 [错误码字典](error-codes.md)；参数到下游字典的映射见 [参数组装映射](../integrations/topology-and-mapping.md)。
