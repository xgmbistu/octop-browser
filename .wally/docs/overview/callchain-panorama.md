---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cdp/launcher.py, src/octop_browser/record/daemon.py, src/octop_browser/record/replay.py, src/octop_browser/install.py]
symbols: [main, call_tool, browser_tool, BrowserSession.create, launch_or_attach, RecordDaemon.dispatch, ReplayRunner.run]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

本仓有四条主干链路：同步动作链（CLI/MCP/SDK 共用）、录制事件链、回放意图链、安装引导链。静态搜索在 `getattr` 动态分发、Unix socket、`subprocess` 与注入脚本处会断链，下列调用树与桥接表显式连接投递点与消费入口。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号 | 终点落点 | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 浏览器动作同步链 | 同步请求 | `browser_tool` (`src/octop_browser/tool_interface.py:91`) | Chrome CDP / PNG 文件 | [WF-01](../business/wf-browser-action.md) |
| `CC-02` | 录制事件采集链 | 异步常驻 | `RecordDaemon.dispatch` (`src/octop_browser/record/daemon.py:39`) | `events.jsonl` / `steps.json` / `draft.skill.md` | [WF-02](../business/wf-record.md) |
| `CC-03` | 回放意图执行链 | 同步逐步骤 | `ReplayRunner.run` (`src/octop_browser/record/replay.py:25`) | `replay_*.json` | [WF-03](../business/wf-replay.md) |
| `CC-04` | Chromium 安装链 | 子进程编排 | `ensure_chromium` (`src/octop_browser/install.py:280`) | Playwright 缓存 + 系统库 | [WF-04](../business/wf-install-browser.md) |

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：浏览器动作同步链

```text
CLI main (src/octop_browser/cli.py:631) / MCP call_tool (src/octop_browser/mcp_server.py:392) / SDK
  -> src/octop_browser/tool_interface.py:91 browser_tool(action, profile, ...)
    ├─ [guard] :120 action not in _KNOWN_ACTIONS -> _error_result
    ├─ [special] :125 close_session -> sess.close(kill) / terminate_browser
    ├─ [resolve] :57 _get_or_create_session
    │    └─ src/octop_browser/session.py:198 create
    │         ├─ [profile] src/octop_browser/profile.py:165 get_or_create -> 端口 + 粘性 target
    │         ├─ [mode] src/octop_browser/mode.py:55 resolve_headless
    │         └─ [connect] src/octop_browser/session.py:49 -> src/octop_browser/cdp/launcher.py:497 launch_or_attach
    │              └─ [if 端口未用] prepare_chrome_launch -> Popen(Chrome) -> _get_ws_url
    ├─ [dispatch] :180 getattr(sess, action)(**kwargs)
    │    ├─ navigate -> src/octop_browser/session.py:262 -> src/octop_browser/actions/navigate.py:25
    │    │    └─ [guard] ref_cache.invalidate() (:28) -> Page.navigate -> wait load (5s)
    │    ├─ click -> src/octop_browser/session.py:377 -> src/octop_browser/actions/interact.py:63
    │    │    └─ _resolve_coords(ref|selector|xy) -> DOM.getBoxModel -> Input.dispatchMouseEvent
    │    └─ dom_tree -> src/octop_browser/session.py:300 -> DOMBuilder.build(level)
    ├─ [hook] src/octop_browser/hooks.py:45 _fire(before_action/after_action/action_error)
    └─ [error] :183 TypeError -> Invalid parameters；:186 断线 -> drop + 重建 + 重试一次
```

### `CC-02`：录制事件采集链

```text
Command record start -> src/octop_browser/record/daemon.py:43 dispatch("start")
  -> src/octop_browser/record/recorder.py:350 start_in_process
       ├─ :331 _attach -> launch_or_attach + get_page_ws_url
       ├─ :45 RecordSession.start -> :165 _install_on_client
       │    ├─ Runtime.addBinding(name=__hbr_emit_<hex>)
       │    └─ Page.addScriptToEvaluateOnNewDocument(source=config + recorder.js)
       └─ :220 _poll_targets 每 0.5s 挂载新标签
注入脚本 src/octop_browser/record/injected/recorder.js:55 emit()
  -> Runtime.bindingCalled -> src/octop_browser/record/recorder.py:256 _on_binding_called
       ├─ [guard] binding/字节上限/限流/nonce/kind (:257-285)
       ├─ [privacy] src/octop_browser/record/privacy.py:61 redact_event
       └─ :240 _append -> store.append_event + write_manifest
Command record stop -> src/octop_browser/record/daemon.py:64 dispatch("stop")
  -> src/octop_browser/record/recorder.py:101 stop -> SemanticProcessor.process (:338)
  -> store.write_steps -> SkillGenerator.generate (:32) -> write_skill(draft=True)
```

