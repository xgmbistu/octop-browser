---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/dom/refs.py, src/octop_browser/record/models.py]
symbols: [ToolResult, ActionMetrics, TabInfo, RefCache, RecordingManifest, StepsDocument]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, overview/system-architecture.md]
---

# 领域术语与代码符号精确映射表

本表消除「页面元素、录制、回放、会话」等产品话术与底层 `BrowserSession` / `RefCache` / `StepsDocument` 等精确符号之间的命名鸿沟，供 Agent 把自然语言需求直接翻译成可改的代码位置。命令与字典键保持源码原样，仅说明文字使用中文。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/业务常见叫法（含别名/缩写） | 精确技术与业务定义 | 源码对应类 / 表 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 浏览器会话 / session | 一个 profile 对应的一条 CDP 连接，含一个 `CDPClient` 与一个 `RefCache` | `BrowserSession`, `_InternalCDPSession` | `src/octop_browser/session.py:33`, `src/octop_browser/session.py:174` |
| 无状态工具 / 一次性调用 | 按 profile 名复用会话的异步分发入口，动作名直接 `getattr` 到会话方法 | `browser_tool`, `_KNOWN_ACTIONS`, `_registry` | `src/octop_browser/tool_interface.py:91`, `src/octop_browser/tool_interface.py:20`, `src/octop_browser/tool_interface.py:17` |
| 元素引用 / ref | 短字符串到 CDP `nodeId` 的映射，导航后失效 | `RefCache.store`, `RefCache.lookup`, `RefCache.invalidate` | `src/octop_browser/dom/refs.py:15`, `src/octop_browser/dom/refs.py:19`, `src/octop_browser/dom/refs.py:23` |
| DOM 树 / 页面快照 | CDP `DOM.getDocument` 根节点经四级视图渲染出的文本或 JSON | `DOMBuilder.build`, `DOMLevel` | `src/octop_browser/dom/builder.py:160`, `src/octop_browser/dom/builder.py:10` |
| 工具返回 / 执行结果 | 所有会话方法与 `browser_tool` 的统一返回包络 | `ToolResult.success/content/error/metrics/metadata` | `src/octop_browser/models.py:20-33` |
| 指标 / token 估算 | 每次动作的耗时、扫描节点数与按 `len(content)//4` 估算的 token | `ActionMetrics.estimated_tokens` | `src/octop_browser/models.py:10-17`, `src/octop_browser/session.py:327` |
| 标签页 / tab | CDP `type==page` target，跨进程通过 profile 状态文件保持粘性 | `TabInfo`, `Profile.load_target` | `src/octop_browser/models.py:36-42`, `src/octop_browser/profile.py:49` |
| 配置 / 设置对象 | 每次实例化都重读 `BROWSER_USE_*` 环境变量的 dataclass | `OctopSettings`, `settings` | `src/octop_browser/settings.py:109`, `src/octop_browser/settings.py:185` |
| 启动模式 / 有无界面 | `auto`/`headed`/`headless` 三态，解析为布尔 `--headless` | `BrowserMode`, `resolve_headless` | `src/octop_browser/mode.py:21`, `src/octop_browser/mode.py:55` |
| 录制 / recording | 由注入脚本采集事件并落盘为 `manifest.json` + `events.jsonl` 的会话 | `RecordingManifest`, `RecordSession` | `src/octop_browser/record/models.py:32`, `src/octop_browser/record/recorder.py:54` |
| 语义步骤 / step | 从原始事件折叠出的可回放意图，如 `click`/`fill`/`navigate` | `SemanticStep`, `StepsDocument` | `src/octop_browser/record/models.py:69`, `src/octop_browser/record/models.py:80` |
| 回放 / replay | 逐条把语义步骤翻译为 `browser_tool` 动作并产出报告 | `ReplayRunner.run` | `src/octop_browser/record/replay.py:25` |
| 脱敏 / 掩码 | 把 `password`/`token` 等字段值替换为占位符 | `redact_event`, `SENSITIVE_RE` | `src/octop_browser/record/privacy.py:61`, `src/octop_browser/record/privacy.py:11` |
| 变量占位符 | 录制时写入 `{{name}}`、回放时由 `--input key=value` 注入 | `_var_for`, `ReplayRunner._resolve_value` | `src/octop_browser/record/semantic.py:122`, `src/octop_browser/record/replay.py:566` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 存储位置 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `browser_tool` (`browser_tool`) | 会话方法 (`BrowserSession.click`) | 前者是无状态入口，负责建会话、按 `profile` 路由、断线重连与错误兜底；后者是纯动作实现。绕过前者会丢失重连与 `_registry` 复用 | `src/octop_browser/tool_interface.py:91` vs `src/octop_browser/session.py:377` |
| `ref` (`RefCache`) | CSS selector (`_resolve_coords`) | `ref` 是本次 DOM 快照生成的短期 nodeId 别名，导航即失效；selector 每次走 `DOM.querySelector` 重新解析。混淆会把过期 nodeId 传给新页面 | `src/octop_browser/dom/refs.py:15` vs `src/octop_browser/actions/interact.py:47` |
| `ToolResult.content` | `ToolResult.metadata` | `content` 是主载荷（DOM 文本、截图路径、JS 返回值）；`metadata` 是旁路结构化信息（截图的 url/title、标签页列表）。把旁路信息塞进 `content` 会抬高 token | `src/octop_browser/models.py:30-33` |
| 进程级 `settings` 单例 | 新建 `OctopSettings()` | 单例在 import 时读取环境一次；每次 `OctopSettings()` 重新读环境。测试里 `monkeypatch.setenv` 必须配新建实例 | `src/octop_browser/settings.py:185` vs `src/octop_browser/settings.py:128` |
| `screenshot` 的 `content` | `metadata.path` | 两者都是 PNG 路径字符串；`content` 供文本消费者直接打印，`metadata` 附带尺寸与页面上下文。修改路径生成逻辑必须同步两处 | `src/octop_browser/actions/capture.py:217-228` |
| `events.jsonl` | `steps.json` | 前者是按 `seq` 追加的原始事件流，后者是语义折叠后的回放意图；录制结束才生成后者。直接改原始事件不会改变回放行为 | `src/octop_browser/record/store.py:82` vs `src/octop_browser/record/recorder.py:117-126` |

## 3. 代码命名与枚举惯例

- **模块/文件前缀约定**：`BROWSER_USE_*` 为主运行时配置前缀（`src/octop_browser/settings.py:128-180`）；`BROWSER_RECORD_*` 为录制配置前缀（`src/octop_browser/record/settings.py:24-35`）；`OCTOP_*` 与 `HARNESS_*` 为安装器引导开关（`src/octop_browser/install.py:76-78`）。
- **关键状态值字面量**：动作名集合定义于 `src/octop_browser/tool_interface.py:20-43`；MCP 工具名到动作的映射定义于 `src/octop_browser/mcp_server.py:349-364`；录制状态 `recording|stopped|failed` 定义于 `src/octop_browser/record/models.py:9`；隐私策略 `none|mask-sensitive|mask-all` 定义于 `src/octop_browser/record/models.py:10`。
- **事件与桥接命名**：Hook 事件集合 `before_action|after_action|action_error|page_navigated` 定义于 `src/octop_browser/hooks.py:14-16`，其中 `page_navigated` 被接受但不触发；注入脚本的绑定名以 `__hbr_emit_` 加随机十六进制生成（`src/octop_browser/record/recorder.py:72`）。
- **相关文档**：完整字段字典见 [领域与数据模型](../business/domain-models/index.md)，运行时分层见 [系统技术架构](system-architecture.md)。
