---
kind: api-contract
scope: cli-commands
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/tool_interface.py]
symbols: [_build_parser, _action_kwargs, _run_action, _run_record, _run_replay, main]
upstream: [contracts/api-reference.md]
downstream: [contracts/error-codes.md, integrations/topology-and-mapping.md]
---

# CLI 子命令精确契约（33 项）

逐命令列出位置参数、关键选项、动作映射与退出码。公共选项 `--profile`（默认 `default`）与 `--json` 由 `_add_common_args` 注入（`src/octop_browser/cli.py:55-67`）；`--headed/--headless/--auto` 由 `_add_mode_args` 注入且仅首次调用 per profile 生效（`src/octop_browser/cli.py:70-93`）。

## 1. 浏览器动作命令（22 项）

| 命令 | 位置参数 | 关键选项 | 映射动作 | 源码锚点 |
|---|---|---|---|---|
| `navigate` | `url` | 公共 + mode | `navigate` | `src/octop_browser/cli.py:141-144`, `src/octop_browser/cli.py:433-434` |
| `open` | `urls...`（`nargs="+"`） | 公共 + mode | `list_tabs`（传 `urls`） | `src/octop_browser/cli.py:147-164`, `src/octop_browser/cli.py:520-521` |
| `dom-tree` | 无 | `--level` 枚举 `minimal/interactive/full/structured`，默认 `interactive` | `dom_tree` | `src/octop_browser/cli.py:167-185`, `src/octop_browser/cli.py:435-436` |
| `screenshot` | 无 | `--full-page`, `--element-ref`, `--path` | `screenshot` | `src/octop_browser/cli.py:188-198`, `src/octop_browser/cli.py:437-443` |
| `click` | 无 | `--ref`/`--selector`/`--xy X Y` 三选一必填 | `click` | `src/octop_browser/cli.py:201-209`, `src/octop_browser/cli.py:444-450` |
| `type` | `text` | `--ref` 或 `--selector`（可选） | `type` | `src/octop_browser/cli.py:212-218`, `src/octop_browser/cli.py:451-456` |
| `fill` | `text` | `--ref` 或 `--selector`（可选） | `fill` | `src/octop_browser/cli.py:221-227`, `src/octop_browser/cli.py:457-462` |
| `press` | `key` | 公共 + mode | `press` | `src/octop_browser/cli.py:230-233`, `src/octop_browser/cli.py:463-464` |
| `wait` | 无 | `--url-contains`, `--text`, `--selector`, `--timeout-ms`（默认 10000） | `wait` | `src/octop_browser/cli.py:236-242`, `src/octop_browser/cli.py:465-472` |
| `select` | `value` | `--ref` 或 `--selector` 必填 | `select` | `src/octop_browser/cli.py:245-251`, `src/octop_browser/cli.py:473-478` |
| `scroll` | 无 | `--direction` 枚举 `up/down/left/right` 默认 `down`, `--amount` 默认 300 | `scroll` | `src/octop_browser/cli.py:254-260`, `src/octop_browser/cli.py:479-481` |
| `hover` | `ref` | 公共 + mode | `hover` | `src/octop_browser/cli.py:263-266`, `src/octop_browser/cli.py:482-483` |
| `eval-js` | `expression` | 公共 + mode | `eval_js` | `src/octop_browser/cli.py:269-272`, `src/octop_browser/cli.py:484-485` |
| `go-back` | 无 | 公共 + mode | `go_back` | `src/octop_browser/cli.py:275-282` |
| `go-forward` | 无 | 公共 + mode | `go_forward` | `src/octop_browser/cli.py:275-282` |
| `reload` | 无 | 公共 + mode | `reload` | `src/octop_browser/cli.py:275-282` |
| `new-tab` | 无 | `--url`（默认 None） | `new_tab` | `src/octop_browser/cli.py:285-288`, `src/octop_browser/cli.py:486-488` |
| `switch-tab` | `tab_id` | 公共 + mode | `switch_tab` | `src/octop_browser/cli.py:290-293`, `src/octop_browser/cli.py:489-490` |
| `close-tab` | 无 | `--tab-id`（默认 None） | `close_tab` | `src/octop_browser/cli.py:295-298`, `src/octop_browser/cli.py:491-493` |
| `list-tabs` | 无 | 公共 + mode | `list_tabs` | `src/octop_browser/cli.py:300-302` |
| `close-session` | 无 | `--kill`，公共（无 mode） | `close_session` | `src/octop_browser/cli.py:305-317`, `src/octop_browser/cli.py:494-496` |
| `install-browser` | 无 | `--quiet` | 不走 `browser_tool`，直接 `ensure_chromium` | `src/octop_browser/cli.py:125-138`, `src/octop_browser/cli.py:637-643` |