### `CC-03`：回放意图执行链

```text
Command replay run -> src/octop_browser/record/replay.py:25 ReplayRunner.run
  ├─ store.read_steps (:31) -> [guard] steps 为空 -> RuntimeError
  ├─ 逐步骤 :47
  │    ├─ open/new_tab -> browser_tool("navigate"/"new_tab")
  │    ├─ click/fill/select/set_checked
  │    │    ├─ [multi-tab] :307 _switch_for_step_target -> browser_tool("switch_tab")
  │    │    ├─ dom_tree(structured) -> src/octop_browser/record/matcher.py:19 match_target
  │    │    ├─ [ref 命中] browser_tool(click|fill|select|eval_js)
  │    │    ├─ [ref 未命中] :469 _fallback_dom_action -> selector/xpath JS 或 bbox
  │    │    └─ [expect] :189 browser_tool("wait", url_contains=...)
  │    └─ navigate -> [guard] src/octop_browser/record/url_filter.py:11 风险 URL -> skipped
  ├─ [failure] :272 _capture_failure_artifacts -> reason.txt + dom_snapshot.json + screenshot.png
  ├─ [verify] :329 _run_verification -> wait / eval_js 断言
  └─ :647 _write_report -> replay_<ts>.json
```

### `CC-04`：Chromium 安装链

```text
install-browser (src/octop_browser/cli.py:637) -> ensure_chromium (src/octop_browser/install.py:280)
  ├─ [fast path] :294 chromium_executable + verify_chromium -> True
  ├─ [pip] :316 _playwright_available? -> _run_pip_install (uv pip / python -m pip)
  ├─ [download] :332 race_download_sources (playwright_download.py:108) -> 逐候选 playwright install chromium
  ├─ [deps] :361 _run_install_deps -> build_install_steps (linux_deps.py:220) -> apt/dnf/yum/...
  └─ [verify] :364 verify_chromium -> [exe, "--version"] timeout=10
MCP 形态：mcp_server.py:372 _handle_install_browser -> install_chromium_stream (:486) -> InstallEvent 序列
```

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

| 投递方符号 | 桥接机制 | 实际接收执行入口 | 载荷结构 |
|---|---|---|---|
| `browser_tool` (`src/octop_browser/tool_interface.py:180`) | `getattr(sess, action)` 动态路由 | `BrowserSession` 同名方法（如 `src/octop_browser/session.py:377`） | `**kwargs` dict |
| `cli._run_record` (`src/octop_browser/cli.py:577`) | Unix socket 单行 JSON | `RecordDaemon.handle` (`src/octop_browser/record/daemon.py:25-34`) | `{"command", "profile", "name", "privacy", ...}` |
| `mcp.call_tool` (`src/octop_browser/mcp_server.py:402`) | Unix socket 单行 JSON | `RecordDaemon.dispatch` (`src/octop_browser/record/daemon.py:39-91`) | 同上 |
| `RecordSession._install_on_client` (`src/octop_browser/record/recorder.py:170`) | CDP `Runtime.addBinding` | 注入脚本 `src/octop_browser/record/injected/recorder.js:55` `emit()` | `{"nonce", "schemaVersion", "event"}` |
| `launch_or_attach` (`src/octop_browser/cdp/launcher.py:578`) | `subprocess.Popen` 独立会话 | Chrome 进程绑定 `--remote-debugging-port` | argv 列表 + env |
| `start_daemon_process` (`src/octop_browser/record/daemon.py:186`) | `Popen(start_new_session=True)` | `python -m octop_browser.record.daemon` (`src/octop_browser/record/daemon.py:201-206`) | 无 stdin/stdout/stderr |
| `BrowserIdleController.start` (`src/octop_browser/idle.py:43`) | `asyncio.create_task` | `_run` (`src/octop_browser/idle.py:111-129`) | 无参数，按 `_last_activity` 判定 |
| `_run_pip_install` (`src/octop_browser/install.py:159`) | `subprocess.run` | pip / uv 子进程 | argv 列表 |
| `race_download_sources` (`src/octop_browser/playwright_download.py:123`) | `ThreadPoolExecutor(max_workers=3)` | `probe_source` (`src/octop_browser/playwright_download.py:83-105`) | probe_url + timeout |
