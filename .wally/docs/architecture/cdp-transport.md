---
kind: component
scope: cdp-transport
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/launch_prep.py]
symbols: [CDPClient, CDPSessionError, find_chrome, _build_flags, launch_or_attach, get_page_ws_url, terminate_browser, prepare_chrome_launch]
upstream: [architecture/browser-session-engine.md, architecture/record-replay-subsystem.md]
downstream: [integrations/downstream/chrome-cdp.md, integrations/downstream/chrome-debug-http.md]
---

# `cdp-transport`（传输底座 / 进程管理组件）

> **边界切分铁律**：本页聚焦通用 WebSocket CDP 帧、Chrome 进程生命周期与本地环境自愈。各动作实际拼装的命令字典见 [chrome-cdp 契约](../integrations/downstream/chrome-cdp.md)，HTTP 发现端点见 [chrome-debug-http 契约](../integrations/downstream/chrome-debug-http.md)。

本组件封装三层：纯 asyncio WebSocket 客户端、Chrome 启动/附着/关闭、启动前环境自愈。无 Playwright/Selenium 运行时依赖。

## 1. 本地持久化契约与传输底座

| 契约项 | 实现 | 源码锚点 |
|---|---|---|
| WebSocket 连接 | `websockets.connect(ws_url, max_size=cfg.cdp_max_message_size)` | `src/octop_browser/cdp/client.py:67-70` |
| 请求帧 | `{"id": int, "method": str, "params": dict}` | `src/octop_browser/cdp/client.py:89-98` |
| 响应路由 | `_recv_loop` 按 `id` 找 pending future；按 `method` 分发事件监听 | `src/octop_browser/cdp/client.py:152-177` |
| 超时 | `asyncio.wait_for(future, timeout=self._timeout)`，默认 `cfg.cdp_timeout=30.0` | `src/octop_browser/cdp/client.py:99` |
| 活动跟踪 | `ActivityTracker` 协议，`send` 默认 `track_activity=True`，`send_passive` 为 False | `src/octop_browser/cdp/client.py:23-27`, `src/octop_browser/cdp/client.py:80-87`, `src/octop_browser/cdp/client.py:118-122` |
| 异常类型 | `CDPSessionError`，覆盖未连接/超时/发送失败/CDP error/连接丢失 | `src/octop_browser/cdp/client.py:19-20`, `:83-114`, `:172-176` |

## 2. 缓存指纹与失效机制

本组件无内容指纹缓存；两类失效机制如下：

| 失效维度 | 实现细节 | 源码锚点 |
|---|---|---|
| pending future | 超时/异常时从 `_pending` 弹出，避免悬挂 | `src/octop_browser/cdp/client.py:101`, `:108` |
| RefCache | 导航与切标签时由上层 `invalidate()` 清空 | `src/octop_browser/session.py:141`, `src/octop_browser/actions/navigate.py:28` |
| 用户命名空间探测缓存 | `_USER_NS_CACHE` 进程级缓存，内核策略运行时不变 | `src/octop_browser/cdp/launcher.py:312`, `:329-347` |

## 3. 通用外部传输底座（Chrome 进程生命周期）

| 底座函数 | 统一策略 | 源码锚点 |
|---|---|---|
| `find_chrome` | 查找顺序：`BROWSER_USE_CHROME_BIN` → 系统路径 → PATH → Playwright 缓存（取最高 revision） | `src/octop_browser/cdp/launcher.py:150-187` |
| `_build_flags` | 固定 `--remote-debugging-port`/`--user-data-dir` 与禁用后台网络等标志；非回环 host 追加 `--remote-debugging-address`；按需加 `--headless=new`/`--no-sandbox`/`--disable-gpu`/`--disable-dev-shm-usage` | `src/octop_browser/cdp/launcher.py:190-232` |
| `_env_tristate` | `1/true/yes/on` → True，`0/false/no/off` → False，其余/unset → None | `src/octop_browser/cdp/launcher.py:235-249` |
| `_should_disable_sandbox` | root 或 user-ns 探测失败或 `BROWSER_USE_NO_SANDBOX` 真值时加 `--no-sandbox` | `src/octop_browser/cdp/launcher.py:283-309` |
| `launch_or_attach` | 端口在用则附着；非本地 host 拒绝启动；失败时 recover 并重试一次 | `src/octop_browser/cdp/launcher.py:497-615` |
| `get_page_ws_url` | 粘性 target → 非空白页 → 任意页 → 创建空白页 | `src/octop_browser/cdp/launcher.py:618-671` |
| `terminate_browser` | `Browser.close` 优雅关闭 → 轮询端口 → `pkill` + 清锁 | `src/octop_browser/cdp/launcher.py:440-494` |
| `prepare_chrome_launch` | `XDG_RUNTIME_DIR` 修正、profile 可写性检查、清 Singleton 锁、同步 env profiles dir | `src/octop_browser/cdp/launch_prep.py:207-228` |
| `recover_profile` | 退出码 21 / SingletonLock 冲突时重命名旧目录并强制临时迁址 | `src/octop_browser/cdp/launch_prep.py:231-251` |

- **继承/调用本底座的上游封装清单**：`BrowserSession`（[browser-session-engine](browser-session-engine.md)）、`RecordController`（[record-replay-subsystem](record-replay-subsystem.md)）、`install.py` 的 Playwright 缓存探测；具体字典契约见 [集成总览](../integrations/index.md)。

## 4. 变更爆炸半径与架构审计

- **高扇入底座**：`CDPClient.send`（`src/octop_browser/cdp/client.py:75`）被全部动作与录制调用；改签名或异常文案必须全仓搜索并跑全量单测。
- **高扇入底座**：`settings.cdp_host`（`src/octop_browser/settings.py:139`）驱动 HTTP 探测、`--remote-debugging-address`、切标签与关闭；禁止硬编码 `localhost`。
- **延迟导入记录**：`launch_or_attach` 内延迟导入 `launch_prep`（`src/octop_browser/cdp/launcher.py:536-539`）、`terminate_browser` 内延迟导入（`:485-488`）、`_InternalCDPSession.close` 内延迟导入 `terminate_browser`（`src/octop_browser/session.py:156-158`）、`idle.reap_now` 内延迟导入 `terminate_browser` 与 `_drop_session`（`src/octop_browser/idle.py:75-76`）；目的均为规避循环依赖。
- **子进程边界**：Chrome 以 `start_new_session=True` 脱离父进程组（macOS headed 除外，`src/octop_browser/cdp/launcher.py:572-576`）；stderr 写入匿名临时文件便于启动失败诊断（`:554`）。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **修改 CDP 帧或错误文案**：同步 `browser_tool._is_disconnected_error`（`src/octop_browser/tool_interface.py:83-88`）→ 更新 [chrome-cdp 契约](../integrations/downstream/chrome-cdp.md) → 跑 `tests/unit/test_launcher.py`、`tests/unit/test_mcp_server.py`。
- **修改启动标志**：需验证 `_should_disable_gpu`/`_should_disable_dev_shm`/`_should_disable_sandbox` 三态优先级（Linux/容器/root 场景），跑 `tests/unit/test_launcher.py`、`tests/unit/test_launch_prep.py`。
- **修改 profile 可写性自愈**：不能改全局 `BROWSER_USE_PROFILES_DIR`（`src/octop_browser/cdp/launch_prep.py:144-152`），否则多 profile 进程互相重定向。
- **特殊协议陷阱**：`Input` 域无 `enable` 方法；`Page.captureScreenshot` 需提高 WebSocket `max_size`；`/json/new` 用 PUT。详见 [CDP 契约](../integrations/downstream/chrome-cdp.md)。