连字符命令经 `_ACTION_ALIAS` 归一化（`src/octop_browser/cli.py:413-423`）：`dom-tree→dom_tree`、`eval-js→eval_js`、`go-back→go_back`、`go-forward→go_forward`、`new-tab→new_tab`、`switch-tab→switch_tab`、`close-tab→close_tab`、`list-tabs→list_tabs`、`close-session→close_session`。

## 2. 录制子命令（10 项）

| 命令 | 参数 | 请求字典 / 行为 | 源码锚点 |
|---|---|---|---|
| `record doctor` | `--profile`, `--json` | `RecordController.doctor(profile)` | `src/octop_browser/cli.py:323-325`, `src/octop_browser/cli.py:540-541` |
| `record daemon-start` | `--json` | `ensure_daemon()` | `src/octop_browser/cli.py:327-330`, `src/octop_browser/cli.py:542-543` |
| `record daemon-stop` | `--json` | `send_request({"command": "shutdown"})` | `src/octop_browser/cli.py:332-335`, `src/octop_browser/cli.py:544-545` |
| `record status` | `--json` | `send_request({"command": "status"})` | `src/octop_browser/cli.py:337-338`, `src/octop_browser/cli.py:546-547` |
| `record stop` | `--recording-id`, `--name`, `--no-generate-steps`, `--json` | `{"command":"stop","recording_id":...,"generate_steps":not ...,"name":...}` | `src/octop_browser/cli.py:340-344`, `src/octop_browser/cli.py:548-556` |
| `record start` | `--profile`, `--name`, `--duration` (默认 0.0), `--privacy` 枚举 `none/mask-sensitive/mask-all` 默认 `mask-sensitive`, `--json` | `--duration>0` 走 `start_in_process` 后 sleep；否则 `ensure_daemon` + `{"command":"start",...,"screenshots":"off"}` | `src/octop_browser/cli.py:346-366`, `src/octop_browser/cli.py:557-585` |
| `record list` | `--json` | `RecordingStore().list_recordings()` | `src/octop_browser/cli.py:368-369`, `src/octop_browser/cli.py:586-592` |
| `record show` | `recording_id`, `--json` | `RecordingStore().recording_summary(...)` | `src/octop_browser/cli.py:371-375`, `src/octop_browser/cli.py:593-594` |
| `record generate-steps` | `recording_id`, `--json` | `controller.generate_steps(...)` | `src/octop_browser/cli.py:377-381`, `src/octop_browser/cli.py:595-596` |
| `record generate-skill` | `recording_id`, `--name`, `--json` | `controller.generate_skill(..., skill_name=...)` | `src/octop_browser/cli.py:383-388`, `src/octop_browser/cli.py:597-598` |

## 3. 回放子命令（1 项）

| 命令 | 参数 | 行为 | 源码锚点 |
|---|---|---|---|
| `replay run` | `recording_id`, `--profile` 默认 `default`, `--input key=value`（可重复）, `--json` | `ReplayRunner().run(recording_id, profile, inputs)`；退出码由 `status=="passed"` 决定 | `src/octop_browser/cli.py:391-402`, `src/octop_browser/cli.py:610-623` |

## 4. 入参 / 出参与错误分支规则

- **入参位置**：`_action_kwargs` 把 argparse Namespace 转成 `browser_tool(**kwargs)`，只写入显式提供的键（如 `click` 的 `--ref`/`--selector`/`--xy` 互斥，`src/octop_browser/cli.py:444-450`）。
- **出参**：`_format_result` 对 `--json` 调 `result.model_dump(mode="json")`；对文本结果直接返回字符串 content，dict content 则 `json.dumps(..., ensure_ascii=False)`（`src/octop_browser/cli.py:502-511`）。
- **错误分支**：浏览器动作失败写 stderr、退出码 1（`src/octop_browser/cli.py:531-534`）；`record` 分支由 `data["ok"]` 判定（`:607`）；`replay` 由 `data["status"]=="passed"` 判定（`:623`）。
- **版本查询**：`--version` 调 `_package_version()`，包元数据缺失时返回字符串 `unknown`（`src/octop_browser/cli.py:47-52`, `:111-116`）。
- **错误字典**：见 [错误码字典](../error-codes.md)；参数到 CDP 字典的映射见 [字段映射](../../integrations/topology-and-mapping.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增子命令：`_build_parser` → `_ACTION_ALIAS`（若需重命名）→ `_action_kwargs` → 同步 MCP `_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）与 [入向接口总表](../api-reference.md)。
2. 确认参数能被 `browser_tool`（`src/octop_browser/tool_interface.py:91`）接收；修改默认值：`wait --timeout-ms`（`src/octop_browser/cli.py:240`）、`dom-tree --level`（`:182`）、`scroll --direction/--amount`（`:255-258`）需与 MCP Schema、会话方法默认值一致。
3. 修改输出格式：同步 `tests/unit/test_cli.py` 与 [工具返回模型](../../business/domain-models/tool-result.md)。
