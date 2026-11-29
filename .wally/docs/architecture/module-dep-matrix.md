---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cdp/launcher.py, src/octop_browser/record/replay.py, src/octop_browser/install.py]
symbols: [browser_tool, BrowserSession.create, launch_or_attach, ReplayRunner.run, ensure_chromium]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md]
---

# 仓内模块依赖矩阵与影响面图谱

组件清单见 [组件技术架构总表](index.md)。本单仓包内部调用以同步函数为主，另有 4 类静态断链边界：`getattr` 动态分发、Unix socket IPC、子进程、注入脚本。下图与明细表覆盖全部仓内模块边。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    CLI["CLI (cli.py)"] --> Tool["分发层 (tool_interface.py)"]
    MCP["MCP (mcp_server.py)"] --> Tool
    MCP --> Rec["录制回放 (record/)"]
    SDK["SDK (__init__.py)"] --> Tool
    Tool --> Session["会话引擎 (session.py)"]
    Session --> Dom["DOM 与动作 (dom + actions)"]
    Session --> Transport["CDP 底座 (cdp/)"]
    Rec --> Tool
    Rec --> Transport
    Rec --> Disk["本地制品 (record/store.py)"]
    Session --> State["配置与 Profile (settings/profile)"]
    Transport --> State
    Install["安装器 (install.py)"] --> Transport
