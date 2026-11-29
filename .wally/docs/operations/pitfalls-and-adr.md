---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [src/octop_browser/session.py, src/octop_browser/mode.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/launch_prep.py, src/octop_browser/profile.py, src/octop_browser/record/privacy.py, src/octop_browser/record/semantic.py, src/octop_browser/install.py]
symbols: [_build_flags, ensure_profile_writable, load_target, redact_event, _is_low_signal_result_click, _infer_variables]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: []
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

本页汇总决定本仓结构的设计权衡，以及 Agent 修改时极易踩中的隐式耦合。每条均附真实源码锚点。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 纯 CDP 驱动，不用 Playwright/Selenium 做运行时 | `CDPClient` 手写 WebSocket 帧（`src/octop_browser/cdp/client.py:30-177`）；Playwright 仅作一次性下载器（`src/octop_browser/install.py:1-41`） | 禁止引入浏览器驱动运行时依赖；新增动作必须映射为 CDP 命令 |
| `ADR-02` | 每 profile 一个 user-data-dir 承载登录态 | `Profile` + `ProfileManager`（`src/octop_browser/profile.py:33-190`） | 禁止新增旁路 cookie/auth 文件；同名 profile 端口稳定 |
| `ADR-03` | ref 短命、导航即失效 | `RefCache.invalidate`（`src/octop_browser/dom/refs.py:23-25`），导航动作清缓存（`src/octop_browser/actions/navigate.py:28`） | 任何跨文档动作必须清 ref，否则 nodeId 错指 |
| `ADR-04` | 截图返回磁盘路径而非 base64 | `capture.screenshot` 写盘（`src/octop_browser/actions/capture.py:185-187`） | 不要改为返回 base64，会抬高 Agent token 与工具链负担 |
| `ADR-05` | 录制事件双层脱敏 | Python 侧 `redact_event`（`src/octop_browser/record/privacy.py:61-81`）+ JS 侧 `readValue`（`src/octop_browser/record/injected/recorder.js:243-249`） | 两侧键集合必须同步，否则明文泄漏或回放变量缺失 |
| `ADR-06` | 回放语义意图而非坐标 | `SemanticProcessor`（`src/octop_browser/record/semantic.py:333-669`）+ `match_target`（`src/octop_browser/record/matcher.py:19-62`） | 优先 selector/role/name，坐标仅作兜底 |
| `ADR-07` | 扁平模块、无前端构建步骤 | `src/octop_browser/` 扁平布局；无 `static/` 构建 | 不引入复杂分层或打包构建链 |
| `ADR-08` | host 一律走配置，不硬编码内部地址 | `cfg.cdp_host`（`src/octop_browser/settings.py:139-143`）驱动所有 HTTP/WS 拼装 | 禁止硬编码 `localhost` 或任何内网域名（仓库技术约束） |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制 | 安全修改标准动作 |
|---|---|---|---|
| `src/octop_browser/tool_interface.py:20-43`, `:120-123` | `_KNOWN_ACTIONS` | 新增动作若忘记登记，会被静默判为非法动作而永不触达会话 | 同步 MCP `_ACTION_MAP`、CLI `_ACTION_ALIAS` 与白名单 |
| `src/octop_browser/mode.py:26-40`, `:43-75` | `normalize_mode`, `resolve_headless` | 非法 `BROWSER_USE_MODE` 直接抛 `ValueError`；`auto` 在 Linux 上依赖 `DISPLAY`/`WAYLAND_DISPLAY`，同一份代码在无桌面 CI 上会切 headless | 不要在动作里假设有界面；模式优先级见 [Profile 与存储底座](../architecture/profile-and-storage.md) |
| `src/octop_browser/tool_interface.py:83-88` | `_is_disconnected_error` | 仅识别 `CDPSessionError` 且文案含 `not connected`/`connection lost`；改错误文案会导致断线不重连 | 修改 `CDPClient` 异常文案时同步此处并跑 `tests/unit/test_tool_interface.py` |
| `src/octop_browser/settings.py:171-177` | `cdp_max_message_size` | 配置值 `0` 被转成 `None` 表示无上限，不是字面 0 | 文档与代码保持一致，勿把 None 当作配置缺失 |
| `src/octop_browser/cdp/launcher.py:572-576` | `start_new_session` | macOS headed 模式刻意不 detach，否则窗口无法获得前台焦点 | 改进程分离策略必须分别验证 Linux/Windows/macOS |
| `src/octop_browser/cdp/launch_prep.py:144-152` | `ensure_profile_writable` | 重定位只改 `profile.data_dir`，刻意不改全局 `settings.profiles_dir` | 多用户共享进程场景下禁止改成全局修改 |
| `src/octop_browser/cdp/launcher.py:656-660` | `get_page_ws_url` | 粘性 target 失效时先 `clear_target()` 再回退，否则每次附着都付出无效查找 | 修改目标选择顺序需同时维护 clear/save 两个写点 |
| `src/octop_browser/record/store.py:64-76` | `write_manifest` | 全量覆盖写（临时文件 + replace），不是增量 patch；调用方若只传增量字段会丢数据 | 必须先 `read_manifest` 合并再写 |
| `src/octop_browser/record/semantic.py:372-394` | `_start_url` | `addScriptToEvaluateOnNewDocument` 会在每次导航后重复触发 `recorder_installed`；`seq > 1` 的安装事件必须跳过，否则起始 URL 被写成终点 | 改事件折叠时保留 seq 过滤 |
| `src/octop_browser/record/semantic.py:277-316` | `_is_low_signal_result_click` | 文本长度阈值 160 且选择器全含 `nth-of-type` 时丢弃点击；放宽会引入不稳定回放步骤 | 阈值变更需跑语义化回归用例 |
| `src/octop_browser/record/semantic.py:614-624` | `_infer_variables` | 敏感值占位符 `{{sensitive_value}}` 会被推断为 `secret` 类型变量；改占位符字面会破坏回放注入 | 同步 `privacy.py`、`recorder.js` 与 `--input` 文档 |
| `src/octop_browser/record/replay.py:651-653` | `_write_report` | 报告名取秒级时间戳，同一秒重复回放会覆盖 | 需要并发回放时应改为含微秒或 UUID |
| `src/octop_browser/actions/capture.py:130-168` | `screenshot` | `element_ref` 与 `full_page` 同时给定时前者优先；`crop` 参数当前无独立效果 | 改裁剪逻辑须明确优先级并保持 metadata 八键完整 |
| `src/octop_browser/install.py:280-369` 与 `:486-620` | `ensure_chromium` / `install_chromium_stream` | 同步版与流式版是两套独立实现，只改一处会导致 CLI 与 MCP 行为漂移 | 任何流水线改动必须双改并双跑单测 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

