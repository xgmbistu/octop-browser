---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop_browser/__init__.py, src/octop_browser/models.py, src/octop_browser/record/models.py, src/octop_browser/record/settings.py]
symbols: [__all__, ToolResult, RecordingManifest, RecordReplaySettings]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md]
---

# 组件技术架构总表

本仓是单仓 Python 包，按运行时框架模型归为 7 个核心组件（覆盖 `src/octop_browser/` 全部功能目录）与 1 组 Tier 3 轻量模块。没有 HTTP 服务、UI 前端或容器镜像，故不设对应组件页。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型 | 源码路径 | 核心入口符号 | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `cli` | UI & CLI | `src/octop_browser/cli.py` | `main` (`src/octop_browser/cli.py:631`) | 33 个命令、argparse 分发表、JSON/文本输出 | 用户 shell | `tool_interface` | [`cli.md`](cli.md) |
| `mcp-api-service` | API Service（MCP） | `src/octop_browser/mcp_server.py` | `call_tool` (`src/octop_browser/mcp_server.py:392`) | 25 个 Tool、stdio/SSE 双传输、错误文本化 | MCP 客户端 | `tool_interface`, 录制/回放 | [`mcp-api-service.md`](mcp-api-service.md) |
| `browser-session-engine` | Core Engine | `src/octop_browser/session.py`, `tool_interface.py`, `hooks.py`, `idle.py` | `browser_tool` (`src/octop_browser/tool_interface.py:91`) | 会话按 profile 路由、动态分发、钩子和 idle 回收 | CLI/MCP/SDK | CDP 底座、动作引擎 | [`browser-session-engine.md`](browser-session-engine.md) |
| `dom-and-actions` | Core Engine | `src/octop_browser/dom/`, `src/octop_browser/actions/` | `DOMBuilder.build` (`src/octop_browser/dom/builder.py:160`) | DOM 四级视图、ref 系统、点击/输入/截图/JS | 会话引擎 | CDP 底座 | [`dom-and-actions.md`](dom-and-actions.md) |
| `cdp-transport` | Data & Adapter（传输底座） | `src/octop_browser/cdp/` | `CDPClient.send` (`src/octop_browser/cdp/client.py:75`) | WebSocket 帧、Chrome 启动/附着/关闭、环境自愈 | 会话引擎、录制子系统 | Chrome CDP / HTTP debug | [`cdp-transport.md`](cdp-transport.md) |
| `profile-and-storage` | Data & Adapter（本地状态） | `src/octop_browser/profile.py`, `settings.py`, `mode.py` | `ProfileManager.get_or_create` (`src/octop_browser/profile.py:165`) | 端口分配、粘性 target、配置优先级、模式解析 | 全仓 | 磁盘状态 | [`profile-and-storage.md`](profile-and-storage.md) |
| `record-replay-subsystem` | Async/Cron Worker | `src/octop_browser/record/` | `RecordDaemon.dispatch` (`src/octop_browser/record/daemon.py:39`) | 守护进程、事件采集、语义折叠、匹配回放 | CLI/MCP | Unix socket、磁盘制品 | [`record-replay-subsystem.md`](record-replay-subsystem.md) |
| `chromium-installer` | Async Worker（一次性引导） | `src/octop_browser/install.py`, `linux_deps.py`, `playwright_download.py` | `ensure_chromium` (`src/octop_browser/install.py:280`) | pip 自举、CDN 竞速、系统依赖、验证 | CLI/MCP | 子进程与包管理器 | [`chromium-installer.md`](chromium-installer.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `src/octop_browser/__init__.py` | `__all__` 12 项 (`src/octop_browser/__init__.py:15-28`) | 全仓外部调用方 | 包根导出面，统一来自 `install`/`mode`/`models`/`session`/`settings`/`tool_interface` |
| `src/octop_browser/models.py` | `ActionMetrics` (`src/octop_browser/models.py:10`), `ToolResult` (`:20`), `TabInfo` (`:36`) | `session.py`, `cli.py`, `mcp_server.py` | 统一返回包络与指标模型；字段字典见 [工具返回模型](../business/domain-models/tool-result.md) |
| `src/octop_browser/record/models.py` | `PrivacySettings` (`src/octop_browser/record/models.py:14`), `RecordingManifest` (`:32`), `StepsDocument` (`:80`) | `recorder.py`, `store.py`, `replay.py` | 录制制品 Pydantic 模型；见 [录制制品模型](../business/domain-models/recording-artifacts.md) |
| `src/octop_browser/record/settings.py` | `RecordReplaySettings` (`src/octop_browser/record/settings.py:22`), `settings` (`:38`) | `recorder.py`, `store.py`, `daemon.py` | 录制目录与事件限额配置，读 `BROWSER_RECORD_*` |
| `src/octop_browser/py.typed` | PEP 561 标记 | 打包产物 | 声明包内含类型注解，支持 mypy strict 消费方 |
| `src/octop_browser/actions/__init__.py` | 包标记 | `session.py` | 空 `__init__`，仅声明 `actions` 子包 |
| `src/octop_browser/cdp/__init__.py` | 包标记 | `session.py`, `install.py` | 空 `__init__`，仅声明 `cdp` 子包 |
| `src/octop_browser/dom/__init__.py` | 包标记 | `session.py` | 空 `__init__`，仅声明 `dom` 子包 |
| `src/octop_browser/record/__init__.py` | 包标记 | `cli.py`, `mcp_server.py` | 空 `__init__`，仅声明 `record` 子包 |

## 3. 源码目录覆盖对账

| 源码顶层/二级目录 | 归档去向 | 是否独立成篇 |
|---|---|---|
| `src/octop_browser/actions/` | [`dom-and-actions.md`](dom-and-actions.md) | 是（合并 dom 与 actions） |
| `src/octop_browser/cdp/` | [`cdp-transport.md`](cdp-transport.md) | 是 |
| `src/octop_browser/dom/` | [`dom-and-actions.md`](dom-and-actions.md) | 是 |
| `src/octop_browser/record/` | [`record-replay-subsystem.md`](record-replay-subsystem.md) + Tier 3 模型页 | 是 |
| `src/octop_browser/record/injected/` | [`record-replay-subsystem.md`](record-replay-subsystem.md) + [`chrome-cdp`](../integrations/downstream/chrome-cdp.md) | 否（作为录制子系统内部资产） |
| `src/octop_browser/` 根级模块 | 按上表 7 组件 + Tier 3 归档 | 部分 |
| `tests/unit/`, `tests/integration/` | [`dev-and-test.md`](../operations/dev-and-test.md) | 否（测试映射表） |
| `.github/workflows/` | [`dev-and-test.md`](../operations/dev-and-test.md), [`deployment-and-runtime.md`](../operations/deployment-and-runtime.md) | 否 |

未映射源码目录数：`0`。依赖边明细见 [模块依赖矩阵](module-dep-matrix.md)。
