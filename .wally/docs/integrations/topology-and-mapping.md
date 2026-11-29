---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py]
symbols: [_action_kwargs, browser_tool, _resolve_coords, _resolve_path, _on_binding_called]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/chrome-cdp.md, integrations/downstream/record-daemon-ipc.md]
---

# 上下游参数组装与字段映射矩阵

本页追踪「入向 DTO → 中间转换 → 出向字典键」的变形规则。本仓无云 API 信封，入向参数经 CLI/MCP 归一化后进入 `browser_tool(**kwargs)`，再被各动作拆成 CDP 命令字典、截图路径字典或 IPC 请求字典。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口 | 主编排函数 | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| CLI `navigate`/MCP `browser_navigate` | `_action_kwargs` (`src/octop_browser/cli.py:426-499`) → `browser_tool` (`src/octop_browser/tool_interface.py:91`) | `get_or_create_session` → `BrowserSession.navigate` → `nav_actions.navigate` → `Page.navigate` | 未知 action 或建会话失败即返回错误结果，不触达 CDP |
| CLI `click` / MCP `browser_click` | `_resolve_coords` (`src/octop_browser/actions/interact.py:32-60`) | `ref → RefCache.lookup → DOM.getBoxModel`；`selector → DOM.getDocument → DOM.querySelector → DOM.getBoxModel`；`(x,y)` 直用 → `Input.dispatchMouseEvent ×2` | 目标三缺或 ref/selector 未命中立即抛错短路 |
| CLI `screenshot` / MCP `browser_screenshot` | `capture.screenshot` (`src/octop_browser/actions/capture.py:87-228`) | `element_ref → DOM.getBoxModel` 或 `full_page → Page.getLayoutMetrics` → `Page.captureScreenshot` → `_resolve_path` → 写盘 → `_page_context` | base64 为空返回失败，不落盘 |
| CLI `record start` / MCP `browser_record_start` | `_run_record` (`src/octop_browser/cli.py:557-585`) / `call_tool` (`src/octop_browser/mcp_server.py:400-414`) | `ensure_daemon` → `send_request(start)` → `RecordController.start_in_process` → `Runtime.addBinding` + 注入脚本 | 守护进程不可达或已有活动会话即返回 `ok=False` |
| CLI `replay run` / MCP `browser_replay_run` | `ReplayRunner.run` (`src/octop_browser/record/replay.py:25`) | `read_steps` → 逐步骤 `match_target` → `browser_tool` → `_run_verification` → `_write_report` | 任一步失败即取证并 break；无可执行步骤判失败 |

## 2. 核心场景入向 → 出向字段级映射矩阵

### 场景 A：CLI 参数 → `browser_tool` kwargs

| 上游入参字段路径 | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 出向参数键路径 | 组装源码锚点 |
|---|---|---|---|---|
| `--profile` | argparse 默认 `"default"` | 全部 `browser_tool` 调用 | `profile: str` | `src/octop_browser/cli.py:57-61` |
| `--headed`/`--headless`/`--auto` | 互斥组，默认 `None` | `BrowserSession.create` | `mode: BrowserMode | None` | `src/octop_browser/cli.py:70-93`, `src/octop_browser/cli.py:517` |
| `click --ref`/`--selector`/`--xy` | 互斥分组；`--xy` 拆为 `x`,`y` | `browser_tool("click")` | `ref`/`selector`/`x`/`y` | `src/octop_browser/cli.py:202-207`, `src/octop_browser/cli.py:444-450` |
| `wait --timeout-ms` | 默认 `10000` | `BrowserSession.wait` | `timeout_ms: int` | `src/octop_browser/cli.py:240`, `src/octop_browser/cli.py:472` |
| `open urls...` | `nargs="+"` 列表；动作强制改为 `list_tabs` | `browser_tool("list_tabs", urls=...)` | `urls: list[str]` | `src/octop_browser/cli.py:157-162`, `src/octop_browser/cli.py:520-524` |
| `close-session --kill` | `store_true` → 仅真时写入 kwargs | `browser_tool("close_session")` | `kill: bool` | `src/octop_browser/cli.py:312-316`, `src/octop_browser/cli.py:494-496` |

### 场景 B：`browser_tool` kwargs → CDP 命令字典

