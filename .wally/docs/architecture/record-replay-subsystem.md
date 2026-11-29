---
kind: component
scope: record-replay-subsystem
status: draft
origin: generated
source_paths: [src/octop_browser/record/recorder.py, src/octop_browser/record/daemon.py, src/octop_browser/record/semantic.py, src/octop_browser/record/matcher.py, src/octop_browser/record/replay.py, src/octop_browser/record/privacy.py, src/octop_browser/record/store.py, src/octop_browser/record/skill_generator.py, src/octop_browser/record/url_filter.py]
symbols: [RecordSession, RecordController, RecordDaemon, SemanticProcessor, match_target, ReplayRunner, SkillGenerator]
upstream: [architecture/browser-session-engine.md, integrations/index.md]
downstream: [integrations/downstream/record-daemon-ipc.md, business/domain-models/recording-artifacts.md]
---

# `record-replay-subsystem`（异步任务 / 录制回放引擎）

本组件以常驻 Unix socket 守护进程承载录制会话，把页面事件折叠为语义步骤，再以「意图重放」方式驱动浏览器。它是本仓唯一的异步后台任务体系：进程分离、单例会话、磁盘制品三阶段解耦。

## 1. 后台任务类型全集（Job Registry）

| 任务标识 | 触发源 | 间隔 / 超时阈值 | 执行主函数 | 产物落点 |
|---|---|---|---|---|
| `record-daemon` | `record daemon-start` / MCP `browser_record_start` 自动拉起 | 请求超时 5s；就绪轮询 30×0.1s | `RecordDaemon.run` (`src/octop_browser/record/daemon.py:107-129`) | `daemon.sock` / `daemon.pid` |
| `record-session` | `dispatch("start")` | 事件体积 65536 B、速率 100/s（`src/octop_browser/record/settings.py:31-35`） | `RecordSession.start` (`src/octop_browser/record/recorder.py:83-99`) | `events.jsonl` + `manifest.json` |
| `target-poll` | `RecordSession.start` 内 | 固定 `0.5s`（`src/octop_browser/record/recorder.py:230`） | `_poll_targets` (`:220-230`) | 新标签页 `page_opened` 事件 |
| `semantic-fold` | `record stop` / `generate-steps` | 无超时，按事件数线性 | `SemanticProcessor.process` (`src/octop_browser/record/semantic.py:338-351`) | `steps.json` |
| `replay-run` | `replay run` / MCP `browser_replay_run` | 每步 `wait` 超时 10000ms（`src/octop_browser/record/replay.py:190-195`） | `ReplayRunner.run` (`:25-298`) | `replay_*.json` + 失败取证目录 |
| `url-filter` | 语义化与回放两阶段 | 无超时，纯字符串判定 | `is_replayable_page_url` (`src/octop_browser/record/url_filter.py:44-53`) | 过滤 `chrome://` 与风险 URL |

## 2. 执行流与并发控制调用树

```text
start_daemon_process (src/octop_browser/record/daemon.py:176)
  └─ Popen([python, -m, octop_browser.record.daemon], start_new_session=True) -> run() -> start_unix_server
RecordDaemon.handle (:25) -> dispatch (:39) -> start/stop/status/shutdown
  └─ start -> RecordController.start_in_process (recorder.py:350)
       -> RecordSession.start (:83)
            ├─ install_on_client (:165) binding + 注入脚本
            └─ _poll_targets (:220) 每 0.5s 挂载新目标
replay run -> ReplayRunner.run (replay.py:25)
  ├─ match_target (matcher.py:19) 打分 >= 45 命中
  └─ browser_tool(...) 逐步执行 -> _write_report (:647)
```

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> idle: 守护进程启动
    idle --> recording: dispatch start
    recording --> folding: dispatch stop / generate_steps=true
    folding --> idle: 写 steps.json + draft.skill.md
    recording --> idle: dispatch stop / generate_steps=false
    idle --> [*]: dispatch shutdown
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点 |
|---|---|---|
| 活动会话 | 守护进程内存字段 `self.active` + `active_name` | `src/octop_browser/record/daemon.py:20-22` |
| 事件计数与限速 | `RecordSession.seq` / `_last_tick` / `_tick_events` | `src/octop_browser/record/recorder.py:74-77`, `:232-238` |
| 目标集合 | `_clients` / `_client_target_ids` / `_baseline_target_ids` 三字典 | `src/octop_browser/record/recorder.py:78-80` |
| 进程重启影响 | 内存态 `active` 丢失；磁盘制品仍可由 `RecordingStore.list_recordings()` 枚举 | `src/octop_browser/record/store.py:121-133` |

## 4. 变更爆炸半径与架构审计

- **高扇入底座**：`RecordingStore`（`src/octop_browser/record/store.py:14`）被录制、语义化、回放、CLI/MCP 查询共用；改路径模板或 JSON 别名会全链路失真。
- **高扇入底座**：`browser_tool`（`src/octop_browser/tool_interface.py:91`）是回放的唯一执行出口，改参数校验会影响全部步骤类型。
- **延迟导入记录**：`idle.reap_now` 内导入 `_drop_session`（`src/octop_browser/idle.py:76`）；`tool_interface` 内延迟导入 `terminate_browser`（`src/octop_browser/tool_interface.py:141`）；目的均为规避循环依赖。
- **双层脱敏**：Python `redact_event`（`src/octop_browser/record/privacy.py:61`）与注入脚本 `readValue`（`src/octop_browser/record/injected/recorder.js:243-249`）各做一次，修改其一必须同步另一处。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 新增事件类型：`recorder.js` → `_filter_events` 白名单（`src/octop_browser/record/semantic.py:353-370`）→ `_build_steps` 分支（`src/octop_browser/record/semantic.py:396-593`）→ [WF-02](../business/wf-record.md)。
- 新增步骤 kind：`SemanticStep` → `ReplayRunner.run` 分支 → `SkillGenerator._workflow_md`（`src/octop_browser/record/skill_generator.py:113-174`）→ [WF-03](../business/wf-replay.md)。
- 修改目标描述字段：`describeElement`（`src/octop_browser/record/injected/recorder.js:201-232`）→ `_compact_target`（`src/octop_browser/record/semantic.py:44-79`）→ `match_target`（`src/octop_browser/record/matcher.py:19-62`）→ `tests/unit/test_record_replay_semantic.py`。
- 修改 IPC 请求键：CLI、MCP 与 `RecordDaemon.dispatch` 三处同步，详见 [record-daemon-ipc 契约](../integrations/downstream/record-daemon-ipc.md)。
- **隔离铁律**：单测不得启动真实守护进程占用默认 socket；通过 `BROWSER_RECORD_REPLAY_DIR` 指向临时目录（见 [构建与单测映射](../operations/dev-and-test.md)）。
