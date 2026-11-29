---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/install.py, src/octop_browser/profile.py]
symbols: [browser_tool, RecordSession.start, ReplayRunner.run, ensure_chromium, ProfileManager.get_or_create]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

全仓 5 条业务流程覆盖「动作执行 → 录制 → 回放 → 环境引导 → 会话治理」闭环。本页建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」的结构化索引，逐流程细节见专页。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口 | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | 浏览器动作执行 | 无状态浏览器动作执行闭环 | CLI 命令 / MCP Tool / `browser_tool`（`src/octop_browser/tool_interface.py:91`） | `tool_interface → BrowserSession → actions → CDPClient → Chrome` | `_registry` 会话 `absent↔present` | [`wf-browser-action.md`](wf-browser-action.md) |
| `WF-02` | 录制与回放 | 浏览器操作录制闭环 | `record start` / MCP `browser_record_start`（`src/octop_browser/record/daemon.py:43`）；`RecordSession`（`src/octop_browser/record/recorder.py:54`） | `CLI/MCP → daemon IPC → RecordSession → 注入脚本 → events.jsonl → steps.json` | `RecordingManifest.status: recording→stopped/failed` | [`wf-record.md`](wf-record.md) |
| `WF-03` | 录制与回放 | 录制工作流回放闭环 | `replay run` / MCP `browser_replay_run`（`src/octop_browser/record/replay.py:25`） | `ReplayRunner → match_target → browser_tool → verification → replay_*.json` | 报告 `status: running→passed/failed` | [`wf-replay.md`](wf-replay.md) |
| `WF-04` | 环境引导与会话治理 | Chromium 引导安装闭环 | `install-browser` / MCP `install_browser`（`src/octop_browser/cli.py:637`）；`ensure_chromium`（`src/octop_browser/install.py:280`） | `pip 自举 → CDN 竞速 → 系统依赖 → verify` | 安装阶段 `probing→verified/failed` | [`wf-install-browser.md`](wf-install-browser.md) |
| `WF-05` | 环境引导与会话治理 | Profile 会话持久化与跨进程重连 | `BrowserSession.create`（`src/octop_browser/session.py:198`）；`ProfileManager`（`src/octop_browser/profile.py:165`） | `ProfileManager → 端口分配 → 粘性 target → attach → idle 回收` | 会话 `no_profile→attached→detached→reaped` | [`wf-profile-persistence.md`](wf-profile-persistence.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码 / 降级标识前缀 | 核心控制配置键 |
|---|---|---|---|---|
| 浏览器动作执行 | CLI 动作族 / MCP `browser_*`（见 [入向接口参考](../contracts/api-reference.md)） | [chrome-cdp](../integrations/downstream/chrome-cdp.md), [chrome-debug-http](../integrations/downstream/chrome-debug-http.md) | `CDPSessionError`, `Invalid parameters`, `Unknown action`（见 [错误码字典](../contracts/error-codes.md)） | `BROWSER_USE_CDP_TIMEOUT`, `BROWSER_USE_MODE`, `BROWSER_USE_VIEWPORT_*` |
| 录制与回放 | `record *` / `replay run` / MCP `browser_record_*` | [record-daemon-ipc](../integrations/downstream/record-daemon-ipc.md), [chrome-cdp](../integrations/downstream/chrome-cdp.md) | `ok=False`, `not-found`, `transient_auth_or_risk_redirect`, `skipped` | `BROWSER_RECORD_REPLAY_DIR`, `BROWSER_RECORD_MAX_EVENT_BYTES`, `BROWSER_RECORD_MAX_EVENTS_PER_SECOND` |
| 环境引导与会话治理 | `install-browser` / MCP `install_browser` | [playwright-installer](../integrations/downstream/playwright-installer.md), Chrome HTTP debug | `Daemon did not start`, `Chrome did not start`, `FAILED` | `BROWSER_USE_PROFILES_DIR`, `BROWSER_USE_IDLE_TIMEOUT_MINUTES`, `OCTOP_SKIP_PLAYWRIGHT_PIP` |

## 3. 流程 ↔ 数据模型交叉索引

| 流程 ID | 产出/消费的核心实体 | 权威存储 | 数据模型专页 |
|---|---|---|---|
| `WF-01` | `ToolResult`, `ActionMetrics`, `TabInfo` | 内存 + CLI/MCP 输出 | [`tool-result.md`](domain-models/tool-result.md) |
| `WF-02` | `RecordingManifest`, `PrivacySettings`, 原始事件 | `manifest.json`, `events.jsonl` | [`recording-artifacts.md`](domain-models/recording-artifacts.md) |
| `WF-03` | `StepsDocument`, `SemanticStep`, 回放报告 | `steps.json`, `replay_*.json` | [`recording-artifacts.md`](domain-models/recording-artifacts.md) |
| `WF-04` | `InstallEvent` | Playwright 缓存 + 系统库 | [playwright-installer 契约](../integrations/downstream/playwright-installer.md) |
| `WF-05` | `Profile`, 端口/目标 JSON | `.octop-browser-profiles.json`, `.octop-browser-target.json` | [领域模型总览](domain-models/index.md) |

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 新增业务流程：在本页登记 `WF-*` ID → 写专页（调用树、精确规则、状态机、共变清单）→ 同步 [业务架构全景](../overview/business-architecture.md) 与 `INDEX.md` 路由表。
- 修改流程触发入口：同步 [入向接口参考](../contracts/api-reference.md) 与对应组件页（`../architecture/`）。
- 修改流程产出实体：同步 [领域模型总览](domain-models/index.md) 与字段字典页。
