---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [src/octop_browser/record/recorder.py, src/octop_browser/record/daemon.py, src/octop_browser/record/privacy.py, src/octop_browser/record/store.py, src/octop_browser/record/semantic.py, src/octop_browser/record/skill_generator.py, src/octop_browser/record/injected/recorder.js]
symbols: [RecordController.start_in_process, RecordSession.start, RecordSession._on_binding_called, RecordSession.stop, SemanticProcessor.process, SkillGenerator.generate]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/record-daemon-ipc.md, business/domain-models/recording-artifacts.md]
---

# WF-02 · 浏览器操作录制闭环

录制把真实浏览行为转换为可复用的语义制品（上游接口见 [入向接口参考](../contracts/api-reference.md)，产物结构见 [录制制品模型](domain-models/recording-artifacts.md)）：守护进程持有 `RecordSession`，注入脚本经 CDP binding 回传事件，落盘为 `events.jsonl`；停止时折叠为 `steps.json` 并生成 `draft.skill.md`。本流程异步常驻，产物全部落在录制目录。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Command: record daemon-start -> src/octop_browser/cli.py:543 ensure_daemon()
  └─ src/octop_browser/record/daemon.py:190 进程分离启动 RecordDaemon.run() -> start_unix_server
Command: record start --privacy ... -> src/octop_browser/record/daemon.py:43 dispatch("start")
  ├─ [guard] src/octop_browser/record/daemon.py:44 self.active is not None -> 拒绝并返回 active 摘要
  ├─ src/octop_browser/record/recorder.py:350 RecordController.start_in_process(profile, privacy, name)
  │    ├─ src/octop_browser/record/recorder.py:331 _attach -> launch_or_attach + get_page_ws_url
  │    ├─ src/octop_browser/record/recorder.py:367 _recording_id() -> "rec_YYYYmmdd_HHMMSS_<3字节hex>"
  │    ├─ src/octop_browser/record/models.py:32 RecordingManifest(status="recording")
  │    ├─ src/octop_browser/record/store.py:45 create() -> 建目录与四个子目录、touch events.jsonl
  │    └─ src/octop_browser/record/recorder.py:83 RecordSession.start()
  │         ├─ src/octop_browser/record/recorder.py:152 _recorder_source() 注入 __HBR_RECORDER_CONFIG__
  │         ├─ src/octop_browser/record/recorder.py:170 Runtime.addBinding / Page.addScriptToEvaluateOnNewDocument
  │         ├─ src/octop_browser/record/recorder.js:333 注册 click/input/change/submit/keydown/scroll 等监听
  │         └─ src/octop_browser/record/recorder.py:220 _poll_targets() 每 0.5s 挂载新标签页
  └─ [event] src/octop_browser/record/injected/recorder.js:55 emit() -> Runtime.bindingCalled
       └─ src/octop_browser/record/recorder.py:256 _on_binding_called()
            ├─ [guard] binding 名 / 字节上限 / 每秒限流 / nonce / kind 校验（:257-285）
            ├─ src/octop_browser/record/privacy.py:61 redact_event() 脱敏
            └─ src/octop_browser/record/recorder.py:240 _append() -> store.append_event + 回写 manifest