| 存量代码位置（`路径:行号`） | 符号 / 配置名 | 当前真实状态 | 当前真正生效的主入口位置 |
|---|---|---|---|
| `src/octop_browser/hooks.py:14-16`, `:33-34` | `page_navigated` 事件 | 被 `on()` 接受以兼容前向，但全仓无任何 emit 调用 | `before_action`/`after_action`/`action_error` 由 `src/octop_browser/session.py:895-903` 触发 |
| `src/octop_browser/settings.py:75`, `:89-91` | `_LEGACY_STATE_DIR = ".harness-browser"` | 仅当新目录不存在时只读回退，不再写入 | `state_dir()` 返回 `~/.octop-browser`（`:86-92`） |
| `src/octop_browser/profile.py:29-30`, `:57-60`, `:126-129` | `.harness-browser-target.json` / `-profiles.json` | 旧文件名回退读取，新写入一律用 `.octop-browser-*` | `Profile.save_target`（`:69-84`）、`_save_ports`（`:143-149`） |
| `src/octop_browser/install.py:78`, `:147-148` | `HARNESS_SKIP_PLAYWRIGHT_PIP` / `HARNESS_MULTI_PIP_BOOTSTRAP` | 旧环境变量名仍被读取，仅作历史兼容 | `OCTOP_SKIP_PLAYWRIGHT_PIP` / `OCTOP_MULTI_PIP_BOOTSTRAP`（`:76`, `:145-146`） |
| `src/octop_browser/actions/capture.py:90`, `:101` | `crop` 参数 | 保留参数但当前无独立效果，行为由 `element_ref`/`full_page` 决定 | `src/octop_browser/actions/capture.py:130-168` |
| `src/octop_browser/install.py:623-625` | `_have_npx()` | 测试辅助函数，为与上游 installer 探针保持对称而保留，主链路未调用 | `race_download_sources`（`src/octop_browser/playwright_download.py:108-148`） |
| `src/octop_browser/session.py:67-68` | `Input` 域 `enable` | 注释明确 CDP `Input` 无 enable 方法，不可补写 `enable_domain("Input")` | `Input.dispatch*` 命令直接发送（`src/octop_browser/actions/interact.py:74-84`） |

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 修改任何 ADR 相关实现：先更新本页对应条目 → 同步 [系统技术架构](../overview/system-architecture.md) → 跑 `make all`。
- 发现新的未挂载历史函数：用 `Grep` 确认全仓无调用点后再登记本页，禁止直接删除（可能是外部兼容面）。
- 修改死代码命名：若被外部脚本依赖（如旧环境变量名），保留兼容读取路径，不要"清理"。
