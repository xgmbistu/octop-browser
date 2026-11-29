---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cdp/client.py, src/octop_browser/record/daemon.py]
symbols: [main, call_tool, browser_tool, BrowserSession.create, CDPClient.send, RecordDaemon.dispatch]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

`octop-browser` 是发布到 PyPI 的 Python 库，运行形态为「短生命周期 CLI/MCP/SDK 进程 + 被 detach 的 Chrome 进程 + 可选录制守护进程」。核心栈是 Python 3.11+、`websockets` 手写 CDP 帧、`aiohttp` 目标发现、`pydantic` 结果模型、`mcp` 协议接入；无 Playwright/Selenium 运行时依赖（Playwright 仅作一次性下载器）。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        CLI["CLI 命令树 (src/octop_browser/cli.py)"]
        MCP["MCP stdio/SSE (src/octop_browser/mcp_server.py)"]
        SDK["Python SDK (src/octop_browser/__init__.py)"]
    end
    subgraph app ["业务编排与分发层"]
        Tool["无状态分发 (src/octop_browser/tool_interface.py)"]
        Record["录制回放编排 (src/octop_browser/record/)"]
    end
    subgraph core ["核心引擎层"]
        Session["会话引擎 (src/octop_browser/session.py)"]
        Dom["DOM 与动作引擎 (src/octop_browser/dom + actions)"]
    end
    subgraph infra ["存储与外部边界层"]
        Transport["CDP/进程底座 (src/octop_browser/cdp/)"]
        Disk["本地状态 (profile + record-replay 目录)"]
        Chrome["Chrome DevTools Protocol"]
    end
    CLI --> Tool
    MCP --> Tool
    MCP --> Record
    SDK --> Tool
    Tool --> Session
    Record --> Tool
    Session --> Dom
    Session --> Transport
    Record --> Disk
    Transport --> Chrome
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令 |
|---|---|---|---|
| 接入与触发层 | `src/octop_browser/cli.py`, `mcp_server.py`, `__init__.py` | 协议解析、参数校验、Tool Schema、输出格式化 | 禁止直接拼装 CDP 私有字典 |
| 业务编排与分发层 | `tool_interface.py`, `record/` | 会话按 profile 路由、动作白名单、录制/回放流程编排 | 禁止绕过 `browser_tool` 自建会话 |
| 核心引擎层 | `session.py`, `dom/`, `actions/`, `hooks.py`, `idle.py` | 动作实现、ref 系统、DOM 四级视图、指标与钩子 | 禁止耦合 CLI/MCP 框架对象 |
| 存储与外部边界层 | `cdp/`, `profile.py`, `settings.py`, `record/store.py` | CDP 帧、Chrome 进程、端口与目标持久化、录制制品 | host/凭据一律走配置，禁止硬编码 |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
src/octop_browser/cli.py:631 main()
  ├─ [1. parse] src/octop_browser/cli.py:634 _build_parser() -> argparse 命令树（33 个命令）
  ├─ [2. config] src/octop_browser/settings.py:185 settings 单例（import 时读 BROWSER_USE_*）
  ├─ [3. session] src/octop_browser/session.py:198 BrowserSession.create()
  │    ├─ src/octop_browser/profile.py:165 ProfileManager.get_or_create -> 端口与目标恢复
  │    ├─ src/octop_browser/mode.py:55 resolve_headless(auto|headed|headless)
  │    └─ src/octop_browser/session.py:49 _InternalCDPSession.connect
  │         ├─ src/octop_browser/cdp/launcher.py:497 launch_or_attach / get_page_ws_url
  │         └─ src/octop_browser/cdp/client.py:56 connect + enable Page/DOM/Runtime + 固定视口
  ├─ [4. daemon（可选）] src/octop_browser/record/daemon.py:190 ensure_daemon() -> 分离进程
  └─ [5. shutdown] src/octop_browser/session.py:887 close(kill=False|True)
       └─ src/octop_browser/cdp/launcher.py:440 terminate_browser（优雅关闭 + pkill 兜底）
```

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证与租户隔离 | 无内建鉴权；`MCP_HOST`/`MCP_PORT` 边界（`src/octop_browser/mcp_server.py:491-499`） | stdio 进程边界或宿主网络策略；禁止硬编码内部地址 |
| 并发与线程卸载 | `asyncio.create_task` idle watchdog（`src/octop_browser/idle.py:43-48`）、`asyncio.to_thread`（`src/octop_browser/install.py:514`） | 阻塞子进程/网络探测在线程池或独立进程执行 |
| 缓存与指纹失效 | `RefCache.invalidate`（`src/octop_browser/dom/refs.py:23`）、`_registry`（`src/octop_browser/tool_interface.py:17`） | 导航清 ref；同名 profile 复用会话；无内容指纹缓存 |
| 异常到协议状态映射 | `_error_result`（`src/octop_browser/tool_interface.py:46-54`）、`ERROR: ` 前缀（`src/octop_browser/mcp_server.py:477`）、CLI 退出码（`src/octop_browser/cli.py:531-534`） | 全表见 [错误码字典](../contracts/error-codes.md) |
| 外部边界与降级 | `BROWSER_USE_CDP_WS_URL` 直连旁路（`src/octop_browser/session.py:55-57`）、安装器 best-effort deps（`src/octop_browser/install.py:360-369`） | 无外部服务时不 mock 业务规则；详见 [集成总览](../integrations/index.md) |

## 4. 相关文档

- 组件矩阵与依赖：[组件技术架构总表](../architecture/index.md) · [模块依赖矩阵](../architecture/module-dep-matrix.md)
- 业务与调用链：[业务架构全景](business-architecture.md) · [主干调用链全景](callchain-panorama.md) · [术语映射](glossary.md)
- 契约与运维：[入向接口](../contracts/api-reference.md) · [配置手册](../contracts/configuration.md) · [认知边界](../operations/boundary.md)
