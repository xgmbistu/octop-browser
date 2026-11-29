---
kind: domain-model
scope: recording-artifacts
status: draft
origin: generated
source_paths: [src/octop_browser/record/models.py, src/octop_browser/record/store.py, src/octop_browser/record/settings.py, src/octop_browser/record/replay.py]
symbols: [RecordingManifest, StepsDocument, SemanticStep, TargetDescriptor, PrivacySettings, RecordingStore]
upstream: [business/domain-models/index.md]
downstream: [business/wf-record.md, business/wf-replay.md]
---

# 录制制品模型：`manifest.json` / `events.jsonl` / `steps.json`

录制子系统以 Pydantic 模型定义制品结构，由 `RecordingStore` 统一落盘；产出流程见 [WF-02](../wf-record.md)，消费流程见 [WF-03](../wf-replay.md)。模型字段大量使用 `alias` 转驼峰 JSON 键，`model_config.populate_by_name=True` 允许两种命名互操作；字段字典不得推测。

## 1. 实体与存储关系图

```mermaid
erDiagram
    RECORDING_MANIFEST ||--|| PRIVACY_SETTINGS : "privacy"
    RECORDING_MANIFEST ||--|| RECORDING_TARGET : "target"
    RECORDING_MANIFEST ||--|| RECORDING_STATS : "stats"
    RECORDING_MANIFEST ||--o{ EVENT_JSONL : "recordingId"
    EVENT_JSONL ||--o| STEPS_DOCUMENT : "SemanticProcessor"
    STEPS_DOCUMENT ||--o{ SEMANTIC_STEP : "steps"
    SEMANTIC_STEP ||--o| TARGET_DESCRIPTOR : "target"
    STEPS_DOCUMENT ||--o| SKILL_DRAFT : "draft.skill.md"
    STEPS_DOCUMENT ||--o| REPLAY_REPORT : "replay_*.json"
```

## 2. 精确字段字典（Exact Schema Dictionary）

### `PrivacySettings`（`src/octop_browser/record/models.py:14-17`）

| 字段 / JSON 键 | 类型 | 默认值 | 枚举值集合与业务约束 | 源码锚点 |
|---|---|---|---|---|
| `input_policy` | `str` | `"mask-sensitive"` | `none | mask-sensitive | mask-all` | `src/octop_browser/record/models.py:10`, `src/octop_browser/record/models.py:15` |
| `url_query_policy` | `str` | `"mask-sensitive"` | 同上 | `src/octop_browser/record/models.py:16` |
| `screenshot_policy` | `str` | `"off"` | `off | on-error | on-step-or-error | every-event` | `src/octop_browser/record/models.py:11`, `src/octop_browser/record/models.py:17` |

### `RecordingManifest`（`src/octop_browser/record/models.py:32-43`）

| 字段 / JSON 键 | 类型 | 必填 / 默认值 | 业务约束 | 源码锚点 |
|---|---|---|---|---|
| `schema_version` / `schemaVersion` | `str` | `"1.0"` | 固定版本 | `src/octop_browser/record/models.py:33` |
| `recording_id` / `recordingId` | `str` | 必填 | 目录名，`rec_YYYYmmdd_HHMMSS_<hex>` | `src/octop_browser/record/models.py:34`, `src/octop_browser/record/recorder.py:43-44` |
| `status` | `str` | `"recording"` | `recording | stopped | failed` | `src/octop_browser/record/models.py:35` |
| `created_at` / `createdAt` | `str` | 必填 | UTC ISO8601 | `src/octop_browser/record/models.py:36`, `src/octop_browser/record/recorder.py:39-40` |
| `ended_at` / `endedAt` | `str | None` | `None` | 停止时写 `_now()` | `src/octop_browser/record/models.py:37`, `src/octop_browser/record/recorder.py:111` |
| `profile` | `str` | `"default"` | 与浏览器 profile 同名 | `src/octop_browser/record/models.py:38` |
| `target` | `RecordingTarget` | 默认实例 | `target_id/start_url/end_url/title` | `src/octop_browser/record/models.py:20-25` |
| `privacy` | `PrivacySettings` | 默认实例 | 见上 | `src/octop_browser/record/models.py:40` |
| `stats` | `RecordingStats` | 默认实例 | `events: int = 0`, `steps: int = 0` | `src/octop_browser/record/models.py:27-30`, `src/octop_browser/record/models.py:41` |

### `TargetDescriptor` 与 `SemanticStep`（`src/octop_browser/record/models.py:46-88`）

