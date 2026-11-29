---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop_browser/settings.py, src/octop_browser/mode.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/launch_prep.py, src/octop_browser/record/settings.py, src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/mcp_server.py]
symbols: [OctopSettings, settings, state_dir, resolve_headless, _env_tristate, RecordReplaySettings, _skip_pip_bootstrap]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, contracts/api-reference.md]
---

# 配置项、环境变量与动态开关全集

本仓全部运行时配置来自进程环境变量，无数据库或 JSON 配置文件；配置如何影响进程与磁盘目录见 [部署与运行时](../operations/deployment-and-runtime.md)。覆盖优先级为：`BrowserSession.create(settings=...)` 显式实例 > 进程环境变量 > 代码默认值。模块级 `settings` 单例在 import 时固定（`src/octop_browser/settings.py:185`）。

## 1. 配置覆盖优先级链

`单次显式参数（settings=/OctopSettings 实例）` > `进程环境变量 (os.environ)` > `代码硬编码默认值`（解析入口：`src/octop_browser/settings.py:66-106`, `src/octop_browser/session.py:226`）。

## 2. 进程环境变量全集（100% 扫描 `getenv`/`environ`）

### 2.1 浏览器主配置（`BROWSER_USE_*`）

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点 |
|---|---|---|---|---|---|
| `BROWSER_USE_PROFILES_DIR` | `Path` | `state_dir() / "profiles"` | 否 | Chrome user-data-dir 根目录 | `src/octop_browser/settings.py:128-132` |
| `BROWSER_USE_SCREENSHOTS_DIR` | `Path` | `state_dir() / "screenshots"` | 否 | 截图 PNG 输出目录 | `src/octop_browser/settings.py:133-138` |
| `BROWSER_USE_CDP_HOST` | `str` | `"localhost"` | 否 | CDP HTTP/WS host；非回环时禁止启动 Chrome、禁止 idle 回收 | `src/octop_browser/settings.py:139-143`, `src/octop_browser/cdp/launcher.py:517` |
| `BROWSER_USE_CDP_PORT_START` | `int` | `9222` | 否 | 首个 profile 的调试端口 | `src/octop_browser/settings.py:144-146` |
| `BROWSER_USE_CHROME_BIN` | `str | None` | `None`（自动探测） | 否 | 显式 Chrome/Chromium 路径，优先于系统查找 | `src/octop_browser/settings.py:147-149`, `src/octop_browser/cdp/launcher.py:163-164` |
| `BROWSER_USE_CDP_TIMEOUT` | `float` | `30.0` | 否 | 单条 CDP 命令等待响应秒数 | `src/octop_browser/settings.py:150-152`, `src/octop_browser/cdp/client.py:48` |
| `BROWSER_USE_LAUNCH_RETRIES` | `int` | `20` | 否 | 轮询 `/json/version` 次数 | `src/octop_browser/settings.py:153-155`, `src/octop_browser/cdp/launcher.py:367` |
| `BROWSER_USE_LAUNCH_DELAY` | `float` | `0.25` | 否 | 轮询间隔秒数 | `src/octop_browser/settings.py:156-158` |
| `BROWSER_USE_CDP_WS_URL` | `str | None` | `None` | 否 | 非空时跳过 launcher 直连远端 WS；此时禁止切标签与自动回收 | `src/octop_browser/settings.py:159-161`, `src/octop_browser/session.py:55-57` |
| `BROWSER_USE_IDLE_TIMEOUT_MINUTES` | `float` | `0.0`（关闭） | 否 | 本地 Chrome 空闲多少分钟后回收；仅回环 host 生效 | `src/octop_browser/settings.py:162-164`, `src/octop_browser/idle.py:137-139` |
| `BROWSER_USE_VIEWPORT_WIDTH` | `int` | `1440` | 否 | `Emulation.setDeviceMetricsOverride` 宽度 | `src/octop_browser/settings.py:165-167`, `src/octop_browser/session.py:83` |
| `BROWSER_USE_VIEWPORT_HEIGHT` | `int` | `900` | 否 | 同上高度 | `src/octop_browser/settings.py:168-170`, `src/octop_browser/session.py:84` |
| `BROWSER_USE_CDP_MAX_MESSAGE_SIZE` | `int` | `33554432`（32 MiB） | 否 | WebSocket 接收帧上限；**设为 0 时转成 `None` 表示不设上限** | `src/octop_browser/settings.py:171-177`, `src/octop_browser/cdp/client.py:67-70` |
| `BROWSER_USE_MODE` | `str` | `"auto"` | 否 | `auto/headed/headless`，非法值抛 `ValueError` | `src/octop_browser/settings.py:178-180`, `src/octop_browser/mode.py:26-40` |
| `BROWSER_USE_NO_SANDBOX` | 三态 | `None`（自动探测） | 否 | 强制/禁止 `--no-sandbox` | `src/octop_browser/cdp/launcher.py:302-309` |
| `BROWSER_USE_DISABLE_GPU` | 三态 | headless 为真 | 否 | 强制/禁止 `--disable-gpu` | `src/octop_browser/cdp/launcher.py:252-266` |
| `BROWSER_USE_DISABLE_DEV_SHM_USAGE` | 三态 | Linux 为真 | 否 | 强制/禁止 `--disable-dev-shm-usage` | `src/octop_browser/cdp/launcher.py:269-280` |

