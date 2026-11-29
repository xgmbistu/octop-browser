---
kind: component
scope: cli
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py]
symbols: [_build_parser, _action_kwargs, _run_action, _run_record, _run_replay, main, _ACTION_ALIAS]
upstream: [INDEX.md]
downstream: [contracts/api-reference.md, business/wf-browser-action.md]
---

# `cli`（CLI 交互组件）

`octop-browser` 是 `[project.scripts]` 注册的命令入口（`pyproject.toml:49-50`）。三条命令族——安装、浏览器动作、录制与回放——共用 `argparse` 命令树；浏览器动作经 `_ACTION_ALIAS` 归一化为 `browser_tool` 动作名，所有输出走统一的 JSON/文本格式化。

## 1. 路由视图 / 子命令分发表

| CLI 命令 | 入口函数 | 源码锚点 | 核心交互闭环 | 备注 |
|---|---|---|---|---|
| `install-browser` | `cli.main` | `src/octop_browser/cli.py:637-643` | 已有二进制则打印路径退出，否则 `ensure_chromium` | `--quiet` 抑制子进程输出 |
| `navigate`/`dom-tree`/`click`/`type`/`fill`/`press`/`wait`/`select`/`scroll`/`hover`/`eval-js` | `_run_action` | `src/octop_browser/cli.py:514-534` | 组装 kwargs → `browser_tool` → `_format_result` | `--profile`、`--json`、`--headed/--headless/--auto` 通用 |
| `go-back`/`go-forward`/`reload`/`new-tab`/`switch-tab`/`close-tab`/`list-tabs` | `_run_action` | `src/octop_browser/cli.py:275-302`, `:514-534` | 同上 | 通过 `_ACTION_ALIAS` 做连字符转下划线 |
| `open` | `_run_action` | `src/octop_browser/cli.py:146-164`, `:520-521` | `urls` → 动作强制改为 `list_tabs`，结果展示已开标签 | 首个 URL 成为活动标签 |
| `close-session` | `_run_action` | `src/octop_browser/cli.py:304-317` | `--kill` 时额外终止 Chrome | 默认仅断开 CDP，Chrome 存活 |
| `record doctor|daemon-start|daemon-stop|status|start|stop|list|show|generate-steps|generate-skill` | `_run_record` | `src/octop_browser/cli.py:537-607` | 通过 `RecordController` 或 `send_request` 与守护进程交互 | `--json` 控制缩进 |
| `replay run <id>` | `_run_replay` | `src/octop_browser/cli.py:610-623` | `--input key=value` 可重复；退出码由 `status=="passed"` 决定 | 无可执行步骤判失败 |

## 2. 状态容器与动作委托机制

- **模块核心状态变量**：CLI 进程本身无长驻状态；会话复用依赖 `tool_interface._registry`（`src/octop_browser/tool_interface.py:17`）与 profile 的 CDP 端口附着（`src/octop_browser/cdp/launcher.py:508-514`）。
- **命令别名表**：`_ACTION_ALIAS` 把 `dom-tree`/`eval-js`/`go-back` 等 9 个连字符命令映射为下划线动作（`src/octop_browser/cli.py:413-423`）；未命中时原样作为 action 名。
- **通用参数注入**：`_add_common_args` 为每个动作子命令加 `--profile` 与 `--json`（`src/octop_browser/cli.py:55-67`）；`_add_mode_args` 加互斥的 `--headed/--headless/--auto`（`:70-93`），仅首次调用 per profile 生效。
- **输出流选择**：成功写 stdout，失败写 stderr，退出码 `0/1`（`src/octop_browser/cli.py:531-534`）；`record`/`replay` 分支统一 `json.dumps(..., ensure_ascii=False)`。

## 3. 动作 → 后端 API 绑定矩阵

| CLI 子命令 | 处理函数 | 调用的后端接口 | 异步反馈机制 |
|---|---|---|---|
| 浏览器动作族 | `_run_action` (`src/octop_browser/cli.py:514`) | `browser_tool(action, profile, mode, **kwargs)` (`:523-525`) | 同步返回 `ToolResult`，`--json` 输出完整包络 |
| `record start`（`--duration > 0`） | `_run_record` (`src/octop_browser/cli.py:558-571`) | `RecordController.start_in_process` + `session.stop()` | 进程内会话，按秒数 sleep 后停止 |
| `record start`（默认） | `_run_record` (`src/octop_browser/cli.py:573-585`) | `ensure_daemon` + `send_request({"command": "start"})` | Unix socket 单行 JSON 请求 |
| `replay run` | `_run_replay` (`src/octop_browser/cli.py:610-623`) | `ReplayRunner.run(...)` | 同步返回报告 dict |

## 4. 共变耦合与修改清单（Co-Change Playbook）

1. 新增子命令：在 `_build_parser` 注册 subparser（`src/octop_browser/cli.py:96-404`）→ 若为浏览器动作则在 `_ACTION_ALIAS` 与 `_action_kwargs` 加映射（`:413-499`）→ 同步 MCP `_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）与 [入向接口参考](../contracts/api-reference.md)。
2. 修改参数默认值：CLI、MCP Schema 与 `browser_tool` 三处默认值必须一致，否则不同入口行为漂移；例如 `wait` 的 `timeout_ms=10000` 在 CLI（`:240`）、MCP（`src/octop_browser/mcp_server.py:151`）、会话（`:496`）三处定义。
3. 修改输出格式：影响脚本解析，需同步 `tests/unit/test_cli.py` 的断言。
4. **静态缓存破坏提醒**：CLI 无前端资源版本号问题；但若同步修改 `skills/octop-browser/SKILL.md` 的命令清单（`README.md:135-141`），需跑对应文档校验。
5. 必跑回归：`uv run pytest tests/unit/test_cli.py -q`；完整门禁见 [构建与单测映射](../operations/dev-and-test.md)。
