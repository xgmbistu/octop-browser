---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop_browser/session.py, src/octop_browser/tool_interface.py, src/octop_browser/cdp/launcher.py, src/octop_browser/record/daemon.py, src/octop_browser/record/store.py, src/octop_browser/record/replay.py, src/octop_browser/install.py]
symbols: [metrics_summary, _tail_stderr, send_request, recording_summary, _write_report, verify_chromium]
upstream: [contracts/error-codes.md]
downstream: []
---

# 可观测性信号与故障定位决策树（Agent Runbook）

本仓无集中日志系统或 HTTP 健康检查。可用信号分四类：`ToolResult.metrics`、CLI/MCP 错误文本、Chrome 启动期 stderr 尾部、录制/回放磁盘制品。以下按症状给出确定性排查路径。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点 |
|---|---|---|---|
| 会话累计指标 | `BrowserSession.metrics_summary()` | `total_actions`, `total_duration_ms`, `total_estimated_tokens`, `errors` | `src/octop_browser/session.py:875-881` |
| 单次动作指标 | `ToolResult.metrics` (`--json` 或 MCP 结构化输出，分发见 `src/octop_browser/tool_interface.py:91`） | `action`, `duration_ms`, `dom_nodes_scanned`, `estimated_tokens`, `screenshot_size_kb` | `src/octop_browser/models.py:10-17`, `src/octop_browser/cli.py:505` |
| Hook 事件 | `before_action` / `after_action` / `action_error` 回调 | `params.action`, `ActionMetrics`, 失败 `ToolResult` | `src/octop_browser/hooks.py:14-16`, `src/octop_browser/session.py:895-903` |
| Chrome stderr 尾部 | `/json/version` 轮询失败时的 RuntimeError 文本 | 末 4096 字节，含缺库/沙箱/DISPLAY 线索 | `src/octop_browser/cdp/launcher.py:374-380`, `:401-417` |
| 录制状态 | `octop-browser record status` / `send_request({"command":"status"})` | `active.recordingId`, `active.events`, `active.startUrl` | `src/octop_browser/record/daemon.py:82-83`, `:93-101` |
| 录制摘要 | `octop-browser record show <id>` / `recording_summary` | `status`, `events`, `steps`, `eventsPath`, `stepsPath`, `skillDraft`, `latestReplayReport` | `src/octop_browser/record/store.py:135-162` |
| 回放报告 | `<id>/replay-reports/replay_<ts>.json` | `status`, `steps[].status/matchedBy/error`, `verification[]`, `failureArtifacts` | `src/octop_browser/record/replay.py:647-657`, `src/octop_browser/record/store.py:141-142` |
| 失败取证目录 | `<id>/replay-reports/failure_<stamp>_<step>/` | `reason.txt`, `dom_snapshot.json`, `screenshot.png` / `screenshot_error.txt` | `src/octop_browser/record/replay.py:425-467` |
| 安装验证 | `verify_chromium()` 返回 `(ok, message)` | 版本串或缺库诊断 | `src/octop_browser/install.py:230-272` |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：`Ref '<ref>' not found. Call dom_tree() first.`

1. 确认上一次 `dom_tree` 之后是否发生 `navigate`/`go_back`/`go_forward`/`reload`/`switch_tab`——这些动作都会 `ref_cache.invalidate()`（`src/octop_browser/actions/navigate.py:28`, `src/octop_browser/session.py:141`）。
2. 重新取 `dom_tree(level="interactive")` 或 `structured`，用新 ref 重试。
3. 若仍失败且使用 selector，检查 `DOM.querySelector` 是否返回 0（`src/octop_browser/actions/interact.py:53-55`）；考虑用 `data-testid`/role 稳定选择器。

### 症状 B：`Chrome did not start on host:port after N attempts` / `Chrome exited immediately`

1. 读错误文本中的 `Chrome stderr (tail)`（`src/octop_browser/cdp/launcher.py:393-398`）。
2. 含 `Failed to move to new namespace` 或 root 环境 → 加 `BROWSER_USE_NO_SANDBOX=1`（`:283-309`）。
3. 含 `shared libraries` → 跑 `octop-browser install-browser` 或按 `manual_hint()` 手工装包（`src/octop_browser/install.py:256-267`, `src/octop_browser/linux_deps.py:209-217`）。
4. 无 DISPLAY 且期望有界面 → 检查 `BROWSER_USE_MODE` 与 `DISPLAY`/`WAYLAND_DISPLAY`（`src/octop_browser/mode.py:43-52`）。
5. 端口被占用但并非 Chrome → 调整 `BROWSER_USE_CDP_PORT_START` 或清理残留 profile 锁（`src/octop_browser/cdp/launch_prep.py:82-98`）。

### 症状 C：`Record daemon is not running. Start it with ...`

1. 先执行 `octop-browser record daemon-start`（`src/octop_browser/record/daemon.py:190-198`）。
2. 检查 `BROWSER_RECORD_REPLAY_DIR` 指向的目录是否存在且可写，socket 残留可删除（`:108-113`）。
3. 若拉起后仍失败，看 `daemon.pid` 是否生成、`record status` 是否返回 `ok=True`（`:136-137`, `:168-173`）。

### 症状 D：回放 `status=failed` 且 `matchedBy=not-found`

1. 打开 `failureArtifacts.domSnapshotPath` 与 `reason.txt`（`src/octop_browser/record/replay.py:425-467`）。
2. 核对 `selectorCandidates`/`id`/`nameAttr` 是否仍存在；`match_target` 打分阈值为 45（`src/octop_browser/record/matcher.py:60`）。
3. 若页面结构变化，重录而非硬改坐标；若仅为敏感值缺失，补 `--input sensitive_value=...`（`src/octop_browser/record/replay.py:566-570`）。
4. 多标签场景检查 `target_map` 与 `switchTab`（`src/octop_browser/record/replay.py:307-327`）。

### 症状 E：截图报 `message too big` 或 code 1009

1. 提高 `BROWSER_USE_CDP_MAX_MESSAGE_SIZE`（默认 33554432，32 MiB）或设为 `0` 解除上限（`src/octop_browser/settings.py:171-177`）。
2. 避免 `full_page=True` 抓超长页面，改用视口截图 + 定向滚动（`src/octop_browser/actions/capture.py:14-22`）。

### 症状 F：Chrome 进程未被回收

1. 确认 `BROWSER_USE_IDLE_TIMEOUT_MINUTES > 0` 且 `cdp_ws_url` 未设置且 host 为回环地址（`src/octop_browser/idle.py:137-139`）。
2. 检查 `CDPClient.send_passive` 是否被误用为普通 send——passive 不刷新空闲期限（`src/octop_browser/cdp/client.py:118-122`）。
3. `reap_now` 失败会把 `_last_activity` 回拨重试（`src/octop_browser/idle.py:86-89`），必要时手工 `close-session --kill`。

## 3. 共变耦合与修改清单（Co-Change Playbook）

- 新增错误标识：同步 [错误码字典](../contracts/error-codes.md) 与本页决策树；补对应单测断言。
- 修改 stderr 捕获策略（`_tail_stderr` 的 4096 字节上限）：影响启动失败诊断完整性，跑 `tests/unit/test_launcher.py`。
- 修改回放报告键：同步 `recording_summary`（`src/octop_browser/record/store.py:141-162`）与 `tests/unit/test_record_replay_replay_runner.py`。
- 修改 idle 回收条件：同步 [WF-05](../business/wf-profile-persistence.md) 与 `tests/unit/test_idle.py`。
