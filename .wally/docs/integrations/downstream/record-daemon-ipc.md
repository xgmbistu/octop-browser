---
kind: downstream-contract
scope: record-daemon-ipc
status: draft
origin: generated
source_paths: [src/octop_browser/record/daemon.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/record/settings.py]
symbols: [RecordDaemon.dispatch, send_request, ensure_daemon, start_daemon_process, socket_path, pid_path, is_running]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：录制守护进程 Unix Socket IPC

`octop-browser record ...` 的多条子命令与 MCP 录制工具并不直接持有 `RecordSession`，而是把单行 JSON 请求写入本地 Unix domain socket，由常驻守护进程统一持有会话。本页展开请求字典键、响应字典键与守护进程启停契约；磁盘产物结构见 [录制制品模型](../../business/domain-models/recording-artifacts.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装文件 | `src/octop_browser/record/daemon.py` | `src/octop_browser/record/daemon.py:1-18` |
| 传输 | `asyncio.start_unix_server` + `asyncio.open_unix_connection`，一请求一连接 | `src/octop_browser/record/daemon.py:114`, `src/octop_browser/record/daemon.py:149-151` |
| socket 路径 | `settings.base_dir / "daemon.sock"` | `src/octop_browser/record/daemon.py:132-133` |
| pid 路径 | `settings.base_dir / "daemon.pid"` | `src/octop_browser/record/daemon.py:136-137` |
| 默认 base_dir | `BROWSER_RECORD_REPLAY_DIR` 或 `state_dir() / "record-replay"` | `src/octop_browser/record/settings.py:24-29` |
| 帧格式 | JSON 对象 + 单个换行符；响应同样以 `\n` 结尾 | `src/octop_browser/record/daemon.py:29-34`, `src/octop_browser/record/daemon.py:160-165` |
| 默认请求超时 | `5.0s`；`is_running` 用 `1.0s` | `src/octop_browser/record/daemon.py:140`, `src/octop_browser/record/daemon.py:170` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `send_request({"command": "start", ...})` | `cli._run_record` 的 `start` 分支、`mcp_server.call_tool` | [WF-02](../../business/wf-record.md) | `src/octop_browser/cli.py:573-585`, `src/octop_browser/mcp_server.py:400-414` |
| `send_request({"command": "stop", ...})` | `cli._run_record` 的 `stop` 分支、MCP 同名工具 | WF-02 | `src/octop_browser/cli.py:548-556`, `src/octop_browser/mcp_server.py:415-424` |
| `send_request({"command": "status"})` | `cli` / MCP `browser_record_status` | WF-02 | `src/octop_browser/cli.py:546-547`, `src/octop_browser/mcp_server.py:425-427` |
| `send_request({"command": "shutdown"})` | `cli._run_record` 的 `daemon-stop` | WF-02 | `src/octop_browser/cli.py:544-545` |
| `ensure_daemon()` | `cli` 的 `daemon-start`/`start`、MCP `browser_record_start` | WF-02 | `src/octop_browser/cli.py:542-543`, `src/octop_browser/mcp_server.py:401` |

## 3. 封装方法总清单（command 字全集）

| 序号 | `command` 值 | 用途 | 调度分支 | 源码锚点 |
|---|---|---|---|---|
| 1 | `ping` | 存活探测，返回 `active` 摘要 | `RecordDaemon.dispatch` | `src/octop_browser/record/daemon.py:41-42` |
| 2 | `start` | 启动录制会话（已有活动会话则拒绝） | `dispatch` | `src/octop_browser/record/daemon.py:43-63` |
| 3 | `stop` | 停止录制并可选生成步骤 | `dispatch` | `src/octop_browser/record/daemon.py:64-81` |
| 4 | `status` | 查询当前活动录制 | `dispatch` | `src/octop_browser/record/daemon.py:82-83` |
| 5 | `shutdown` | 先停止活动录制再关闭 server | `dispatch` | `src/octop_browser/record/daemon.py:84-90` |

未知 command 返回 `{"ok": False, "error": "Unknown command: <value>"}`（`:91`）。

## 4. 逐方法请求字典与响应解包契约

### 4.1 `start` 请求字典

| 请求键 | 类型 | 必填 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `command` | `str` | 是 | `"start"` | 字面量 | `src/octop_browser/cli.py:579`, `src/octop_browser/mcp_server.py:407` |
| `profile` | `str` | 否 | `"default"` | CLI `--profile` / MCP `arguments` | `src/octop_browser/cli.py:580`, `src/octop_browser/mcp_server.py:408` |
| `name` | `str | None` | 否 | `None` | CLI `--name` / MCP `arguments` | `src/octop_browser/cli.py:581`, `src/octop_browser/mcp_server.py:409` |
| `privacy` | `str` | 否 | `"mask-sensitive"` | CLI `--privacy` 枚举 `none|mask-sensitive|mask-all` | `src/octop_browser/cli.py:582`, `src/octop_browser/mcp_server.py:410` |
| `screenshots` | `str` | 否（CLI 传 `"off"`） | `"off"` | 仅 `cli.py` 显式写入；MCP 分支不传，由守护进程默认 | `src/octop_browser/cli.py:583` |

守护进程解包：`privacy` 映射为 `PrivacySettings(input_policy=request.privacy, url_query_policy="mask-sensitive", screenshot_policy=request.screenshots)`（`src/octop_browser/record/daemon.py:50-54`）。已有活动会话时返回 `ok=False`、`error="A recording is already active"` 并附 `active` 摘要（`:44-49`）。成功响应在 `start_in_process` 返回值上追加 `daemon: True`（`:62`）。

### 4.2 `stop` 请求字典

| 请求键 | 类型 | 必填 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `command` | `str` | 是 | `"stop"` | 字面量 | `src/octop_browser/cli.py:551`, `src/octop_browser/mcp_server.py:418` |
| `recording_id` | `str | None` | 否 | `None` | CLI `--recording-id` / MCP 参数 | `src/octop_browser/cli.py:552`, `src/octop_browser/mcp_server.py:419` |
| `name` | `str | None` | 否 | `None` | 传回 `skill_name` | `src/octop_browser/cli.py:554`, `src/octop_browser/mcp_server.py:420` |
| `generate_steps` | `bool` | 否 | `True` | CLI 用 `not args.no_generate_steps` 反转 | `src/octop_browser/cli.py:553`, `src/octop_browser/mcp_server.py:421` |

解包与校验：`recording_id` 若给出且不等于当前活动 id，返回 `ok=False` 并提示真实活动 id（`src/octop_browser/record/daemon.py:67-72`）；随后调用 `active.stop(generate_steps=..., skill_name=request.name or active_name)`，关闭会话、清空 `active`/`active_name`，并在结果上补 `ok=True`（`:73-81`）。`stop` 产出的 `steps/stepsPath/skillDraft` 键见 [`RecordSession.stop`](../../business/wf-record.md)。

### 4.3 响应字典全集

| 响应键 | 类型 | 出现条件 | 值来源 | 源码锚点 |
|---|---|---|---|---|
| `ok` | `bool` | 所有响应 | 成功 `True` / 失败 `False` | `src/octop_browser/record/daemon.py:42`, `src/octop_browser/record/daemon.py:80` |
| `error` | `str` | 失败响应 | 异常或校验文案 | `src/octop_browser/record/daemon.py:33`, `src/octop_browser/record/daemon.py:66` |
| `active` | `dict | None` | `ping`/`status`/冲突的 `start` | `_active_info()` | `src/octop_browser/record/daemon.py:93-101` |
| `active.recordingId` | `str` | 同上 | `manifest.recording_id` | `src/octop_browser/record/daemon.py:97` |
| `active.profile` | `str` | 同上 | `manifest.profile` | `src/octop_browser/record/daemon.py:98` |
| `active.startUrl` | `str` | 同上 | `manifest.target.start_url` | `src/octop_browser/record/daemon.py:99` |
| `active.events` | `int` | 同上 | `manifest.stats.events` | `src/octop_browser/record/daemon.py:100` |
| `recordingId`, `store`, `startUrl`, `name` | `str` | `start` 成功 | `start_in_process` 返回值 | `src/octop_browser/record/recorder.py:389-395` |
| `daemon` | `bool` | `start` 成功 | 固定 `True` | `src/octop_browser/record/daemon.py:62` |
| `events`, `steps`, `stepsPath`, `skillDraft` | `int/str` | `stop` 成功 | `RecordSession.stop` | `src/octop_browser/record/recorder.py:113-133` |
| `shutdown` | `bool` | `shutdown` 成功 | 固定 `True` | `src/octop_browser/record/daemon.py:90` |

CLI 输出规则：`json.dumps(data, ensure_ascii=False, indent=None if args.as_json else 2)`，退出码由 `data["ok"]` 决定（`src/octop_browser/cli.py:606-607`）。

### 4.4 守护进程启动与存活探测

| 环节 | 实现 | 源码锚点 |
|---|---|---|
| 启动命令 | `[sys.executable, "-m", "octop_browser.record.daemon"]` | `src/octop_browser/record/daemon.py:178` |
| 进程分离 | `start_new_session=True`（POSIX），三个标准流均为 `DEVNULL` | `src/octop_browser/record/daemon.py:179-186` |
| 就绪轮询 | 启动后最多 30 次、每次 0.1s 调 `is_running()` | `src/octop_browser/record/daemon.py:194-198` |
| 启动前清理 | socket 文件先 `unlink()`，避免残留占用；退出时清理 socket 与 pid | `src/octop_browser/record/daemon.py:108-113`, `src/octop_browser/record/daemon.py:121-129` |
| 不可达兜底 | `send_request` 捕获 `OSError`/`TimeoutError`，返回标准错误包络而非裸 errno | `src/octop_browser/record/daemon.py:148-159` |

## 5. 下游错误码拦截与翻译

| 下游条件 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|
| socket 不存在或连接超时 | `{"ok": False, "error": "Record daemon is not running. Start it with ..."}` | `src/octop_browser/record/daemon.py:152-159` |
| JSON 解析或 dispatch 抛异常 | `{"ok": False, "error": str(exc)}` | `src/octop_browser/record/daemon.py:32-33` |
| 重复 `start` | `{"ok": False, "error": "A recording is already active", "active": ...}` | `src/octop_browser/record/daemon.py:44-49` |
| `stop` 时无活动录制 | `{"ok": False, "error": "No active recording"}` | `src/octop_browser/record/daemon.py:64-66` |
| `recording_id` 不匹配 | `{"ok": False, "error": "Active recording is ..., not ..."}` | `src/octop_browser/record/daemon.py:68-72` |
| 守护进程未就绪 | `{"ok": False, "error": "Daemon did not start", ...pid/socket}` | `src/octop_browser/record/daemon.py:198` |

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **新增 command**：改 `RecordDaemon.dispatch` 分支 → 同步 CLI `_run_record` 与 MCP `call_tool` 的请求字典 → 补 `tests/unit/test_record_daemon_client.py`、`tests/unit/test_mcp_server.py`。
- **修改请求键名**：CLI 与 MCP 两条调用链都要同步；`screenshots` 键仅 CLI 写入，MCP 依赖守护进程默认值，删掉默认值会导致 MCP 录制无截图策略。
- **修改 socket/pid 路径**：`BROWSER_RECORD_REPLAY_DIR` 的文档、`ensure_daemon` 与 `send_request`、以及 `recording_summary` 输出路径都要一起更新。
- **特殊协议陷阱**：一帧一连接，不可复用长连接；`stop` 的 `generate_steps` 用布尔值，CLI 通过 `--no-generate-steps` 取反而非直接传 false；守护进程重启后内存态 `active` 丢失，但磁盘制品仍可通过 `record list` 查看。
