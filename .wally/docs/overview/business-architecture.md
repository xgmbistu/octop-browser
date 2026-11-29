---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/install.py, src/octop_browser/profile.py]
symbols: [browser_tool, RecordSession.start, ReplayRunner.run, ensure_chromium, ProfileManager.get_or_create]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

本仓面向两类触发角色：AI Agent（经 MCP Tool 或 Python SDK）与开发/运维人员（经 CLI）。核心业务域有三个——浏览器动作执行、录制与回放、环境引导与会话治理——全部在本仓单仓内闭环，无跨仓协作。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源"]
        Agent["AI Agent / MCP / SDK"]
        Human["CLI 使用者"]
        Timer["idle watchdog / daemon 轮询"]
    end
    subgraph domains ["业务能力域"]
        D1["浏览器动作执行域"]
        D2["录制与回放域"]
        D3["环境引导与会话治理域"]
    end
    subgraph comps ["支撑组件与边界"]
        C1["会话引擎"]
        C2["录制制品存储"]
        C3["Chrome CDP"]
    end
    Agent --> D1
    Human --> D1
    Human --> D2
    Agent --> D2
    Timer --> D3
    D1 --> C1
    D2 --> C2
    D2 --> C1
    D3 --> C3
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 浏览器动作执行 | 导航、DOM 快照、交互、截图、JS、标签管理，统一返回 `ToolResult` | `BrowserSession`, `RefCache` | `src/octop_browser/tool_interface.py`, `session.py`, `actions/`, `dom/` | 动作必须在 `_KNOWN_ACTIONS` 白名单内（`src/octop_browser/tool_interface.py:20-43`） | [业务流程总表](../business/index.md) |
| `DOM-02` | 录制与回放 | 注入脚本采事件、语义折叠、Skill 生成、意图重放与验证 | `RecordingManifest`, `StepsDocument` | `src/octop_browser/record/`（`RecordSession` 定义于 `src/octop_browser/record/recorder.py:54`） | 单守护进程仅一个活动录制（`src/octop_browser/record/daemon.py:44-49`）；双层脱敏 | [业务流程总表](../business/index.md) |
| `DOM-03` | 环境引导与会话治理 | Chromium 一次安装、profile 登录态持久化、CDP 端口与标签粘性、idle 回收 | `Profile`, `OctopSettings` | `src/octop_browser/install.py`, `profile.py`, `idle.py`, `settings.py` | 仅本地回环允许自动启动与回收（`src/octop_browser/cdp/launcher.py:517`, `src/octop_browser/idle.py:138`） | [业务流程总表](../business/index.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口 | 串联组件与边界（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 无状态浏览器动作执行 | `browser_tool` / CLI 命令 / MCP Tool（`src/octop_browser/tool_interface.py:91`） | `tool_interface → BrowserSession → actions → CDPClient → Chrome` | `absent → present → absent`（会话注册表） | [`wf-browser-action.md`](../business/wf-browser-action.md) |
| `WF-02` | 浏览器操作录制 | `record start` / MCP `browser_record_start`（`src/octop_browser/record/daemon.py:43`） | `CLI/MCP → daemon IPC → RecordSession → 注入脚本 → events.jsonl → steps.json` | `recording → stopped/failed` | [`wf-record.md`](../business/wf-record.md) |
| `WF-03` | 录制工作流回放 | `replay run` / MCP `browser_replay_run`（`src/octop_browser/record/replay.py:25`） | `ReplayRunner → match_target → browser_tool → verification → replay_*.json` | `running → passed/failed` | [`wf-replay.md`](../business/wf-replay.md) |
| `WF-04` | Chromium 引导安装 | `install-browser` / MCP `install_browser`（`src/octop_browser/cli.py:637`, `src/octop_browser/mcp_server.py:393`） | `pip 自举 → CDN 竞速 → 系统依赖 → verify` | `probing → downloading → verifying → verified/failed` | [`wf-install-browser.md`](../business/wf-install-browser.md) |
| `WF-05` | Profile 会话持久化与跨进程重连 | `BrowserSession.create`（`src/octop_browser/session.py:198`） | `ProfileManager → 端口分配 → 粘性 target → attach → idle 回收` | `no_profile → attached → detached → reaped` | [`wf-profile-persistence.md`](../business/wf-profile-persistence.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **资源归属不变量**：登录态只由同名 profile 的 Chrome user-data-dir 承载，禁止新增旁路 cookie/auth 文件 —— 校验锚点：`src/octop_browser/profile.py:165-174`。
2. **读写一致性不变量**：`manifest.json` 采临时文件 + `replace` 原子写，`events.jsonl` 只追加不覆盖 —— 校验锚点：`src/octop_browser/record/store.py:64-76`, `:82-86`。
3. **幂等与防重入不变量**：同一 profile 单进程仅一个会话、同一守护进程仅一个活动录制 —— 校验锚点：`src/octop_browser/tool_interface.py:57-68`, `src/octop_browser/record/daemon.py:44-49`。
4. **敏感凭据安全不变量**：录制输入与 URL query 双层脱敏，发布凭据走环境变量/Actions secrets，不明文落库或回显 —— 校验锚点：`src/octop_browser/record/privacy.py:74-80`, `Makefile:88-101`。
5. **ref 生命周期不变量**：任何跨文档导航后必须清空 `RefCache` —— 校验锚点：`src/octop_browser/actions/navigate.py:28`, `src/octop_browser/session.py:141`。
