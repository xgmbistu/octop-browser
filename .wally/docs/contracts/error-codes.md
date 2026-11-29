---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/cdp/launcher.py, src/octop_browser/record/daemon.py, src/octop_browser/record/replay.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py]
symbols: [CDPSessionError, _error_result, _is_disconnected_error, terminate_browser, send_request, _run_verification]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md]
---

# 错误码、异常传播与降级标识字典

本仓没有数字错误码枚举；错误以异常类型、`ToolResult.success=False` 的错误字符串、CLI 退出码与 MCP `ERROR: ` 前缀表达。**源码中未出现名为 `degraded` 的字面量**，下节第 4 表按真实字面量记录等价降级标记，未做推测。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外状态 / 错误结构 | 是否阻断写盘或重试 |
|---|---|---|---|
| `browser_tool` (`src/octop_browser/tool_interface.py:120-123`) | 未知 action | `ToolResult(success=False, error="Unknown action ... Valid: [...]")` | 阻断，不建会话 |
| `browser_tool` (`src/octop_browser/tool_interface.py:167-168`) | 建会话任意异常 | `Failed to create session: <exc>` | 阻断，不写 `_registry` |
| `browser_tool` (`src/octop_browser/tool_interface.py:183-184`) | `TypeError`（参数不匹配） | `Invalid parameters for '<action>': <exc>` | 阻断，不重试 |
| `browser_tool` (`src/octop_browser/tool_interface.py:185-210`) | `CDPSessionError` 且文案含断线 | 丢弃旧会话，重建后重试一次；仍失败返回错误结果 | 最多重试一次 |
| `cli._format_result` / `_run_action` (`src/octop_browser/cli.py:502-534`) | 失败 `ToolResult` | stderr 输出 `ERROR: <error>`，退出码 1 | 阻断命令成功 |
| `cli._run_record` (`src/octop_browser/cli.py:604-607`) | 任意异常 | `{"ok": False, "error": str(exc)}`，退出码 1 | 阻断 |
| `cli._run_replay` (`src/octop_browser/cli.py:616-623`) | 任意异常 | `{"status": "failed", "error": str(exc)}`，退出码 1 | 阻断 |
| `mcp.call_tool` (`src/octop_browser/mcp_server.py:476-479`) | 失败 `ToolResult` | `TextContent("ERROR: <error>")` | 阻断 |
| `mcp.call_tool` (`src/octop_browser/mcp_server.py:32-33` 守护侧) | dispatch 任意异常 | `{"ok": False, "error": str(exc)}` | 阻断 |
| `CDPClient.send` (`src/octop_browser/cdp/client.py:100-114`) | `TimeoutError` / 其他异常 / 响应含 `error` | 统一抛 `CDPSessionError` | 阻断当前命令 |

## 2. 对外接口与领域层错误全表