三态解析规则：不区分大小写的 `1/true/yes/on` → True，`0/false/no/off` → False，未设置或无法识别 → None（走自动判定），见 `_env_tristate`（`src/octop_browser/cdp/launcher.py:235-249`）。

### 2.2 录制与回放配置（`BROWSER_RECORD_*`）

| 环境变量名 | 类型 | 代码默认值 | 控制行为 | 读取锚点 |
|---|---|---|---|---|
| `BROWSER_RECORD_REPLAY_DIR` | `Path` | `state_dir() / "record-replay"` | 录制制品与 daemon.sock/daemon.pid 根目录 | `src/octop_browser/record/settings.py:24-29` |
| `BROWSER_RECORD_MAX_EVENT_BYTES` | `int` | `65536` | 单条回传事件 payload 字节上限，超限丢弃 | `src/octop_browser/record/settings.py:30-32`, `src/octop_browser/record/recorder.py:265` |
| `BROWSER_RECORD_MAX_EVENTS_PER_SECOND` | `int` | `100` | 每秒事件数上限，超限丢弃 | `src/octop_browser/record/settings.py:33-35`, `src/octop_browser/record/recorder.py:238` |

### 2.3 安装器与下载源配置

| 环境变量名 | 类型 | 代码默认值 | 控制行为 | 读取锚点 |
|---|---|---|---|---|
| `OCTOP_SKIP_PLAYWRIGHT_PIP` | 布尔串 | 未设置 | 跳过 `pip install playwright` 自举 | `src/octop_browser/install.py:76`, `src/octop_browser/install.py:123-125` |
| `HARNESS_SKIP_PLAYWRIGHT_PIP` | 布尔串 | 未设置 | 旧名兼容，功能同上 | `src/octop_browser/install.py:78`, `src/octop_browser/install.py:124` |
| `OCTOP_MULTI_PIP_BOOTSTRAP` | 布尔串 | 未设置 | 尝试多个 pip 候选（uv pip → python -m pip） | `src/octop_browser/install.py:145-149` |
| `HARNESS_MULTI_PIP_BOOTSTRAP` | 布尔串 | 未设置 | 旧名兼容 | `src/octop_browser/install.py:146-148` |
| `PLAYWRIGHT_DOWNLOAD_HOST` | `str` | 未设置 | 自定义下载源；竞速时作为 custom 候选（官方别名被排除） | `src/octop_browser/playwright_download.py:18`, `src/octop_browser/playwright_download.py:51-59` |
| `PLAYWRIGHT_BROWSERS_PATH` | `str` | 未设置 | Playwright 缓存根目录，供系统二进制探测 | `src/octop_browser/cdp/launcher.py:95-98` |

布尔串解析规则：`1/true/yes/on` 为真，其余为假（`src/octop_browser/install.py:124-125`）。

### 2.4 MCP 与宿主环境