Command: record stop -> src/octop_browser/record/daemon.py:64 dispatch("stop")
  ├─ [guard] rec_id 不匹配 -> 报错并保留会话
  ├─ src/octop_browser/record/recorder.py:101 RecordSession.stop()
  │    ├─ manifest.status="stopped", ended_at=_now(), write_manifest
  │    ├─ [if generate_steps] src/octop_browser/record/semantic.py:338 SemanticProcessor.process()
  │    ├─ src/octop_browser/record/store.py:99 write_steps()
  │    └─ src/octop_browser/record/skill_generator.py:32 SkillGenerator.generate() -> write_skill(draft=True)
  └─ src/octop_browser/record/recorder.py:136 close() 关闭所有 CDPClient
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 会话唯一性 | `RecordDaemon.dispatch` (`src/octop_browser/record/daemon.py:44`) | `self.active is not None` | 拒绝新 start，返回 `A recording is already active` | 不创建新制品 |
| 录制 id 生成 | `_recording_id` (`src/octop_browser/record/recorder.py:43-44`) | `"rec_" + strftime("%Y%m%d_%H%M%S_") + secrets.token_hex(3)` | 唯一 id，目录名即此 id | 建 `rec_<ts>_<hex>/` |
| 事件体积上限 | `_on_binding_called` (`src/octop_browser/record/recorder.py:264-267`) | `len(raw.encode("utf-8")) > rr_settings.max_event_bytes`（默认 65536，`src/octop_browser/record/settings.py:31`） | 直接丢弃该事件 | 不写盘、不递增 `stats.events` |
| 事件速率上限 | `_rate_limit_ok` (`src/octop_browser/record/recorder.py:232-238`) | 每秒 `self._tick_events > max_events_per_second`（默认 100，`src/octop_browser/record/settings.py:34`） | 丢弃超限事件 | 同上 |
| nonce 校验 | `_on_binding_called` (`src/octop_browser/record/recorder.py:273-274`) | `payload.nonce != self.nonce`（`secrets.token_urlsafe(32)`，`:73`） | 丢弃，防止跨会话串扰 | 无 |
| 输入脱敏 | `redact_event` (`src/octop_browser/record/privacy.py:74-80`) | `input_policy == "mask-all"` 或 `mask-sensitive` 且 `is_sensitive_target(target)` 为真 | `value` 替换为 `{{sensitive_value}}` 并置 `redacted=True` | 写盘内容无明文密码 |
| URL 脱敏 | `redact_url` (`src/octop_browser/record/privacy.py:27-40`) | query key 小写命中 `URL_KEYS`（11 项，`:12-24`） | 值替换为 `***`；`policy=="none"` 时原样返回 | 写盘 URL 无 token |
| 页面打开识别 | `_attach_known_targets` (`src/octop_browser/record/recorder.py:209-218`) | `target_id not in _baseline_target_ids` 时记 `page_opened` | 新标签页被记录，`initial` 标记首个 target | 事件流增项 |
| 事件折叠白名单 | `_filter_events` (`src/octop_browser/record/semantic.py:353-370`) | `kind in allowed`（13 类：`recorder_installed`/`click`/`input` 等） | 不相关 kind 直接丢弃 | 步骤数减少 |
| 低信号点击过滤 | `_is_low_signal_result_click` (`src/octop_browser/record/semantic.py:277-316`) | 文本长度 `>= 160` 且 tag 属 `div/section/article/main/body` 且选择器全含 `nth-of-type` | 跳过该点击，保留前置搜索意图 | 回放更稳定 |
| 变量推断 | `_var_for` (`src/octop_browser/record/semantic.py:122-170`) | 值已是 `{{...}}`、`hay` 含 email/搜索词/日期 | 生成 `sensitive_value`/`email`/`query`/`date`/稳定字段名 | `steps.json.inputs` 增项 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> recording: record start / dispatch start
    recording --> stopped: record stop / generate_steps=true
    recording --> stopped: daemon shutdown
    recording --> failed: 录制异常终止
    stopped --> [*]: 产物写入 rec_<id>/
```

- **不变量**：`manifest.status` 的取值只能是 `recording|stopped|failed`（`src/octop_browser/record/models.py:9`）；`events.jsonl` 采用追加写并在每行 `flush()`（`src/octop_browser/record/store.py:82-86`），不得整体覆盖；`manifest.json` 采临时文件 + `replace` 原子写（`src/octop_browser/record/store.py:64-76`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 守护进程不可达 | `src/octop_browser/record/daemon.py:152-159` | 返回 `ok=False` 标准错误包络，CLI 退出码 1 |
| 重复 start | `src/octop_browser/record/daemon.py:44-49` | 拒绝并返回当前 `active` 摘要 |
| stop 传入错误 id | `src/octop_browser/record/daemon.py:68-72` | 报错且不停止会话 |
| 事件 payload 非法 JSON | `src/octop_browser/record/recorder.js` 回传后 `src/octop_browser/record/recorder.py:269-272` | `json.JSONDecodeError` 直接丢弃 |
| 目标标签关闭 | `src/octop_browser/record/recorder.py:224-229` | 从 `_clients` 移除并关闭对应 CDPClient |
| 写入目标不可写 | `src/octop_browser/record/store.py:20-26` | `chmod(0700)` 失败静默继续；目录创建失败由调用方异常捕获 |
| 关闭时仍有轮询任务 | `src/octop_browser/record/recorder.py:136-150` | 先 cancel `_poll_task` 再逐个关闭 CDPClient |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增注入事件类型：在 `recorder.js` 的 `emit()` 调用点新增 `kind` → 同步 `_filter_events` 白名单（`src/octop_browser/record/semantic.py:353-370`）与 `_build_steps` 分支（`:396-593`）→ 补 `tests/unit/test_record_replay_semantic.py`。
2. 修改脱敏键集合：同时更新 Python 侧 `URL_KEYS`/`SENSITIVE_RE`（`src/octop_browser/record/privacy.py:11-24`）与注入脚本侧副本（`src/octop_browser/record/injected/recorder.js:13-17`），否则双层脱敏不一致。
3. 修改事件字典字段：必须同步 `src/octop_browser/record/injected/recorder.js:201-232` 的 `describeElement`、`TargetDescriptor`（`src/octop_browser/record/models.py:46-66`）、`_compact_target`（`src/octop_browser/record/semantic.py:44-79`）与 `match_target`（`src/octop_browser/record/matcher.py:19-62`）。
4. 必跑回归：`uv run pytest tests/unit/test_record_daemon_client.py tests/unit/test_record_replay_semantic.py tests/unit/test_record_replay_store_skill.py -q`。