| 错误码 / 异常类型 / 关键错误前缀 | 产出函数与精确源码行 | 精确触发条件 | 调用方处置动作 |
|---|---|---|---|
| `CDPSessionError("Not connected")` | `src/octop_browser/cdp/client.py:83-84` | `send` 时 `_ws is None` | 建会话后重试 |
| `CDPSessionError("Timeout waiting for response to <method>")` | `src/octop_browser/cdp/client.py:100-104` | 等待响应超过 `cdp_timeout`（默认 30s） | 检查页面是否卡死或调高超时配置 |
| `CDPSessionError("CDP send failed for <method>: <exc>")` | `src/octop_browser/cdp/client.py:107-109` | WebSocket 发送/等待出现非超时异常 | 查看 underlying exc |
| `CDPSessionError("CDP error for <method>: <error>")` | `src/octop_browser/cdp/client.py:113-114` | CDP 响应含 `error` 字段 | 按 method 与 error 内容排查 |
| `CDPSessionError("Connection lost: <exc>")` | `src/octop_browser/cdp/client.py:172-176` | 接收循环异常 | 触发重连判定 |
| `ValueError("Invalid browser mode ...")` | `src/octop_browser/mode.py:35-39` | `BROWSER_USE_MODE`/`mode` 非三者之一 | 修正配置值 |
| `ValueError("Unknown DOM level: ...")` | `src/octop_browser/dom/builder.py:184` | 非法 DOM 层级 | 使用四枚举值 |
| `ValueError("Must provide ref, selector, or (x, y)")` | `src/octop_browser/actions/interact.py:60` | `click` 目标三缺 | 补目标参数 |
| `ValueError("Must provide ref or selector")` | `src/octop_browser/actions/interact.py:270` | `select_value` 无目标 | 补目标参数 |
| `CDPSessionError("Ref '<ref>' not found. Call dom_tree() first.")` | `src/octop_browser/actions/interact.py:44`, `:150`, `:238`, `src/octop_browser/actions/capture.py:133-135` | ref 不在 `RefCache` 中 | 重新 `dom_tree` 取新 ref |
| `CDPSessionError("Selector '<selector>' matched no elements.")` | `src/octop_browser/actions/interact.py:54-55` | `DOM.querySelector` 返回 nodeId 0 | 修正选择器 |
| `CDPSessionError("Could not resolve ref '<ref>'.")` | `src/octop_browser/actions/interact.py:241-242` | `DOM.resolveNode` 无 objectId | 重新取 DOM 快照 |
| `ToolResult(error="Navigation failed for <url>: <errorText>")` | `src/octop_browser/actions/navigate.py:38-45` | `Page.navigate` 返回 errorText | 检查 URL 与网络 |
| `ToolResult(error="Page.captureScreenshot returned empty data")` | `src/octop_browser/actions/capture.py:171-183` | 截图 base64 为空 | 检查页面状态 |
| `ToolResult(error="<JS description>")` | `src/octop_browser/actions/js_eval.py:28-40` | `Runtime.evaluate` 返回 `subtype=="error"` | 修正 JS 表达式 |
| `ToolResult(error="Timeout waiting for condition")` | `src/octop_browser/session.py:500-557` | `wait` 超过 `timeout_ms` | 放宽超时或修正条件 |
| `RuntimeError("Cannot switch tabs when connected via BROWSER_USE_CDP_WS_URL")` | `src/octop_browser/session.py:107-110` | 直连模式下调用 `switch_to_target` | 改用远端自带标签管理 |
| `RuntimeError("No page target found for tab <id>")` | `src/octop_browser/session.py:133-134` | target id 不存在或无 WS URL | 重新 `list_tabs` |
| `RuntimeError("Chrome/Chromium not found...")` | `src/octop_browser/cdp/launcher.py:525-531` | 四级查找均未命中 | 运行 `install-browser` |
| `RuntimeError("Cannot launch Chrome on remote host ...")` | `src/octop_browser/cdp/launcher.py:517-523` | 非回环 host 且端口未在用 | 远端手动启动或设 `BROWSER_USE_CDP_WS_URL` |
| `RuntimeError("Chrome exited immediately (returncode=...) ...")` | `src/octop_browser/cdp/launcher.py:377-380` | 启动进程提前退出 | 看 stderr 尾部（缺库/沙箱/无 DISPLAY） |
| `RuntimeError("Chrome did not start ... after N attempts")` | `src/octop_browser/cdp/launcher.py:395-398` | 轮询耗尽 | 看 stderr 尾部与端口配置 |
| `RuntimeError("No open page found in Chrome")` | `src/octop_browser/cdp/launcher.py:648-649` | 无页面且创建失败 | 检查 Chrome 状态 |
| `{"ok": False, "error": "Record daemon is not running. Start it with ..."}` | `src/octop_browser/record/daemon.py:152-159` | Unix socket 连接失败或超时 | 先 `record daemon-start` |
| `{"ok": False, "error": "A recording is already active"}` | `src/octop_browser/record/daemon.py:44-49` | 重复 start | 先停止当前录制 |
| `{"ok": False, "error": "No active recording"}` | `src/octop_browser/record/daemon.py:64-66` | 无会话时 stop | 先 start |
| `{"ok": False, "error": "Active recording is ..., not ..."}` | `src/octop_browser/record/daemon.py:68-72` | stop 传入 id 不匹配 | 使用返回的 recordingId |
| `{"ok": False, "error": "Daemon did not start"}` | `src/octop_browser/record/daemon.py:198` | 30×0.1s 探活失败 | 检查 `BROWSER_RECORD_REPLAY_DIR` 权限 |
| `{"ok": False, "error": "Unknown command: ..."}` | `src/octop_browser/record/daemon.py:91` | 未识别 command | 核对 IPC 契约 |
| `RuntimeError("Recording has no replayable steps")` | `src/octop_browser/record/replay.py:45-46` | `steps.json` 为空 | 重新生成步骤 |
| `RuntimeError("Recording has no executable steps")` | `src/octop_browser/record/replay.py:282-284` | 全是 skipped | 检查录制内容 |
| `RuntimeError("Could not match target for <id>: <target>")` | `src/octop_browser/record/replay.py:159-161` | 匹配分低于 45 且无兜底 | 刷新 DOM 或人工介入 |
| `{"status": "failed", "error": "<exc>"}` | `src/octop_browser/record/replay.py:292-295` | 回放任意异常 | 看 `failureArtifacts` |

