---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/record/daemon.py, src/octop_browser/install.py]
symbols: [CDPClient.send, launch_or_attach, send_request, ensure_chromium]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/chrome-cdp.md]
---

# 上下游集成与调用拓扑总览

本仓是单仓库，上游为 CLI/MCP/SDK 调用方，下游为四个外部目标：Chrome CDP WebSocket、Chrome HTTP Debug Endpoint、Playwright 安装器子进程、录制守护进程 Unix socket。所有出向字典契约均在 `integrations/downstream/` 独立成篇，不存在「只写底座漏写业务封装」的情况。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        CLI["CLI 命令"]
        MCP["MCP Tool"]
        SDK["Python SDK"]
    end
    subgraph internal ["本仓编排与封装层"]
        Tool分发["无状态分发 (tool_interface.py)"]
        Session["会话引擎 (session.py)"]
        Actions["动作与 DOM (actions + dom)"]
        Rec["录制编排 (record/)"]
    end
    subgraph outbound ["外部下游系统"]
        CDP["Chrome CDP WebSocket"]
        HTTP["Chrome HTTP Debug"]
        Installer["Playwright 安装器/包管理器"]
        Daemon["录制守护进程 socket"]
    end
    CLI & MCP & SDK --> Tool分发 & Rec
    Tool分发 --> Session --> Actions --> CDP
    Session --> HTTP
    Rec --> Daemon
    CLI & MCP --> Installer
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方 | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| 分发层 | `src/octop_browser/tool_interface.py` | `cli` (`src/octop_browser/cli.py:523`), `mcp` (`src/octop_browser/mcp_server.py:475`), 回放 (`src/octop_browser/record/replay.py:56`) | `session` | — | [`browser-session-engine`](../architecture/browser-session-engine.md) |
| 会话引擎 | `src/octop_browser/session.py` | `tool_interface` (`:180`) | `dom`, `actions`, `hooks`, `idle`, `profile` | [chrome-cdp](downstream/chrome-cdp.md), [chrome-debug-http](downstream/chrome-debug-http.md) | [`browser-session-engine`](../architecture/browser-session-engine.md) |
| 录制子系统 | `src/octop_browser/record/` | `cli` (`src/octop_browser/cli.py:577`), `mcp` (`src/octop_browser/mcp_server.py:401`) | `tool_interface`, `cdp` | [record-daemon-ipc](downstream/record-daemon-ipc.md), [chrome-cdp](downstream/chrome-cdp.md) | [`record-replay-subsystem`](../architecture/record-replay-subsystem.md) |
| 安装器 | `src/octop_browser/install.py` | `cli` (`:642`), `mcp` (`:377`) | `cdp.launcher` | [playwright-installer](downstream/playwright-installer.md) | [`chromium-installer`](../architecture/chromium-installer.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

| 下游系统名 | 承担业务职责 | 协议与成功判定 | 底层传输基类 | 本仓业务封装文件（组装参数层） | 封装方法数 | 超时 / 重试配置 | 出向字典契约专页 |
|---|---|---|---|---|---|---|---|
| Chrome CDP | 页面导航、DOM、输入、截图、JS、录制注入 | WebSocket JSON-RPC 帧；响应无 `error` 即成功 | `CDPClient.send` (`src/octop_browser/cdp/client.py:75`) | `src/octop_browser/session.py`, `src/octop_browser/actions/*.py`, `src/octop_browser/record/recorder.py` | 17 个命令字 | `cdp_timeout=30s`；导航 load 5s | [`downstream/chrome-cdp.md`](downstream/chrome-cdp.md) |
| Chrome HTTP Debug | 端口探测、目标发现、空白页创建、优雅关闭 | HTTP JSON；`resp.status==200` 且 payload 类型正确 | `aiohttp.ClientSession` | `src/octop_browser/cdp/launcher.py`, `src/octop_browser/session.py`, `src/octop_browser/record/recorder.py` | 4 个端点 | 1–5s；launch 重试 20×0.25s | [`downstream/chrome-debug-http.md`](downstream/chrome-debug-http.md) |
| Playwright 安装器 | 下载 Chromium、补系统库与字体 | 子进程 argv；最终以 `chrome --version` rc=0 判定 | `subprocess.run` / `create_subprocess_exec` | `src/octop_browser/install.py`, `src/octop_browser/playwright_download.py`, `src/octop_browser/linux_deps.py` | 8 类命令 | CDN 探测 4s；verify 10s | [`downstream/playwright-installer.md`](downstream/playwright-installer.md) |
| 录制守护进程 | 持有长生命周期录制会话 | Unix socket 单行 JSON；`ok` 布尔判定 | `asyncio.open_unix_connection` | `src/octop_browser/cli.py`, `src/octop_browser/mcp_server.py`, `src/octop_browser/record/daemon.py` | 5 个 command | 请求 5s；就绪轮询 30×0.1s | [`downstream/record-daemon-ipc.md`](downstream/record-daemon-ipc.md) |

## 4. 跨仓依赖与社会边界

本仓无跨仓代码依赖。`repo_deps` 为空，详见 [模块依赖矩阵](../architecture/module-dep-matrix.md) 与 [认知边界](../operations/boundary.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 新增下游系统：在本页登记 → 按 [chrome-cdp](downstream/chrome-cdp.md) 的格式新建专属契约页展开完整请求/返回字典 → 更新 [字段映射](topology-and-mapping.md) → 补单测。
- 修改任一传输底座（CDPClient / aiohttp / subprocess / Unix socket）：同步对应下游契约页与 [错误码字典](../contracts/error-codes.md)。
- 特殊纪律：严禁只登记底座而漏掉业务封装层；本仓四个下游均已展开业务字典层。
