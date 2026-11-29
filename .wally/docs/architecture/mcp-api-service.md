---
kind: component
scope: mcp-api-service
status: draft
origin: generated
source_paths: [src/octop_browser/mcp_server.py]
symbols: [app, list_tools, call_tool, _TOOLS, _ACTION_MAP, _main, _handle_install_browser]
upstream: [contracts/api-reference.md, INDEX.md]
downstream: [integrations/downstream/record-daemon-ipc.md, integrations/downstream/playwright-installer.md]
---

# `mcp-api-service`（MCP 协议接入组件）

`mcp_server.py` 把浏览器动作、录制/回放与安装器暴露为独立 MCP Tool，默认走 stdio，配置 `MCP_PORT` 时切换为 SSE HTTP。本页聚焦协议洋葱链、工具分发表与鉴权边界；逐工具 Schema 见 [入向接口参考](../contracts/api-reference.md)。

## 1. 请求处理洋葱链（Dispatch Call Tree）

```text
MCP Client (stdio | SSE /sse) -> src/octop_browser/mcp_server.py:482 _main()
  ├─ [transport] :491 MCP_PORT 未设 -> stdio_server() (:527-530)
  │              else -> Starlette Route("/sse") + Route("/messages/", POST) (:513-518)
  ├─ [list] :367 list_tools() -> 返回 _TOOLS 全量 24 项
  └─ [call] :392 call_tool(name, arguments)
       ├─ [branch 1] name=="install_browser" -> :372 _handle_install_browser() 流式安装
       ├─ [branch 2] name 以 browser_record_* 开头 -> :395-457 走 RecordController / send_request
       ├─ [branch 3] name=="browser_replay_run" -> :451 ReplayRunner.run()
       ├─ [branch 4] name=="browser_open" -> :464 特殊：urls -> browser_tool("list_tabs", urls=...)
       ├─ [map] :459 _ACTION_MAP.get(name) -> 动作名；未知 -> "Unknown tool: <name>"
       └─ [dispatch] :475 browser_tool(action=action, **arguments) -> TextContent
            └─ 失败时 :477 文本前缀 "ERROR: "
```

## 2. 路由分组与并发执行模型表

| 工具组 | 数量 | 鉴权级别 | 执行模式 | 下游落点 | 源码锚点 |
|---|---|---|---|---|---|
| 浏览器动作（`browser_navigate` 等 14 项） | 14 | 无内建鉴权（依赖 stdio 进程边界或宿主网络策略） | 协程直出，复用 `browser_tool` 会话 | [browser-session-engine](browser-session-engine.md) | `src/octop_browser/mcp_server.py:24-364` |
| 录制工具（`browser_record_*` 8 项） | 8 | 同上 | Unix socket 请求守护进程 | [record-daemon-ipc](../integrations/downstream/record-daemon-ipc.md) | `src/octop_browser/mcp_server.py:156-227`, `src/octop_browser/mcp_server.py:395-450` |
| 回放工具（`browser_replay_run`） | 1 | 同上 | 协程直出，逐步调 `browser_tool` | [WF-03](../business/wf-replay.md) | `src/octop_browser/mcp_server.py:228-240`, `src/octop_browser/mcp_server.py:451-457` |
| 安装工具（`install_browser`） | 1 | 同上 | async generator 收集日志后一次性返回 | [playwright-installer](../integrations/downstream/playwright-installer.md) | `src/octop_browser/mcp_server.py:332-346`, `src/octop_browser/mcp_server.py:372-388` |

SSE 模式的 host 来自 `MCP_HOST`（默认 `0.0.0.0`），端口来自 `MCP_PORT`（`src/octop_browser/mcp_server.py:491-499`）；本仓未实现 token 鉴权，部署时须由宿主网络策略限制访问。

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号 | 职责边界 |
|---|---|---|
| `src/octop_browser/mcp_server.py:22` | `app = Server("octop-browser")` | MCP server 实例 |
| `src/octop_browser/mcp_server.py:24-347` | `_TOOLS` | 全量 Tool 定义与 `inputSchema` |
| `src/octop_browser/mcp_server.py:349-364` | `_ACTION_MAP` | 工具名 → `browser_tool` 动作名映射 |
| `src/octop_browser/mcp_server.py:367-369` | `list_tools` | 工具发现入口 |
| `src/octop_browser/mcp_server.py:391-479` | `call_tool` | 统一调用入口与错误文本化 |
| `src/octop_browser/mcp_server.py:482-530` | `_main` | stdio / SSE 传输选择 |

## 4. 上下游调用关系

- **上游调用方**：任意 MCP 客户端；本地通过 `make mcp` 或 `python -m octop_browser.mcp_server` 启动（`Makefile:114-116`）。
- **下游被调模块**：仓内 [browser-session-engine](browser-session-engine.md)、`RecordController`、`ReplayRunner`、`RecordingStore`；外部系统详见 [集成总览](../integrations/index.md)。
- **协议注意**：MCP 工具各自独立 Schema，配置环境变量走客户端 `mcpServers.<name>.env`，不写入工具 `inputSchema`（见 `CODEBUDDY.md` 配置节）。

## 5. 共变耦合与新增接口清单（Co-Change Playbook）

1. 新增 MCP Tool：在 `_TOOLS` 写 `Tool(name, description, inputSchema)`（`src/octop_browser/mcp_server.py:24-347`）→ 若是浏览器动作，在 `_ACTION_MAP` 登记（`:349-364`）→ 在 `call_tool` 补特殊分支或直接复用 `browser_tool` → 同步 [入向接口参考](../contracts/api-reference.md) 与 `tests/unit/test_mcp_server.py`。
2. 修改工具参数 Schema：必须同步 `browser_tool` 的 `**kwargs` 接收能力，否则 `TypeError` 会被转成 `Invalid parameters` 错误结果（`src/octop_browser/tool_interface.py:183-184`）。
3. 修改传输层：stdio 与 SSE 两条路径都要验证；`MCP_PORT` 存在时若缺 `uvicorn`/`starlette` 会在运行时导入失败，须在文档中明确为可选依赖。
4. 错误输出约定：失败统一为 `ERROR: <error>`（`src/octop_browser/mcp_server.py:477-478`），改变前缀会破坏客户端解析。