| 上游入参字段 | 转换/校验/默认值注入逻辑 | 目标 CDP 命令 | 出向字典精确 Key 路径 | 组装源码锚点 |
|---|---|---|---|---|
| `url` (`str`) | 原样透传；导航前清 `RefCache` | `Page.navigate` | `params.url` | `src/octop_browser/actions/navigate.py:28`, `:37` |
| `ref` (`str`) | `RefCache.lookup(ref)` → `node_id`；未命中抛错 | `DOM.getBoxModel` / `DOM.resolveNode` | `params.nodeId` | `src/octop_browser/actions/interact.py:41-45`, `:236-239` |
| `selector` (`str`) | `DOM.getDocument(depth=0)` 取 root → `DOM.querySelector` | `DOM.querySelector` | `params.nodeId`, `params.selector` | `src/octop_browser/actions/interact.py:48-52` |
| `text` (`str`，type/fill) | 逐字符 `Input.dispatchKeyEvent(type="char")` | `Input.dispatchKeyEvent` | `params.type`, `params.text` | `src/octop_browser/actions/interact.py:103-104`, `:197-198` |
| `value` (`str`，select) | 注入 `Runtime.callFunctionOn` 函数体并作为 `arguments[0].value` | `Runtime.callFunctionOn` | `params.objectId`, `params.functionDeclaration`, `params.arguments[0].value`, `params.returnByValue` | `src/octop_browser/actions/interact.py:243-257` |
| `expression` (`str`，eval_js) | 原样透传并加 `awaitPromise` | `Runtime.evaluate` | `params.expression`, `params.returnByValue`, `params.awaitPromise` | `src/octop_browser/actions/js_eval.py:19-26` |
| `full_page` / `element_ref` / `path` | 路径相对时拼到 `cfg.screenshots_dir`；裁剪时算 bbox 或 cssContentSize | `Page.captureScreenshot` | `params.format`, `params.clip.{x,y,width,height,scale}`, `params.captureBeyondViewport` | `src/octop_browser/actions/capture.py:46-59`, `:125-168` |
| `cfg.viewport_width/height` | `max(int(...), 1)` | `Emulation.setDeviceMetricsOverride` | `params.width`, `params.height`, `params.deviceScaleFactor`, `params.mobile` | `src/octop_browser/session.py:83-94` |

### 场景 C：入向参数 → 录制守护进程 IPC 请求字典

| 上游入参字段路径 | 转换逻辑 | 目标 command | 出向字典键路径 | 组装源码锚点 |
|---|---|---|---|---|
| `record start --privacy` | argparse choices 校验 | `start` | `privacy: str` | `src/octop_browser/cli.py:361-366`, `src/octop_browser/cli.py:582`；守护进程解包见 `src/octop_browser/record/recorder.py:350-395` |
| `record start --profile` | 默认 `"default"` | `start` | `profile: str` | `src/octop_browser/cli.py:353`, `src/octop_browser/cli.py:580` |
| `record stop --no-generate-steps` | 布尔取反 | `stop` | `generate_steps: bool` | `src/octop_browser/cli.py:343`, `src/octop_browser/cli.py:553` |
| MCP `inputs` (object) | `arguments.get("inputs") or {}` | `browser_replay_run`（非 IPC，直调） | `inputs: dict[str,str]` | `src/octop_browser/mcp_server.py:452-456` |

### 场景 D：下游返回 → 本仓对象 / 上游出参回填

| 下游返回键路径 | 判空/兜底/格式转换逻辑 | 回填目标字段路径 | 解包源码锚点 |
|---|---|---|---|
| `result["errorText"]` (`str`) | 非空即失败 | `ToolResult.error` | `src/octop_browser/actions/navigate.py:38-45` |
| `doc["root"]["nodeId"]` (`int`) | 直接取 | `DOMBuilder` 的根节点 | `src/octop_browser/session.py:307` |
| `model["content"]` (8 点数组) | 中心点 `(c0+c4)/2, (c1+c5)/2` | `click` 的 `(cx,cy)` | `src/octop_browser/actions/interact.py:24-29` |
| `result["data"]` (base64) | 空串判失败；解码写盘 | `ToolResult.content` = 路径；`metadata.path/size_kb` | `src/octop_browser/actions/capture.py:170-187`, `:206-215` |
| `cssContentSize` / `contentSize` | 优先新字段，缺失回退旧字段 | `clip.width/height` | `src/octop_browser/actions/capture.py:157-159` |
| `result["result"]["value"]` (JS) | dict 直接用，其余 `json.dumps`，`None` → `"null"` | `ToolResult.content` | `src/octop_browser/actions/js_eval.py:41-48` |
| targets 数组 | 过滤 `type=="page"`；粘性 id 优先 | `TabInfo[]` + `metadata.tabs` | `src/octop_browser/session.py:810-857` |
| IPC `active` 字典 | 直接 `str()` 化返回文本 | MCP `TextContent` | `src/octop_browser/mcp_server.py:395-399` |

## 3. 通用字典拼装模式与共变修改清单（Co-Change Checklist）

- **公共信封构造器**：CDP 帧 `{"id": int, "method": str, "params": dict}`（`src/octop_browser/cdp/client.py:89-93`）；IPC 单行 JSON（`src/octop_browser/record/daemon.py:29-34`）；IPC 成功判定键为 `ok`（`:42`, `:80`）。
- **值来源规则**：配置类字段统一从 `cfg` / `settings` 取（`src/octop_browser/settings.py:128-180`），不得硬编码 host 或路径；`path` 类字段相对路径统一解析到 `cfg.screenshots_dir` 或 `base_dir`。
- **新增透传字段标准改动链**：
  1. 入向 Schema/argparse 新增字段（`src/octop_browser/cli.py:96-404` 或 `src/octop_browser/mcp_server.py:24-347`）
  2. 中间转换函数提取并映射键名/类型（`src/octop_browser/cli.py:426-499`）
  3. 动作方法签名接收并写入出向字典（`src/octop_browser/session.py:377` 等）
  4. 若需回显，更新结果构造与 metadata（`src/octop_browser/models.py:20-33`）
  5. 更新下游契约页与 Mock 单测，跑 `make all`
- **相关页**：出向完整字典见 [chrome-cdp](downstream/chrome-cdp.md)、[chrome-debug-http](downstream/chrome-debug-http.md)、[playwright-installer](downstream/playwright-installer.md)、[record-daemon-ipc](downstream/record-daemon-ipc.md)。