| 环境变量名 | 类型 | 代码默认值 | 控制行为 | 读取锚点 |
|---|---|---|---|---|
| `MCP_PORT` | `str` | 未设置 | 设置后 MCP 从 stdio 切换为 SSE HTTP 服务 | `src/octop_browser/mcp_server.py:491-498` |
| `MCP_HOST` | `str` | `"0.0.0.0"` | SSE 监听 host | `src/octop_browser/mcp_server.py:499` |
| `DISPLAY` / `WAYLAND_DISPLAY` | `str` | 未设置 | `auto` 模式下判定是否有桌面环境（macOS/Windows 恒为真） | `src/octop_browser/mode.py:50-52` |
| `USERNAME` / `USER` | `str` | 未设置 | Windows 上生成稳定临时目录后缀（无 `getuid` 时） | `src/octop_browser/cdp/launch_prep.py:49-53` |
| `PROGRAMFILES` / `PROGRAMFILES(X86)` / `LOCALAPPDATA` | `str` | 未设置 | Windows Chrome/Playwright 安装路径探测 | `src/octop_browser/cdp/launcher.py:135-147`, `src/octop_browser/cdp/launcher.py:102-104` |
| `XDG_RUNTIME_DIR` | `str` | 由 `ensure_xdg_runtime_dir` 强制改写 | Linux 上被设为 `/tmp/runtime-octop-browser-<uid>`（权限 0700） | `src/octop_browser/cdp/launch_prep.py:63-79` |

## 3. 动态运行时 / 单实例策略开关表

| 所属配置域 | 配置键 | 类型 | 默认值 | 生效时机与副作用 | 读写锚点 |
|---|---|---|---|---|---|
| `_registry` | profile → session 映射 | 内存 dict | 空 | 首次 `browser_tool` 建会话；`close_session`/断线时移除 | `src/octop_browser/tool_interface.py:17`, `:63-68`, `:132` |
| `_controllers` | `(data_dir, host, port)` → idle controller | 内存 dict | 空 | 由 `idle_controller_for` 复用/新建，回收后弹出 | `src/octop_browser/idle.py:19`, `:141-150` |
| `_USER_NS_CACHE` | user-namespace 探测结果 | `bool | None` | `None` | 进程 Lifetime 缓存，内核策略不变 | `src/octop_browser/cdp/launcher.py:312`, `:329-347` |
| `daemon.sock` / `daemon.pid` | 录制守护进程地址 | 磁盘文件 | 无 | `ensure_daemon` 探活并按需拉起 | `src/octop_browser/record/daemon.py:132-137` |
| `.octop-browser-profiles.json` | 端口分配表 | 磁盘 JSON | `{}` | `ProfileManager` 首次分配时写回 | `src/octop_browser/profile.py:143-163` |
| `.octop-browser-target.json` | 粘性页面 target | 磁盘 JSON | 无 | `get_page_ws_url` 每次附着时写回 | `src/octop_browser/profile.py:69-84` |

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址/配置来源 | 凭据规则 | 未配置时默认行为 | 源码锚点 |
|---|---|---|---|---|
| Chrome CDP | `BROWSER_USE_CDP_WS_URL` 或 `BROWSER_USE_CDP_HOST` + profile port | 无认证；远程 host 须显式配置 WS URL | 本地启动 Chrome 并附着 | `src/octop_browser/session.py:55-62` |
| Playwright CDN | `PLAYWRIGHT_DOWNLOAD_HOST` + 内置 npmmirror/official 候选 | 无凭据 | 竞速选择最快源 | `src/octop_browser/playwright_download.py:46-80` |
| PyPI（发布流程） | `PYPI_TOKEN`（Makefile） / `secrets.PYPI_API_TOKEN`（Actions） | 不写日志、不明文落库；CLI 交互读取 | 未设置时提示输入或由 Actions OIDC 处理 | `Makefile:88-101`, `.github/workflows/release.yml` |
| 录制隐私 | `BROWSER_RECORD_*` 与录制命令 `--privacy` | 敏感值掩码为 `{{sensitive_value}}`，不明文写盘 | 默认 `mask-sensitive` | `src/octop_browser/record/privacy.py:74-80` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 新增 `BROWSER_USE_*` 字段：`OctopSettings` 声明（`src/octop_browser/settings.py:109-180`）→ 模块 docstring（`:1-55`）→ README 配置表 → 本页 → `tests/unit/test_settings.py`。
- 新增三态开关：必须用 `_env_tristate`（`src/octop_browser/cdp/launcher.py:235-249`），不要自造解析；同步本页三态规则。
- 修改 idle 开关语义：同步 `src/octop_browser/idle.py:137-139` 与 [WF-05](../business/wf-profile-persistence.md)。
- 修改安全措施：禁止新增硬编码内部域名；发布凭据一律走配置项（仓库 AGENTS.md 技术约束）。
