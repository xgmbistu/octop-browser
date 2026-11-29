---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/actions/js_eval.py, src/octop_browser/hooks.py]
symbols: [browser_tool, BrowserSession.create, BrowserSession.click, BrowserSession.dom_tree, _record, _fire]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/chrome-cdp.md, business/domain-models/tool-result.md]
---

# WF-01 · 无状态浏览器动作执行闭环

CLI 子命令、MCP 工具与 Python `browser_tool` 三条入向最终都汇聚到本流程：按 `profile` 复用或创建 `BrowserSession`，经 `getattr` 动态分发到会话动作，再把统一 `ToolResult` 回传给调用方。同步执行，无队列；产物是 CDP 副作用与可选截图文件。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
CLI main / MCP call_tool / Python browser_tool -> src/octop_browser/tool_interface.py:91 browser_tool(action, profile, ...)
  ├─ [guard: 动作白名单] src/octop_browser/tool_interface.py:120 action in _KNOWN_ACTIONS?
  │    └─ 否 -> _error_result(action, "Unknown action ...") (success=False)
  ├─ [special: close_session] src/octop_browser/tool_interface.py:125
  │    ├─ pop _registry[profile] -> src/octop_browser/tool_interface.py:132
  │    ├─ kill=True 且无会话 -> src/octop_browser/tool_interface.py:140 terminate_browser(...)
  │    └─ return ToolResult(success=True, content="Session '<profile>' closed.")
  ├─ [resolve session] src/octop_browser/tool_interface.py:57 _get_or_create_session(profile)
  │    └─ 不存在 -> src/octop_browser/session.py:198 BrowserSession.create(profile,...)
  │         ├─ src/octop_browser/profile.py:165 _assign_port / get_or_create
  │         ├─ src/octop_browser/session.py:231 [if headless is not None] 显式布尔优先
  │         ├─ [else] src/octop_browser/mode.py:55 resolve_headless(effective_mode)
  │         └─ src/octop_browser/session.py:59 launch_or_attach -> CDP connect -> enable domains
  ├─ [if urls 且会话已存在] src/octop_browser/tool_interface.py:172 逐条 navigate/new_tab(force_new=True)
  ├─ [dynamic dispatch] src/octop_browser/tool_interface.py:180 getattr(sess, action)(**kwargs)
  │    ├─ navigate -> src/octop_browser/session.py:262 -> src/octop_browser/actions/navigate.py:25
  │    ├─ click   -> src/octop_browser/session.py:377 -> src/octop_browser/actions/interact.py:63
  │    └─ dom_tree-> src/octop_browser/session.py:300 -> CDP DOM.getDocument + DOMBuilder
  ├─ [hook] src/octop_browser/hooks.py:45 _fire("before_action", {"action","params"})（动作前）
  ├─ [metrics] src/octop_browser/session.py:895 _record(result) 累计计数/耗时/token/错误
  └─ [error path] src/octop_browser/tool_interface.py:183 TypeError -> Invalid parameters
       └─ src/octop_browser/tool_interface.py:186 _is_disconnected_error -> _drop_session + 重建并重试一次
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 动作准入 | `browser_tool` (`src/octop_browser/tool_interface.py:120`) | `action not in _KNOWN_ACTIONS`（集合 20 项，定义于 `:20-43`） | 返回 `_error_result`，消息含排序后的合法动作列表 | 不建会话、不写盘 |
| 关闭会话 | `browser_tool` (`src/octop_browser/tool_interface.py:125-161`) | `kwargs` 残留非空即参数非法；`kill and not settings.cdp_ws_url` 时才终止浏览器 | 参数非法返回错误；合法时 pop registry 并关闭 | 释放 CDP 与 Chrome 端口 |
| 会话复用 | `_get_or_create_session` (`src/octop_browser/tool_interface.py:57-68`) | `profile not in _registry` | 首次调用创建，后续复用；`headless`/`mode` 仅首次生效 | `_registry` 增项 |
| 模式解析 | `BrowserSession.create` (`src/octop_browser/session.py:231-235`) | `headless is not None` > `mode` > `cfg.browser_mode`；`auto` 由 `DISPLAY`/`WAYLAND_DISPLAY` 决定 | 布尔结果传给 `_InternalCDPSession.connect` | 决定 `--headless=new` 是否加入启动参数 |
| 直连旁路 | `_InternalCDPSession.connect` (`src/octop_browser/session.py:55-62`) | `cfg.cdp_ws_url` 非空 | 跳过 launcher，直接连给定 WS；此时禁止切标签 | 无本地 Chrome 进程 |
| 导航阈值 | `navigate` (`src/octop_browser/actions/navigate.py:13`, `:46-49`) | `wait_for(load_event, timeout=5.0)`，超时不报错直接继续 | 慢页面不会因等待失败，但可能拿到未加载完的 DOM | `ref_cache.invalidate()` 清空过期 ref |
| 元素解析 | `_resolve_coords` (`src/octop_browser/actions/interact.py:32-60`) | `ref` 优先于 `selector` 优先于 `(x,y)`；无 ref 时抛 `Ref '<r>' not found. Call dom_tree() first.` | 短路拒绝，不发送 CDP 输入事件 | 无 |
| token 估算 | `dom_tree` (`src/octop_browser/session.py:327`), `eval_js` (`src/octop_browser/actions/js_eval.py:49`) | `estimated_tokens = len(content) // 4`（DOM 用字符串，JS 用 `str(content)`） | 统一估算口径，新增文本类动作必须沿用 | 写入 `ActionMetrics` |
| 断线重连 | `_is_disconnected_error` (`src/octop_browser/tool_interface.py:83-88`) | 异常为 `CDPSessionError` 且文案含 `not connected` 或 `connection lost` | `_drop_session` 后重建会话并重试一次；非此类错误直接 `_error_result` | 旧会话被关闭 |
| Hook 异常隔离 | `_fire` (`src/octop_browser/hooks.py:52-53`) | 回调抛任意异常 | 仅 `logger.exception`，不中断动作 | 无 |