## 3. 下游错误码 → 本仓错误翻译矩阵

| 下游系统 | 下游原始错误 | 本仓拦截位置 | 翻译后的本仓错误 / 降级返回值 |
|---|---|---|---|
| Chrome CDP | 响应含 `error` | `src/octop_browser/cdp/client.py:113-114` | `CDPSessionError`，再由 `browser_tool` 转 `ToolResult.error` |
| Chrome CDP | `subtype == "error"` 的 JS 结果 | `src/octop_browser/actions/js_eval.py:28-40` | `ToolResult(success=False, error=description)` |
| Chrome HTTP debug | 子进程 returncode != 0 | `src/octop_browser/cdp/launcher.py:374-380` | `RuntimeError` + stderr tail |
| 注入脚本回传 | payload 超过 `max_event_bytes` 或超速率或 nonce 不符 | `src/octop_browser/record/recorder.py:264-285` | 静默丢弃，不写盘 |
| Playwright 安装器 | rc != 0 或所有源失败 | `src/octop_browser/install.py:352-358`, `src/octop_browser/install.py:600-602` | 同步版 `False`；流式版 `{"done": True, "success": False, "error": ...}` |
| Playwright 验证 | returncode 127 / stderr 含 `shared libraries` | `src/octop_browser/install.py:256-267` | 精确缺库提示 + `manual_hint()` |
| Unix socket 守护进程 | `OSError`/`TimeoutError` | `src/octop_browser/record/daemon.py:148-159` | 标准 `ok=False` 包络，不泄漏 errno |

## 4. 后台异步任务失败与降级标识表（真实字面量）

| 标识字符串字面量 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `"skipped"` | `src/octop_browser/record/replay.py:213`, `:270`, `:413` | 风险 URL、未知步骤 kind、不支持的验证 type | 不执行该步骤，继续后续步骤 |
| `"transient_auth_or_risk_redirect"` | `src/octop_browser/record/replay.py:215` | `is_transient_auth_or_risk_url` 命中 | 跳过该导航，不写 CDP 副作用 |
| `"not-found"` | `src/octop_browser/record/matcher.py:61`, `src/octop_browser/record/replay.py:165` | 匹配分低于 `45` | 尝试 selector/xpath/bbox 兜底，否则失败 |
| `"selector/xpath"` / `"bbox"` | `src/octop_browser/record/replay.py:489`, `:496` | 兜底策略命中 | 用 JS 注入或坐标点击替代 ref |
| `"OK"` / `"FAILED"` / `"(no output)"` | `src/octop_browser/mcp_server.py:386-388` | 安装器终态与日志聚合 | 文本形式回报调用方 |
| `"unknown"` | `src/octop_browser/cli.py:52` | 包元数据缺失时 `--version` | 返回字符串 `unknown` |
| `"(no message)"` | `src/octop_browser/cli.py:507` | 失败结果 `error` 为空 | CLI 输出占位，避免空 stderr |
| `"No tab_id supplied; nothing to close."` | `src/octop_browser/session.py:778` | `close_tab()` 无参数 | 返回 `success=True` 而非报错 |
| 5 秒加载等待超时被静默吞掉 | `src/octop_browser/actions/navigate.py:46-49` | `Page.loadEventFired` 未在 5s 内到达 | 仍返回 `success=True`，可能拿到未加载完的 DOM |
| Linux 系统依赖安装失败仍继续验证 | `src/octop_browser/install.py:360-369` | 所有包管理器命令失败 | 由 `verify_chromium` 给出精确缺库诊断 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 修改 `CDPSessionError` 文案：直接改变 `browser_tool._is_disconnected_error` 的重连判定（`src/octop_browser/tool_interface.py:83-88`），必须同步并跑 `tests/unit/test_tool_interface.py`。
- 新增错误字面量：同步本页 → [排障 Runbook](../operations/runbook-and-observability.md) → 对应单测断言。
- 修改 CLI 退出码或 MCP `ERROR: ` 前缀：客户端脚本可能依赖，需评估兼容性并更新 [CLI 契约](api/cli.md)、[MCP 契约](api/mcp.md)。
- 修改匹配阈值 `45`（`src/octop_browser/record/matcher.py:60`）：影响 `not-found` 标识出现频率，跑 `tests/unit/test_record_replay_semantic.py`。
