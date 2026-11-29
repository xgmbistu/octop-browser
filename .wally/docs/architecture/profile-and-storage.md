---
kind: component
scope: profile-and-storage
status: draft
origin: generated
source_paths: [src/octop_browser/profile.py, src/octop_browser/settings.py, src/octop_browser/mode.py]
symbols: [Profile, ProfileManager, OctopSettings, settings, state_dir, BrowserMode, normalize_mode, resolve_headless]
upstream: [architecture/browser-session-engine.md]
downstream: [business/wf-profile-persistence.md, contracts/configuration.md]
---

# `profile-and-storage`（配置与本地状态底座）

本组件承担两类「全局事实」：一是 `OctopSettings` 从环境变量生成运行时配置，二是 `ProfileManager` 把 profile 名映射为稳定的 user-data-dir 与 CDP 端口并保存标签粘性。它不负责浏览器驱动，只提供被其他层读取的权威状态。

## 1. 本地持久化契约

| 磁盘路径模式 | 唯一约束 | 权威读写函数 | 事务、锁与安全约束 |
|---|---|---|---|
| `profiles_dir/<profile>/` | 每个 profile 一个目录 | `ProfileManager.get_or_create` (`src/octop_browser/profile.py:165-174`) | `mkdir(parents=True)`；users-data-dir 由 Chrome 自身加锁 |
| `profiles_dir/.octop-browser-profiles.json` | 全局端口表 | `_load_ports`/`_save_ports` (`src/octop_browser/profile.py:123-149`) | 全量 `json.dumps(sort_keys=True)` 覆盖写；非 dict/类型不符项跳过 |
| `<data_dir>/.octop-browser-target.json` | 每 profile 一个粘性 target | `Profile.load_target`/`save_target`/`clear_target` (`src/octop_browser/profile.py:49-92`) | 全量覆盖写，I/O 异常静默记 debug |
| `~/.octop-browser` 或旧版 `~/.harness-browser` | 状态根目录 | `state_dir` (`src/octop_browser/settings.py:78-92`) | 新目录优先；仅旧目录存在时复用，保留登录态与录制 |
| `profiles_dir/.harness-browser-*` | 历史兼容文件 | `load_target` (`:57-60`), `_load_ports` (`:126-129`) | 新文件缺失时只读回退 |

## 2. 缓存指纹与失效机制

本组件无内容指纹缓存，但有两个重要的「一次性快照」语义：

| 机制 | 实现 | 源码锚点 |
|---|---|---|
| 模块级 `settings` 单例 | import 时读环境一次，测试应新建 `OctopSettings()` 而非改单例 | `src/octop_browser/settings.py:183-185` |
| `OctopSettings` 字段 | 每个字段用 `field(default_factory=lambda: _env_*())`，每次实例化重读环境 | `src/octop_browser/settings.py:128-180` |
| `_USER_NS_CACHE` | 内核 user-namespace 探测结果进程级缓存（属 launcher，非本组件） | `src/octop_browser/cdp/launcher.py:312` |
| `_profiles` 内存缓存 | `ProfileManager.get_or_create` 同名命中，不重复分配端口 | `src/octop_browser/profile.py:117`, `:167-168` |

## 3. 通用外部传输底座

本组件不发起网络请求；外部边界仅在 `state_dir()` 解析 `$HOME` 与 `Path.home()`（`src/octop_browser/settings.py:85`），以及 `cdp_host` 默认值 `localhost` 的注入（`src/octop_browser/settings.py:139-143`）。`browser_mode` 的 `auto` 解析读取 `DISPLAY`/`WAYLAND_DISPLAY`（`src/octop_browser/mode.py:43-52`）。

- **调用本底座的上游封装清单**：`browser-session-engine`（配置与 profile 创建）、`cdp-transport`（host/port/flags）、`record-replay-subsystem`（`base_dir` 推导）、`cli`/`mcp-server`（模式参数）；完整环境变量见 [配置手册](../contracts/configuration.md)。

## 4. 变更爆炸半径与架构审计

- **高扇入底座**：`settings`（`src/octop_browser/settings.py:185`）被全仓 import；改字段名或默认值影响面覆盖所有组件。
- **高扇入底座**：`ProfileManager.get_or_create`（`src/octop_browser/profile.py:165`）被 `BrowserSession.create`、`RecordController._attach`、`tool_interface.close_session` 调用。
- **命名兼容债务**：`_LEGACY_STATE_DIR`/`_LEGACY_TARGET_STATE_FILE`/`_LEGACY_PROFILE_PORTS_FILE`（`src/octop_browser/settings.py:75`, `src/octop_browser/profile.py:29-30`）只保留读回退，新写入一律走新名；删除会导致老用户掉登录态。
- **模式优先级**：显式 `headless` > 显式 `mode` > `cfg.browser_mode`（`src/octop_browser/session.py:231-235`）；`normalize_mode` 对非法值抛 `ValueError`（`src/octop_browser/mode.py:35-39`）。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增配置字段**：在 `OctopSettings` 用 `field(default_factory=...)` 声明（`src/octop_browser/settings.py:109-180`）→ 更新模块 docstring 的环境变量清单（`:1-55`）→ 同步 [配置手册](../contracts/configuration.md)、README 配置表与 `tests/unit/test_settings.py`。
- **修改 profile 端口分配**：同步远程启动拒绝逻辑（`src/octop_browser/cdp/launcher.py:517-523`）与 `tests/unit/test_profile.py`、`tests/unit/test_launcher.py`。
- **修改状态根目录**：同步 `RecordReplaySettings.base_dir`（`src/octop_browser/record/settings.py:24-29`）与 [部署与运行时目录契约](../operations/deployment-and-runtime.md)。
- **修改模式解析**：同步 CLI `--headed/--headless/--auto`（`src/octop_browser/cli.py:70-93`）、MCP `browser_open.mode` enum（`src/octop_browser/mcp_server.py:322-327`）与 `tests/unit/test_mode.py`。
- **特殊陷阱**：`cdp_max_message_size=0` 在 `OctopSettings` 中被转为 `None` 表示不设上限（`src/octop_browser/settings.py:171-177`），不是字面 0。