## 3. 状态机与合法迁移约束

会话注册表状态（`_registry`，`src/octop_browser/tool_interface.py:17`）：

```mermaid
stateDiagram-v2
    [*] --> absent: 进程启动
    absent --> present: 首次 browser_tool(profile)
    present --> present: 后续动作复用
    present --> absent: close_session / _drop_session 断线重连
```

- **不变量**：同一 `profile` 在单进程内至多一个 `BrowserSession`（由 `_registry` 保证，`src/octop_browser/tool_interface.py:63-68`）；任何导航类动作必须清 `RefCache`，否则会把旧页面的 `nodeId` 用到新页面（`src/octop_browser/actions/navigate.py:28`, `:63`, `:73`, `:83`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 会话创建失败 | `src/octop_browser/tool_interface.py:167-168` 捕获建会话任意异常 | 返回 `Failed to create session: <exc>`，不污染 `_registry` |
| 参数非法 | `src/octop_browser/tool_interface.py:183-184` 捕获 `TypeError` | 返回 `Invalid parameters for '<action>': <exc>` |
| 动作执行异常且非断线 | `src/octop_browser/tool_interface.py:211-212` | `logger.exception` 后返回 `str(exc)` 错误结果 |
| 导航超时 | `src/octop_browser/actions/navigate.py:46-49` | 静默吞掉 5s 超时，仍返回 `success=True` |
| 截图返回空数据 | `src/octop_browser/actions/capture.py:171-183` | 返回 `success=False`，错误文案固定，不落盘空文件 |
| 新建标签页导航失败 | `src/octop_browser/session.py:614-630` | 若新建 target 与旧 target 不同，调 `_close_failed_new_target` 回滚并切回旧标签 |
| 切标签重试 | `src/octop_browser/session.py:693-711` | 默认 3 次、间隔 0.1s，仍失败抛最后一次异常 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增动作：在 `_KNOWN_ACTIONS` 登记（`src/octop_browser/tool_interface.py:20-43`）→ 在 `BrowserSession` 实现同名 async 方法（如 `src/octop_browser/session.py:377`）→ 在 `_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）与 `_ACTION_ALIAS`（`src/octop_browser/cli.py:413-423`）补映射 → 更新 [入向接口参考](../contracts/api-reference.md)。
2. 若新动作触发导航，必须调用 `ref_cache.invalidate()`，并补 `tests/unit/test_navigate_actions.py` 或对应单测。
3. 若动作生成文本/JSON，沿用 `len(content)//4` 估算（`src/octop_browser/session.py:327`）。
4. 必跑回归：`uv run pytest tests/unit/test_tool_interface.py tests/unit/test_cli.py tests/unit/test_mcp_server.py -q`（若单测文件名以仓库实际为准，见 [构建与单测映射](../operations/dev-and-test.md)）。
