---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/record/models.py, src/octop_browser/record/store.py, src/octop_browser/profile.py]
symbols: [ToolResult, ActionMetrics, TabInfo, RecordingManifest, StepsDocument, RecordingStore]
upstream: [business/index.md]
downstream: [business/domain-models/tool-result.md, business/domain-models/recording-artifacts.md]
---

# 核心领域与数据模型总览

本仓没有数据库，领域状态以 Pydantic 模型在内存中流转、以 JSON/JSONL 文件在磁盘持久化。模型分两组：动作返回模型（`ToolResult` 系列，同步链路）与录制制品模型（`RecordingManifest`/`StepsDocument`，异步链路）。字段字典必须逐字取自源码，禁止推测。

## 1. 实体与存储关系图

```mermaid
erDiagram
    BROWSER_SESSION ||--o{ TOOL_RESULT : "returns"
    TOOL_RESULT ||--|| ACTION_METRICS : "metrics"
    BROWSER_SESSION ||--o{ TAB_INFO : "list_tabs"
    PROFILE ||--|| BROWSER_SESSION : "user-data-dir"
    RECORDING_MANIFEST ||--o{ EVENT_JSONL : "events.jsonl"
    EVENT_JSONL ||--o| STEPS_DOCUMENT : "SemanticProcessor"
    STEPS_DOCUMENT ||--o| SEMANTIC_STEP : "steps[]"
    STEPS_DOCUMENT ||--o| SKILL_DRAFT : "draft.skill.md"
    STEPS_DOCUMENT ||--o| REPLAY_REPORT : "replay_*.json"
```

## 2. 模型分组与归属表

| 模型组 | 核心实体 | 权威定义位置 | 内存/磁盘归属 | 主要写入方 | 主要读取方 | 明细页 |
|---|---|---|---|---|---|---|
| 动作返回 | `ToolResult`, `ActionMetrics`, `TabInfo` | `src/octop_browser/models.py:10-42` | 内存，随调用返回 | `BrowserSession` 各动作（`src/octop_browser/session.py:334`） | CLI `_format_result`（`src/octop_browser/cli.py:502`）、MCP `call_tool`（`src/octop_browser/mcp_server.py:476`） | [工具返回模型](tool-result.md) |
| 录制制品 | `PrivacySettings`, `RecordingManifest`, `SemanticStep`, `StepsDocument` | `src/octop_browser/record/models.py:14-88` | `manifest.json`/`steps.json` | `RecordSession.stop`（`src/octop_browser/record/recorder.py:101`） | `ReplayRunner.run`（`src/octop_browser/record/replay.py:31`） | [录制制品模型](recording-artifacts.md) |
| 配置 | `OctopSettings`, `RecordReplaySettings` | `src/octop_browser/settings.py:109-185`, `src/octop_browser/record/settings.py:22-38` | 环境变量 + 进程单例 | 环境或显式构造 | 全仓运行时 | [配置手册](../../contracts/configuration.md) |
| Profile 状态 | `Profile`, `ProfileManager` | `src/octop_browser/profile.py:33-190` | `.octop-browser-profiles.json` / `.octop-browser-target.json` | `ProfileManager`/`get_page_ws_url` | `launch_or_attach`/`list_tabs` | [WF-05](../wf-profile-persistence.md) |

## 3. 存储介质与读写归属总表（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方 | 读取消费方 | 并发与原子性机制 |
|---|---|---|---|---|
| Chrome user-data-dir | `profiles_dir/<profile>/` | `ProfileManager.get_or_create` (`src/octop_browser/profile.py:165-174`) | Chrome 进程自身 | 同名 profile 单进程内复用；跨进程靠目录锁由 Chrome 管理 |
| 端口分配 JSON | `profiles_dir/.octop-browser-profiles.json` | `_save_ports` (`src/octop_browser/profile.py:143-149`) | `_load_ports` (`src/octop_browser/profile.py:123-141`) | 全量 `json.dumps(sort_keys=True)` 覆盖写 |
| 粘性 target JSON | `data_dir/.octop-browser-target.json` | `Profile.save_target` (`src/octop_browser/profile.py:69-84`) | `Profile.load_target` (`src/octop_browser/profile.py:49-67`) | 全量覆盖写，I/O 错误静默 |
| 录制清单 | `record-replay/recordings/<id>/manifest.json` | `RecordingStore.write_manifest` (`src/octop_browser/record/store.py:64-76`) | `read_manifest` (`src/octop_browser/record/store.py:78-80`) | `.json.tmp` + `replace` 原子写 |
| 原始事件流 | `record-replay/recordings/<id>/events.jsonl` | `RecordingStore.append_event` (`src/octop_browser/record/store.py:82-86`) | `read_events` (`src/octop_browser/record/store.py:88-97`) | 追加写 + 每行 `flush()`，初始权限 `0600` |
| 语义步骤 | `record-replay/recordings/<id>/steps.json` | `RecordingStore.write_steps` (`src/octop_browser/record/store.py:99-109`) | `read_steps` (`src/octop_browser/record/store.py:111-114`) | 整体覆盖写 |
| Skill 草稿 | `record-replay/recordings/<id>/draft.skill.md` | `RecordingStore.write_skill` (`src/octop_browser/record/store.py:116-119`) | 人工/Agent 读取 | 整体覆盖写 |
| 回放报告 | `record-replay/recordings/<id>/replay-reports/replay_<ts>.json` | `_write_report` (`src/octop_browser/record/replay.py:647-657`) | `recording_summary` (`src/octop_browser/record/store.py:141-142`) | 秒级时间戳命名 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增 `ToolResult` 字段：改 `src/octop_browser/models.py:20-33` → 检查所有构造点（`src/octop_browser/session.py:334` 等）→ 更新 CLI JSON 输出（`src/octop_browser/cli.py:502-511`）与 [工具返回模型](tool-result.md)。
- 新增录制 JSON 字段：改 Pydantic 模型别名 → 同步 `RecordingStore` 的 `model_dump(by_alias=True)` 序列化 → 更新 `recording_summary` 输出键 → 更新 `tests/unit/test_record_replay_store_skill.py`。
- 新增磁盘目录：必须同步 `RecordingStore.create` 的子目录创建列表（`src/octop_browser/record/store.py:49-50`）与 [部署与运行时目录契约](../../operations/deployment-and-runtime.md)。
