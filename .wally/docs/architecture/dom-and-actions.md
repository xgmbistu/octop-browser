---
kind: component
scope: dom-and-actions
status: draft
origin: generated
source_paths: [src/octop_browser/dom/builder.py, src/octop_browser/dom/refs.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/actions/js_eval.py]
symbols: [DOMBuilder, RefCache, DOMLevel, navigate, click, type_text, fill_text, select_value, screenshot, eval_js]
upstream: [architecture/browser-session-engine.md]
downstream: [integrations/downstream/chrome-cdp.md, business/domain-models/tool-result.md]
---

# `dom-and-actions`（DOM 表示与动作执行引擎）

本组件把 CDP 原始 DOM 树折叠为四种 token 友好的视图，并把 `ref`/selector/坐标解析为 CDP 输入事件；上游分发见 [会话引擎](browser-session-engine.md)。它是「Agent 看得懂页面、点得准元素」的核心，且所有动作都是无状态的纯函数式实现（除 `ref_cache` 参数外）。

## 1. 引擎核心不变量（Hard Invariants）

1. **ref 短命不变量**：`RefCache` 只在当前文档有效，导航/切标签必须清空（`src/octop_browser/dom/refs.py:23-25`）；否则 nodeId 会错指。
2. **token 估算不变量**：文本类输出统一按 `len(content)//4` 估算（`src/octop_browser/session.py:327`）；DOM 层级就是为压缩 token 而设计。
3. **输入事件不变量**：所有交互最终走 `Input.dispatchMouseEvent` / `Input.dispatchKeyEvent`，不经 Playwright（`src/octop_browser/actions/interact.py:74-84`, `:103-104`）。
4. **截图路径不变量**：截图返回磁盘路径而非 base64，避免大字符串通过 Agent 工具链（`src/octop_browser/actions/capture.py:1-6`）。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class DOMBuilder {
        +build(level) str
        -_walk(node, depth, framePath, shadowPath)
    }
    class RefCache {
        +store(ref, nodeId)
        +lookup(ref) int
        +invalidate()
    }
    class Actions {
        +navigate(client, refCache, url)
        +click(client, refCache, ref, selector, x, y)
        +screenshot(client, refCache, settings)
    }
    DOMBuilder --> RefCache : stores ref
    Actions --> RefCache : resolves ref
```

| 核心符号 | 源码锚点 | 状态 | 职责 |
|---|---|---|---|
| `DOMBuilder.build` | `src/octop_browser/dom/builder.py:160-184` | 每次调用重置 `ref_counter` | 分派到 `minimal`/`interactive`/`full`/`structured` 四视图 |
| `DOMBuilder._walk` | `src/octop_browser/dom/builder.py:190-296` | 递归深度、frame/shadow 路径 | 识别交互元素、写 ref、收集结构文本；支持 iframe `contentDocument` 与 `shadowRoots` |
| `_make_ref` | `src/octop_browser/dom/builder.py:124-134` | `counter` 字典 | 按标签前缀生成 `inp_0`/`btn_1`/`lnk_2` 等短 ref |
| `RefCache` | `src/octop_browser/dom/refs.py:6-29` | `dict[str,int]` | `store`/`lookup`/`invalidate`/`all_refs` |
| `_resolve_coords` | `src/octop_browser/actions/interact.py:32-60` | 无 | ref/selector/坐标三选一，返回 `(x,y,desc)` |
| `fill_text` | `src/octop_browser/actions/interact.py:167-203` | 无 | 先点击目标，再发 Ctrl+A 与 Meta+A + Backspace，最后逐字符输入 |
| `screenshot` | `src/octop_browser/actions/capture.py:87-228` | `width/height` 局部 | 三种裁剪模式，写盘并产 8 键 metadata |
| `eval_js` | `src/octop_browser/actions/js_eval.py:12-59` | 无 | `Runtime.evaluate` + `awaitPromise`，错误 subtype 转失败结果 |

## 3. 核心处理管线与关键阈值

```text
dom_tree -> src/octop_browser/session.py:306 DOM.getDocument(depth=-1)
         -> src/octop_browser/session.py:308 Runtime.evaluate(url/title)
         -> src/octop_browser/dom/builder.py:160 build(level)
              ├─ minimal: :298-302 仅标题/URL/交互数
              ├─ interactive: :304-335 逐元素 [ref=N] 行
              ├─ full: :337-357 结构标签 + 交互元素
              └─ structured: :359-399 JSON，含 selectorCandidates/framePath/shadowPath
click -> src/octop_browser/actions/interact.py:63
       -> :32 _resolve_coords(ref|selector|xy)
       -> :21 _getCenter(DOM.getBoxModel)
       -> :74 Input.dispatchMouseEvent(mousePressed/mouseReleased)
```

| 关键常量 | 代码值 | 源码位置 | 作用 |
|---|---|---|---|
| `_INTERACTIVE_TAGS` | `button/input/select/textarea/a/label/form` | `src/octop_browser/dom/builder.py:12-14` | 判定可交互元素；`a` 必须有 `href` 才算（`:224-226`） |
| `_INTERACTIVE_ROLES` | 11 个 ARIA role | `src/octop_browser/dom/builder.py:33-47` | 无语义标签时按 role 纳入交互集合 |
| `_SKIP_TAGS` | `script/style/meta/link/noscript/svg/path/head/html/#document` | `src/octop_browser/dom/builder.py:48-61` | 跳过噪声节点但仍递归 `#document` |
| `_subtree_text` limit | `300` | `src/octop_browser/dom/builder.py:80` | 截断元素文本，控制 token |
| 导航 ref 失效 | `src/octop_browser/actions/navigate.py:28` | 所有导航动作执行前清空 `RefCache`，避免旧 nodeId 错指 |
| 输入 debounce（录制侧） | `300ms` | `src/octop_browser/record/injected/recorder.js:268` | input 事件延迟弹射，避免逐字符记录 |
| DOM 层级成本 | minimal ~50 / interactive ~200-500 / full ~1k-3k tokens | `README.md:255-265` | 按任务选级，默认 interactive |

## 4. 共变耦合与扩展清单（Co-Change Playbook）

- **新增 DOM 输出级别**：改 `DOMLevel` 字面量（`src/octop_browser/dom/builder.py:10`）→ `build` 分支（`:176-184`）→ CLI `--level` choices（`src/octop_browser/cli.py:179-183`）→ MCP `inputSchema.enum`（`src/octop_browser/mcp_server.py:43-47`）→ 文档与 `tests/unit/test_dom_builder.py`。
- **新增交互标签/role**：更新 `_INTERACTIVE_TAGS`/`_INTERACTIVE_ROLES`（`src/octop_browser/dom/builder.py:12-47`）→ 同步 `selectorCandidates` 生成（`:97-110`）与录制侧 `roleOf`（`src/octop_browser/record/injected/recorder.js:75-93`），否则录制与回放目标不一致。
- **修改 ref 前缀映射**：`_make_ref`（`src/octop_browser/dom/builder.py:124-134`）影响回放的 `set_checked_by_ref_js` 解析（按 ref 尾数字取索引，`src/octop_browser/record/replay.py:582-604`），必须同步。
- **修改截图 metadata 键**：`recording_summary` 与失败取证都会读取截图，需同步 [CDP 契约](../integrations/downstream/chrome-cdp.md) 与 `tests/unit/test_capture.py`；无该文件时以仓库实际单测名为准。
- **特殊陷阱**：`element_ref` 与 `full_page` 同时给定时 `element_ref` 优先（`src/octop_browser/actions/capture.py:130`, `:150`）；`crop` 参数为保留字段当前无独立效果（`:101`）。