```

## 2. 模块×模块真实调用边明细

| 调用方模块 | 被调方模块 | 耦合介质 | 契约符号 | 证据锚点 |
|---|---|---|---|---|
| `cli` | `tool_interface` | 同步函数调用 | `browser_tool(...)` | `src/octop_browser/cli.py:523-525` |
| `cli` | `record.daemon` | Unix socket JSON | `send_request(...)` | `src/octop_browser/cli.py:545`, `:577` |
| `cli` | `record.recorder` | 同步函数调用 | `RecordController.doctor/start_in_process` | `src/octop_browser/cli.py:541`, `:564` |
| `cli` | `record.replay` | 同步函数调用 | `ReplayRunner.run` | `src/octop_browser/cli.py:617-619` |
| `cli` | `install` | 同步函数调用 | `chromium_executable`, `ensure_chromium` | `src/octop_browser/cli.py:638`, `:642` |
| `mcp_server` | `tool_interface` | 同步函数调用 | `browser_tool(...)` | `src/octop_browser/mcp_server.py:468`, `:475` |
| `mcp_server` | `record.daemon` | Unix socket JSON | `ensure_daemon`, `send_request` | `src/octop_browser/mcp_server.py:401`, `:405` |
| `mcp_server` | `record.store` | 同步函数调用 | `RecordingStore.list_recordings/recording_summary` | `src/octop_browser/mcp_server.py:433`, `:440` |
| `mcp_server` | `record.replay` | 同步函数调用 | `ReplayRunner.run` | `src/octop_browser/mcp_server.py:452-456` |
| `mcp_server` | `install` | async generator | `install_chromium_stream` | `src/octop_browser/mcp_server.py:377` |
| `tool_interface` | `session` | `getattr` 动态路由 | `BrowserSession.create` 及动作方法 | `src/octop_browser/tool_interface.py:64`, `:180-181` |
| `tool_interface` | `cdp.launcher` | 延迟导入函数调用 | `terminate_browser` | `src/octop_browser/tool_interface.py:141-148` |
| `session` | `cdp.launcher` | 同步函数调用 | `launch_or_attach`, `get_page_ws_url` | `src/octop_browser/session.py:59-62`, `:156-163` |
| `session` | `cdp.client` | 组合持有 | `CDPClient` | `src/octop_browser/session.py:42-45` |
| `session` | `dom.builder` / `dom.refs` | 同步函数调用 | `DOMBuilder.build`, `RefCache` | `src/octop_browser/session.py:320-326`, `:46` |
| `session` | `actions.*` | 同步函数调用 | `navigate`, `click`, `screenshot`, `eval_js` | `src/octop_browser/session.py:266`, `:385`, `:361`, `:487` |
| `session` | `hooks` / `idle` / `profile` / `settings` / `mode` | mixin + 组合 | `HooksMixin`, `idle_controller_for`, `ProfileManager`, `resolve_headless` | `src/octop_browser/session.py:19-25`, `:174`, `:39` |
| `actions.*` | `cdp.client` / `dom.refs` | 同步函数调用 | `CDPClient.send`, `RefCache.lookup` | `src/octop_browser/actions/interact.py:42`, `:75-84` |
| `record.daemon` | `record.recorder` | 同步函数调用 | `RecordController.start_in_process` | `src/octop_browser/record/daemon.py:55-59` |
| `record.recorder` | `record.semantic` / `record.skill_generator` / `record.store` / `record.privacy` | 同步函数调用 | `SemanticProcessor.process`, `SkillGenerator.generate`, `append_event`, `redact_event` | `src/octop_browser/record/recorder.py:119`, `:123`, `:249`, `:248` |
| `record.replay` | `tool_interface` | 同步函数调用 | `browser_tool(...)` | `src/octop_browser/record/replay.py:56`, `:112`, `:120` |
| `record.replay` | `record.matcher` / `record.url_filter` / `record.store` | 同步函数调用 | `match_target`, `is_transient_auth_or_risk_url`, `read_steps` | `src/octop_browser/record/replay.py:117`, `:210`, `:31` |
| `record.recorder` | `cdp.launcher` | 同步函数调用 | `launch_or_attach`, `get_page_ws_url` | `src/octop_browser/record/recorder.py:21`, `:336-339` |
| `install` | `cdp.launcher` / `linux_deps` / `playwright_download` | 同步函数调用 | `_find_playwright_chromium`, `build_install_steps`, `race_download_sources` | `src/octop_browser/install.py:57-64`, `:332` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（改签名必须全仓搜索并跑全量单测）**：
  1. `CDPClient.send`（被全部动作与录制调用，`src/octop_browser/cdp/client.py:75`）。
  2. `browser_tool`（被 CLI、MCP、SDK 与回放调用，`src/octop_browser/tool_interface.py:91`）。
  3. `settings` 单例与 `cfg.cdp_host`（被 launcher、session、idle、recorder 读取，`src/octop_browser/settings.py:139`, `:185`）。
  4. `RecordingStore`（被录制、语义化、回放与查询调用，`src/octop_browser/record/store.py:14`）。

- **循环依赖与函数内延迟导入（Lazy Import）记录**：
  - `src/octop_browser/cdp/launcher.py:536-539`：`launch_or_attach` 内导入 `launch_prep`，避免启动期循环。
  - `src/octop_browser/cdp/launcher.py:485-488`：`terminate_browser` 内导入 `launch_prep`。
  - `src/octop_browser/session.py:156-158`：`_InternalCDPSession.close` 内导入 `terminate_browser`。
  - `src/octop_browser/idle.py:75-76`：`reap_now` 内导入 `terminate_browser` 与 `_drop_session`。
  - `src/octop_browser/tool_interface.py:141-143`：`close_session` 分支内导入 `terminate_browser`。

- **内嵌子仓 / 跨进程边界约定**：
  - `src/octop_browser/record/injected/recorder.js`：以字符串注入 Chrome 页面（同进程外隔离边界），修改后必须同步 Python 侧字段模型。
  - `daemon.sock`：录制守护进程 IPC 边界，CLI 与 MCP 跨进程共享一个活动会话。
  - Chrome 子进程以 `start_new_session=True` 脱离父进程组（`src/octop_browser/cdp/launcher.py:572-576`）。

## 4. 跨仓依赖矩阵（`repo_deps`）

单仓模式，无跨仓代码依赖。README 列出的 `harness-agent`/`harness-memory`/`harness-gateway`/`Octop` 为生态项目而非代码依赖，本仓源码未 import 或调用其接口（`README.md:386-393`）。本仓的外部下游依赖见 [集成总览](../integrations/index.md)。

- **跨仓环检测结论**：未发现跨仓循环依赖（单仓模式不适用）。
