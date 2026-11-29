---
kind: downstream-contract
scope: chrome-debug-http
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/launcher.py, src/octop_browser/session.py, src/octop_browser/record/recorder.py]
symbols: [_get_ws_url, _port_in_use_at, launch_or_attach, get_page_ws_url, _list_page_targets, _create_blank_page_target, terminate_browser, switch_to_target, list_tabs, _target_infos]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Chrome HTTP Debug Endpoint

除 CDP WebSocket 外，本仓还用 `aiohttp` 直接访问 Chrome 的 HTTP 调试端口完成**端口探测、目标发现、空白页创建与优雅关闭**。这些请求在 `cdp/launcher.py`、`session.py`、`record/recorder.py` 三处业务封装中拼装，全部 host/port 走 `cfg.cdp_host` 与 `profile.cdp_port`，禁止硬编码 `localhost`。WebSocket 命令契约见 [chrome-cdp](chrome-cdp.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 底层传输 | `aiohttp.ClientSession`，每次请求独立建会话 | `src/octop_browser/cdp/launcher.py:382-386` |
| 主机来源 | `settings.cdp_host`（默认 `localhost`），非回环地址禁止启动 Chrome | `src/octop_browser/cdp/launcher.py:369`, `src/octop_browser/cdp/launcher.py:517-523` |
| 响应解析 | `resp.json(content_type=None)`，规避 Chrome 非标准 Content-Type | `src/octop_browser/cdp/launcher.py:386` |
| 超时 | `/json/version` 探测 `ClientTimeout(total=2)`；目标列表 `total=5`；端口占用 `total=1` | `src/octop_browser/cdp/launcher.py:384`, `src/octop_browser/cdp/launcher.py:678`, `src/octop_browser/cdp/launcher.py:426` |
| IPv6 规范化 | host 含冒号且未加括号时包成 `[host]` | `src/octop_browser/cdp/launcher.py:421`, `src/octop_browser/cdp/launcher.py:457-461` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `launch_or_attach` → `_get_ws_url` | `_InternalCDPSession.connect` | [WF-01](../../business/wf-browser-action.md) | `src/octop_browser/session.py:59` |
| `get_page_ws_url` | `_InternalCDPSession.connect`, `RecordController._attach` | WF-01, [WF-02](../../business/wf-record.md) | `src/octop_browser/session.py:60`, `src/octop_browser/record/recorder.py:339` |
| `_port_in_use_at` | `terminate_browser`, `launch_or_attach` | [WF-05](../../business/wf-profile-persistence.md) | `src/octop_browser/cdp/launcher.py:454`, `src/octop_browser/cdp/launcher.py:508` |
| `switch_to_target` 内联 HTTP | `BrowserSession.switch_tab`, `new_tab` | WF-01 | `src/octop_browser/session.py:121-124` |
| `list_tabs` 内联 HTTP | `BrowserSession.list_tabs` | WF-01 | `src/octop_browser/session.py:805-809` |
| `_find_blank_target_id` 内联 HTTP | `BrowserSession.new_tab` | WF-01 | `src/octop_browser/session.py:720-722` |
| `_target_infos` | `RecordSession.start`, `_attach_known_targets`, `_poll_targets` | WF-02 | `src/octop_browser/record/recorder.py:185-188` |

## 3. 封装方法总清单（HTTP 端点全集）

| 序号 | 端点与方法 | 用途 | 调用方封装 | 源码锚点 |
|---|---|---|---|---|
| 1 | `GET /json/version` | 取浏览器级 `webSocketDebuggerUrl`、判端口在用 | `_get_ws_url`, `_port_in_use_at`, `terminate_browser` | `src/octop_browser/cdp/launcher.py:369`, `src/octop_browser/cdp/launcher.py:425`, `src/octop_browser/cdp/launcher.py:462` |
| 2 | `GET /json` | 列出全部 target，过滤 `type=="page"` | `_list_page_targets`, `switch_to_target`, `list_tabs`, `_find_blank_target_id`, `_target_infos` | `src/octop_browser/cdp/launcher.py:677`, `src/octop_browser/session.py:121`, `src/octop_browser/session.py:808`, `src/octop_browser/session.py:721`, `src/octop_browser/record/recorder.py:185` |
| 3 | `PUT /json/new?about:blank`（失败回退 `GET`） | 无页面 target 时创建空白页 | `_create_blank_page_target` | `src/octop_browser/cdp/launcher.py:695-711` |
| 4 | `ws://.../devtools/browser/...` + `Browser.close` | 优雅关闭浏览器 | `terminate_browser` | `src/octop_browser/cdp/launcher.py:468-471` |

## 4. 逐端点请求与响应解包契约

### 4.1 `GET /json/version` → `_get_ws_url`（`src/octop_browser/cdp/launcher.py:350-398`）

| 请求要素 | 精确值 | 源码锚点 |
|---|---|---|
| URL | `http://{cfg.cdp_host}:{port}/json/version` | `src/octop_browser/cdp/launcher.py:369` |
| 重试预算 | `launch_retries`（默认 20）次，间隔 `launch_delay`（默认 0.25s） | `src/octop_browser/cdp/launcher.py:367-368` |
| 早退检查 | 传入 `process` 时每轮 `process.poll()`，进程已退出立即抛错并附 stderr 尾部 | `src/octop_browser/cdp/launcher.py:374-380` |

返回解包：`data["webSocketDebuggerUrl"]` 为浏览器级 WS 地址（`:387-389`）； stderr 尾部由 `_tail_stderr` 截取最后 4096 字节（`:401-417`）。

### 4.2 `GET /json` → 页面目标列表

| 消费方 | 请求字典 | 返回解包键与规则 | 源码锚点 |
|---|---|---|---|
| `_list_page_targets` | `ClientTimeout(total=5)` | 仅保留 `type == "page"` 的 dict；非 list 返回空 | `src/octop_browser/cdp/launcher.py:677-682` |
| `get_page_ws_url` | 同上 | 优先用 `profile.load_target()` 的粘性 id 匹配 `t["id"]`；失效则 `clear_target()`；否则取首个非 `about:blank` 页面；写回 `profile.save_target(id)`；返回 `chosen["webSocketDebuggerUrl"]` | `src/octop_browser/cdp/launcher.py:651-671` |
| `switch_to_target` | `ClientTimeout` 默认 | 匹配 `type=="page"` 且 `id==target_id`，缺 `webSocketDebuggerUrl` 抛 `RuntimeError`；随后重建 CDPClient、清空 ref 缓存、保存 target | `src/octop_browser/session.py:125-147` |
| `list_tabs` | 默认 | 组装 `TabInfo(tab_id, url, title, active)`；`active` 由 `load_target()` 决定，失效时回退首个页面 | `src/octop_browser/session.py:810-829` |
| `_find_blank_target_id` | 默认 | 跳过当前 target，返回 URL 在 `_REUSABLE_BLANK_URLS` 集合内的首个页面 id | `src/octop_browser/session.py:725-733` |
| `_target_infos` | `ClientTimeout(total=3)` | 过滤 `type=="page"`，供录制多标签页挂载 | `src/octop_browser/record/recorder.py:185-191` |

可复用空白 URL 集合为 `about:blank`、`chrome://newtab/`、`chrome://newtab`（`src/octop_browser/session.py:30`）；`get_page_ws_url` 在零页面目标时先尝试创建，仍失败才抛 `RuntimeError("No open page found in Chrome")`（`src/octop_browser/cdp/launcher.py:641-649`）。

### 4.3 `PUT /json/new?about:blank` → `_create_blank_page_target`（`src/octop_browser/cdp/launcher.py:685-712`）

| 要素 | 精确值 | 源码锚点 |
|---|---|---|
| URL | `http://{host}:{port}/json/new?about:blank` | `src/octop_browser/cdp/launcher.py:695` |
| 方法顺序 | 先 `session.put`（Chromium 规范），不存在则 `session.get`（旧版兼容） | `src/octop_browser/cdp/launcher.py:697-702` |
| 成功判定 | HTTP status `< 400` 且 payload 为 dict 且 `type == "page"` | `src/octop_browser/cdp/launcher.py:703-711` |

### 4.4 `Browser.close` 与进程兜底 → `terminate_browser`（`src/octop_browser/cdp/launcher.py:440-494`）

| 阶段 | 请求/动作 | 成功判定 | 源码锚点 |
|---|---|---|---|
| 准入 | `cdp_host` 必须属于 `localhost/127.0.0.1/::1`，且 `/json/version` 在用 | 否则直接 `False` | `src/octop_browser/cdp/launcher.py:452-455` |
| 优雅关闭 | `ws.send_json({"id": 1, "method": "Browser.close"})` | 异常仅记 debug，继续轮询 | `src/octop_browser/cdp/launcher.py:468-477` |
| 轮询 | 每 0.1s 查一次端口，上限 `timeout`（默认 3s） | 端口释放返回 `True` | `src/octop_browser/cdp/launcher.py:479-483` |
| 兜底 | `pkill_chrome_profile(data_dir)` + `clear_profile_locks(data_dir)` | 在 `asyncio.to_thread` 中执行 | `src/octop_browser/cdp/launcher.py:485-494` |

## 5. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|
| Chrome 进程提前退出 | `RuntimeError("Chrome exited immediately (returncode=...) before binding ...")` + stderr 尾部 | `src/octop_browser/cdp/launcher.py:377-380` |
| 重试耗尽仍未就绪 | `RuntimeError("Chrome did not start on ... after N attempts")` + stderr 尾部 | `src/octop_browser/cdp/launcher.py:395-398` |
| 非回环 host 尝试启动 | `RuntimeError("Cannot launch Chrome on remote host ...")` 并提示 `BROWSER_USE_CDP_WS_URL` | `src/octop_browser/cdp/launcher.py:517-523` |
| 未找到 Chrome 二进制 | `RuntimeError("Chrome/Chromium not found...")` | `src/octop_browser/cdp/launcher.py:525-531` |
| `cdp_ws_url` 已配置时切标签 | `RuntimeError("Cannot switch tabs when connected via BROWSER_USE_CDP_WS_URL")` | `src/octop_browser/session.py:107-110` |
| 目标标签不存在 | `RuntimeError("No page target found for tab ...")` | `src/octop_browser/session.py:133-134` |
| 守护进程不可达 | 返回标准 `{"ok": False, "error": "Record daemon is not running..."}`（属 Unix socket 契约，见 [record-daemon-ipc](record-daemon-ipc.md)） | `src/octop_browser/record/daemon.py:152-159` |

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **修改 host/port 来源**：所有 HTTP 拼装点必须统一走 `cfg.cdp_host` 与 `profile.cdp_port`；仓库约定禁止硬编码 `localhost`（见 [高危雷区](../../operations/pitfalls-and-adr.md)），改动后跑 `tests/unit/test_launcher.py`、`tests/unit/test_session.py`。
- **修改 `/json` 返回过滤条件**：需同步更新 `list_tabs` 的 `TabInfo` 构造、`new_tab` 的空白页复用判定与录制的 `_baseline_target_ids`，否则多标签回放会选错 tab。
- **修改 `terminate_browser` 关闭顺序**：影响 idle 回收（`src/octop_browser/idle.py:80`）与 `close_session --kill`（`src/octop_browser/tool_interface.py:140-151`），必须同步验证端口释放与锁清理。
- **特殊协议陷阱**：`/json/new` 在 Chromium 上是 PUT 而非 POST；`resp.json(content_type=None)` 不可改成默认解析，否则 Chrome 返回的 `text/plain; charset=utf-8` 会被拒绝。