| 字段 / JSON 键 | 类型 | 默认值 | 业务约束 | 源码锚点 |
|---|---|---|---|---|
| `TargetDescriptor.selectorCandidates` | `list[str]` | `[]` | 由注入脚本生成，最多 8 个（`src/octop_browser/record/injected/recorder.js:173`）；语义化时截断到 5 个（`src/octop_browser/record/semantic.py:68-70`） | `src/octop_browser/record/models.py:58-60` |
| `TargetDescriptor.bbox` | `dict[str,int] | None` | `None` | `x/y/width/height`，回放坐标兜底用 | `src/octop_browser/record/models.py:62` |
| `TargetDescriptor.extra` | `any` | 允许 | `extra="allow"` 保留注入脚本新增键 | `src/octop_browser/record/models.py:66` |
| `SemanticStep.id` | `str` | 必填 | `step_001` 递增编号 | `src/octop_browser/record/models.py:70`, `src/octop_browser/record/semantic.py:104-105` |
| `SemanticStep.kind` | `str` | 必填 | `open/navigate/new_tab/click/fill/select/set_checked/press/scroll_to` | `src/octop_browser/record/semantic.py:396-593` |
| `SemanticStep.value` / `key` / `expect` | `str | None` / `dict | None` | `None` | `value` 可为 `{{var}}`；`expect.urlContains` 用于回放验证 | `src/octop_browser/record/models.py:75-77`, `src/octop_browser/record/semantic.py:626-648` |
| `StepsDocument.schemaVersion` | `str` | `"1.0"` | 固定版本 | `src/octop_browser/record/models.py:81` |
| `StepsDocument.startUrl` | `str` | `""` | 取 `recorder_installed` 且 `seq<=1` 的页面 URL | `src/octop_browser/record/models.py:83`, `src/octop_browser/record/semantic.py:372-394` |
| `StepsDocument.inputs` | `list[dict]` | `[]` | 每项含 `name/kind/required`，可选 `example` | `src/octop_browser/record/models.py:84`, `src/octop_browser/record/semantic.py:167-170` |
| `StepsDocument.verification` | `list[dict]` | `[]` | 由最后一个带 `urlContains` 的步骤推导 `url_contains` | `src/octop_browser/record/models.py:86`, `src/octop_browser/record/semantic.py:665-669` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 载体 | 精确路径模板 | 权威写入方 | 读取消费方 | 并发与原子性 |
|---|---|---|---|---|
| 清单 | `<record-replay>/recordings/<id>/manifest.json` | `write_manifest` (`src/octop_browser/record/store.py:64-76`) | `read_manifest`, `recording_summary`（`:78`, `:135`） | `.json.tmp` + `replace` |
| 事件流 | `<id>/events.jsonl` | `append_event` (`src/octop_browser/record/store.py:82-86`) | `read_events` (`:88-97`), `SemanticProcessor` | 追加 + flush，权限 0600 |
| 步骤 | `<id>/steps.json` | `write_steps` (`src/octop_browser/record/store.py:99-109`) | `ReplayRunner.run` (`src/octop_browser/record/replay.py:31`) | 整体覆盖 |
| Skill | `<id>/draft.skill.md` / `final.skill.md` | `write_skill` (`src/octop_browser/record/store.py:116-119`) | 人工/Agent | 整体覆盖 |
| 回放报告 | `<id>/replay-reports/replay_<ts>.json` | `_write_report` (`src/octop_browser/record/replay.py:647-657`) | `recording_summary` (`src/octop_browser/record/store.py:141-142`) | 秒级时间戳 |
| 失败取证 | `<id>/replay-reports/failure_<stamp>_<step_id>/` | `_capture_failure_artifacts` (`src/octop_browser/record/replay.py:425-467`) | 人工排查 | 唯一时间戳含微秒 |

基础目录由 `BROWSER_RECORD_REPLAY_DIR` 决定，默认 `state_dir() / "record-replay"`（`src/octop_browser/record/settings.py:24-29`）；`state_dir()` 在 `~/.octop-browser` 不存在但旧版 `~/.harness-browser` 存在时复用旧目录（`src/octop_browser/settings.py:78-92`）。

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增 `SemanticStep.kind`：改模型（`src/octop_browser/record/models.py:69-77`）→ 语义化产出（`src/octop_browser/record/semantic.py:396-593`）→ 回放分支（`src/octop_browser/record/replay.py:47-271`）→ Skill 文案（`src/octop_browser/record/skill_generator.py:113-174`）→ 单测 `tests/unit/test_record_replay_store_skill.py`。
- 修改 alias 命名：所有 `model_dump(by_alias=True)` 的写入点（`src/octop_browser/record/store.py:70`, `:103`）与 `recording_summary` 的手工键名（`:143-162`）都要同步。
- 新增目录：同步 `create` 的子目录列表（`src/octop_browser/record/store.py:49-50`）与 [目录契约](../../operations/deployment-and-runtime.md)。
