---
kind: component
scope: browser-session-engine
status: draft
origin: generated
source_paths: [src/octop_browser/session.py, src/octop_browser/tool_interface.py, src/octop_browser/hooks.py, src/octop_browser/idle.py]
symbols: [BrowserSession, _InternalCDPSession, browser_tool, HooksMixin, BrowserIdleController]
upstream: [integrations/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/chrome-cdp.md, business/wf-browser-action.md]
---

# `browser-session-engine`（核心引擎 / 无状态分发组件）

本组件是同步动作链路的中枢：`browser_tool` 负责按 profile 路由与容错，`BrowserSession` 提供带钩子的公共 API，`_InternalCDPSession` 独占一条 CDP 连接与 ref 缓存，idle 控制器负责空闲回收。所有动作返回统一 `ToolResult`。

## 1. 引擎核心不变量（Hard Invariants）

1. **单 profile 单会话不变量**：`_registry: dict[str, BrowserSession]` 保证同名 profile 在进程内至多一条会话（`src/octop_browser/tool_interface.py:17`, `:57-68`）；切换 `headless`/`mode` 仅在首次创建时生效。
2. **每页独占连接不变量**：一个 `_InternalCDPSession` 持有一个 `CDPClient` 与一个 `RefCache`（`src/octop_browser/session.py:36-47`）；`switch_to_target` 会重建 client 并清空 ref（`:136-142`），不得共享给多个页面。
3. **导航即失效不变量**：任何跨文档动作后必须 `ref_cache.invalidate()`，否则旧 `nodeId` 会指向新页面错误元素（`src/octop_browser/actions/navigate.py:28`）。
4. **接口形态不变量**：所有会话方法与 `browser_tool` 返回 `ToolResult`，错误路径也必须构造 `ActionMetrics`（`src/octop_browser/session.py:336-344`）。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class HooksMixin {
        +on(event) decorator
        +_fire(event, payload)
    }
    class BrowserSession {
        +create(profile, headless, mode, urls, settings)
        +navigate / click / dom_tree / screenshot
        +metrics_summary()
        +close(kill)
    }
    class InternalCDPSession {
        +client : CDPClient
        +ref_cache : RefCache
        +connect(headless)
        +switch_to_target(target_id)
        +close(kill)
    }
    class BrowserTool {
        +browser_tool(action, profile, kwargs)
    }
    HooksMixin <|-- BrowserSession
    BrowserSession *-- InternalCDPSession
    BrowserTool --> BrowserSession
```

| 核心符号 | 源码锚点 | 持有状态 | 职责与生命周期 |
|---|---|---|---|
| `browser_tool` | `src/octop_browser/tool_interface.py:91-212` | 读 `_registry` | 白名单校验、`close_session` 特判、会话懒创建、`getattr` 分发、断线重试一次 |
| `_get_or_create_session` / `_drop_session` | `src/octop_browser/tool_interface.py:57-80` | `_registry` | 会话生命周期；`_drop_session` 关闭并吞异常 |
| `_KNOWN_ACTIONS` | `src/octop_browser/tool_interface.py:20-43` | 20 项冻结集合 | 动作白名单；新增动作必须登记 |
| `BrowserSession.create` | `src/octop_browser/session.py:198-250` | 计数与 token 累计字段 | 解析模式、创建 profile、连接、按需开多标签 |
| `_InternalCDPSession.connect` | `src/octop_browser/session.py:49-72` | `_connected`, `_idle_controller` | 直连或启动后连接，启用 Page/DOM/Runtime 域并固定视口 |
| `_InternalCDPSession.switch_to_target` | `src/octop_browser/session.py:98-147` | 重建 client | `Target.activateTarget` 后按 id 重连页面 WS，写回粘性 target |
| `BrowserSession._record` | `src/octop_browser/session.py:895-903` | 4 个累计字段 | 成功触发 `after_action`，失败触发 `action_error` |
| `HooksMixin` | `src/octop_browser/hooks.py:19-53` | `_hooks` 字典 | 注册/触发回调；回调异常只记日志 |
| `BrowserIdleController` | `src/octop_browser/idle.py:22-129` | `_last_activity`, `_active_commands` | 每 60s 检查一次，超时则杀本地 Chrome |

## 3. 核心处理管线与关键阈值

```text
browser_tool (src/octop_browser/tool_interface.py:91)
  ├─ [Stage 1 准入] :120 动作不在 _KNOWN_ACTIONS -> _error_result
  ├─ [Stage 2 路由] :57 profile -> _registry 命中或 BrowserSession.create
  ├─ [Stage 3 分发] :180 getattr(sess, action)(**kwargs)
  │    └─ 每个会话动作：_fire("before_action") -> 动作体 -> _record(result)
  └─ [Stage 4 容错] :183 TypeError -> Invalid parameters；:186 断线 -> drop + 重建 + 重试一次
```

| 关键常量 / 阈值 | 代码值 | 源码位置 | 业务/性能作用 |
|---|---|---|---|
| `_KNOWN_ACTIONS` | 20 个动作 | `src/octop_browser/tool_interface.py:20-43` | 非法动作在触达浏览器前被拦截 |
| `_REUSABLE_BLANK_URLS` | `about:blank`, `chrome://newtab/`, `chrome://newtab` | `src/octop_browser/session.py:30` | 新标签页优先复用空白标签 |
| `_CHECK_INTERVAL_SECONDS` | `60.0` | `src/octop_browser/idle.py:17` | idle watchdog 最长检查间隔 60s |
| `_LOCAL_CDP_HOSTS` | `localhost`, `127.0.0.1`, `::1` | `src/octop_browser/idle.py:18` | 仅本地 Chrome 允许自动回收 |
| 切标签重试 | `attempts=3`, `delay=0.1` | `src/octop_browser/session.py:693-699` | 规避 target 刚创建即切换的竞态 |
| token 估算 | `len(content) // 4` | `src/octop_browser/session.py:327` | 全站统一估算口径 |
| `wait` 超时 | `timeout_ms=10000`，轮询间隔 `0.25s` | `src/octop_browser/session.py:491-544` | 等待 URL/文本/选择器条件 |

## 4. 共变耦合与扩展清单（Co-Change Playbook）

- **新增动作**：`_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）→ `BrowserSession` 同名方法（`src/octop_browser/session.py:377` 附近）→ MCP `_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）→ CLI `_ACTION_ALIAS`（`src/octop_browser/cli.py:413-423`）→ [入向接口参考](../contracts/api-reference.md)。
- **修改 `CDPClient.send` 异常文案**：会影响 `_is_disconnected_error`（`src/octop_browser/tool_interface.py:83-88`）的重连判定，必须同步并跑 `tests/unit/test_tool_interface.py`。
- **修改 hook 事件集合**：同步 `HooksMixin._VALID_EVENTS`（`src/octop_browser/hooks.py:14-16`）与 README 的 Hook 表；`page_navigated` 当前被接受但不触发，属存量保留接口。
- **修改 idle 回收条件**：同步 `CDPClient.send(track_activity=False)` 的 `send_passive` 语义（`src/octop_browser/cdp/client.py:118-122`）与 `tests/unit/test_idle.py`。
- **相关页**：执行链见 [主干调用链全景](../overview/callchain-panorama.md)，动作契约见 [chrome-cdp](../integrations/downstream/chrome-cdp.md)。
