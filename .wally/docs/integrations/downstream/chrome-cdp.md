---
kind: downstream-contract
scope: chrome-cdp
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/session.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py, src/octop_browser/actions/js_eval.py, src/octop_browser/record/recorder.py]
symbols: [CDPClient.send, CDPClient.connect, Emulation.setDeviceMetricsOverride, Page.navigate, Runtime.evaluate, DOM.getDocument, DOM.querySelector, DOM.getBoxModel, DOM.resolveNode, Runtime.callFunctionOn, Input.dispatchMouseEvent, Input.dispatchKeyEvent, Page.captureScreenshot, Page.addScriptToEvaluateOnNewDocument, Runtime.addBinding]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Chrome DevTools Protocol（WebSocket）

CDP 是本仓唯一的真实浏览器控制通道：所有动作最终都以 `{"id","method","params"}` 帧经 `websockets` 发往页面级 WebSocket。本页展开业务封装层实际拼装的**每一个命令字典键与返回解包字段**，传输基类 `CDPClient` 见 [`cdp-transport`](../../architecture/cdp-transport.md)，HTTP 发现端点见 [Chrome Debug HTTP](chrome-debug-http.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装层 | `src/octop_browser/session.py` 与 `src/octop_browser/actions/*.py`、`src/octop_browser/record/recorder.py` | `src/octop_browser/session.py:262` |
| 底层传输基类 | `CDPClient.send(method, params)` | `src/octop_browser/cdp/client.py:75-116` |
| 帧格式 | `json.dumps({"id": msg_id, "method": method, "params": params or {}})` | `src/octop_browser/cdp/client.py:91-93` |
| 连接与帧上限 | `websockets.connect(ws_url, max_size=_settings.cdp_max_message_size)` | `src/octop_browser/cdp/client.py:67-70` |
| 连接后启用域 | `Page`、`DOM`、`Runtime` 逐个 `enable_domain`；`Input` 无 enable 方法直接 dispatch | `src/octop_browser/session.py:64-68` |
| 成功判定 | 响应含 `error` 键抛 `CDPSessionError`；否则返回 `result["result"]` 内层字典 | `src/octop_browser/cdp/client.py:113-116` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `nav_actions.navigate` | `BrowserSession.navigate`, `ReplayRunner.run` | [WF-01](../../business/wf-browser-action.md), [WF-03](../../business/wf-replay.md) | `src/octop_browser/session.py:266`, `src/octop_browser/record/replay.py:56` |
| `interact.click` | `BrowserSession.click`, `ReplayRunner.run` | WF-01, WF-03 | `src/octop_browser/session.py:385`, `src/octop_browser/record/replay.py:120` |
| `dom_tree` 内联命令 | `BrowserSession.dom_tree`, `ReplayRunner.run` | WF-01, WF-03 | `src/octop_browser/session.py:306`, `src/octop_browser/record/replay.py:112` |
| `capture.screenshot` | `BrowserSession.screenshot`, 失败取证 | WF-01, WF-03 | `src/octop_browser/session.py:361`, `src/octop_browser/record/replay.py:455` |
| `RecordSession._install_on_client` | `RecordController.start_in_process` | [WF-02](../../business/wf-record.md) | `src/octop_browser/record/recorder.py:165-180` |

## 3. 封装方法总清单（CDP 命令字全集）

| 序号 | CDP 方法 | 用途 | 读写类型 | 拼装位置 |
|---|---|---|---|---|
| 1 | `Emulation.setDeviceMetricsOverride` | 固定视口尺寸 | 写 | `src/octop_browser/session.py:86-94` |
| 2 | `Target.activateTarget` | 切换页面 target | 写 | `src/octop_browser/session.py:113-115` |
| 3 | `Page.navigate` | 导航 URL | 写 | `src/octop_browser/actions/navigate.py:37` |
| 4 | `Page.reload` | 刷新 | 写 | `src/octop_browser/actions/navigate.py:84` |
| 5 | `Page.getLayoutMetrics` | 取内容/视口尺寸 | 读 | `src/octop_browser/actions/capture.py:154`, `src/octop_browser/actions/capture.py:194` |
| 6 | `Page.captureScreenshot` | 截图 | 读 | `src/octop_browser/actions/capture.py:170` |
| 7 | `DOM.getDocument` | 取 DOM 根节点 | 读 | `src/octop_browser/session.py:306`, `src/octop_browser/actions/interact.py:48` |
| 8 | `DOM.querySelector` | 选择器解析节点 | 读 | `src/octop_browser/actions/interact.py:50-52` |
| 9 | `DOM.getBoxModel` | 取元素中心坐标 | 读 | `src/octop_browser/actions/interact.py:23`, `src/octop_browser/actions/capture.py:136` |
| 10 | `DOM.resolveNode` | ref 转 JS objectId | 读 | `src/octop_browser/actions/interact.py:239` |
| 11 | `Runtime.evaluate` | 表达式求值 | 读/写 | `src/octop_browser/actions/js_eval.py:19-26` 等 6 处 |
| 12 | `Runtime.callFunctionOn` | 在节点上执行函数 | 写 | `src/octop_browser/actions/interact.py:249-257` |
| 13 | `Input.dispatchMouseEvent` | 点击/滚轮/移动 | 写 | `src/octop_browser/actions/interact.py:75-84`, `src/octop_browser/actions/interact.py:124-133`, `src/octop_browser/actions/interact.py:152-159` |
| 14 | `Input.dispatchKeyEvent` | 键入/按键 | 写 | `src/octop_browser/actions/interact.py:104`, `src/octop_browser/actions/interact.py:181-198`, `src/octop_browser/actions/interact.py:215-220` |
| 15 | `Runtime.addBinding` | 注册注入脚本回传通道 | 写 | `src/octop_browser/record/recorder.py:170` |
| 16 | `Page.addScriptToEvaluateOnNewDocument` | 每次导航前注入录制脚本 | 写 | `src/octop_browser/record/recorder.py:172` |
| 17 | `Browser.close`（经 HTTP WebSocket，非 CDPClient） | 优雅关闭浏览器 | 写 | `src/octop_browser/cdp/launcher.py:471` |

## 4. 逐方法请求字典与响应解包契约

### 4.1 `Emulation.setDeviceMetricsOverride`（`src/octop_browser/session.py:74-96`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `width` | `int` | 必填 | `1440` | `max(int(cfg.viewport_width), 1)` | `src/octop_browser/session.py:83` |
| `height` | `int` | 必填 | `900` | `max(int(cfg.viewport_height), 1)` | `src/octop_browser/session.py:84` |
| `deviceScaleFactor` | `int` | 必填 | `1` | 常量 | `src/octop_browser/session.py:91` |
| `mobile` | `bool` | 必填 | `False` | 常量 | `src/octop_browser/session.py:92` |

失败仅记 debug 日志，不阻断连接（`src/octop_browser/session.py:95-96`）。

### 4.2 `Page.navigate` 与加载等待（`src/octop_browser/actions/navigate.py:25-57`）

| 下游字典键路径 | 类型 | 必填 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `url` | `str` | 是 | — | `browser_tool` / CLI 入参原样透传 | `src/octop_browser/actions/navigate.py:37` |

返回解包：`result["errorText"]` 非空即返回 `success=False`、`error="Navigation failed for <url>: <errorText>"`（`src/octop_browser/actions/navigate.py:38-45`）；监听 `Page.loadEventFired`，等待上限 `_LOAD_EVENT_TIMEOUT_SECONDS = 5.0`，超时静默继续（`:13`, `:46-49`）；`frameId` 仅取值后丢弃（`:53`）。导航前必须 `ref_cache.invalidate()`（`:28`）。

### 4.3 `Runtime.evaluate` 通用字典（`src/octop_browser/actions/js_eval.py:19-26`）

| 下游字典键路径 | 类型 | 必填 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `expression` | `str` | 是 | — | 用户 JS 或内部构造的探测表达式 | `src/octop_browser/actions/js_eval.py:22` |
| `returnByValue` | `bool` | 是 | `True` | 常量，避免返回对象句柄 | `src/octop_browser/actions/js_eval.py:23` |
| `awaitPromise` | `bool` | 仅 `eval_js` | `True` | `eval_js` 专属；`dom_tree`/`wait`/`screenshot` 的探测调用不带此键 | `src/octop_browser/actions/js_eval.py:24` |

返回解包：`result["result"]["subtype"]=="error"` 时取 `description` 作为 `ToolResult.error`（`:28-40`）；`value` 为 dict 直接作为 `content`，为 list/标量则 `json.dumps`，`None` 输出 `"null"`（`:41-48`）。`wait` 动作在表达式中额外拼接 `selector` 的 `!!document.querySelector(...)`，由 `json.dumps(selector)` 转义（`src/octop_browser/session.py:504-518`）。

### 4.4 DOM 读取与交互字典

| CDP 方法 | 请求字典键 | 组装行号 | 返回解包键与规则 |
|---|---|---|---|
| `DOM.getDocument` | `depth: -1`（dom_tree）/ `depth: 0`（selector 定位） | `src/octop_browser/session.py:306`, `src/octop_browser/actions/interact.py:48` | `doc["root"]["nodeId"]` 作为根节点；根节点整体交给 `DOMBuilder` |
| `DOM.querySelector` | `nodeId: root_id`, `selector: str` | `src/octop_browser/actions/interact.py:50-52` | `nodeId` 为 `0` 时抛 `CDPSessionError("Selector ... matched no elements.")`（`:53-55`） |
| `DOM.getBoxModel` | `nodeId: int` | `src/octop_browser/actions/interact.py:23` | `model["content"]` 八点数组，中心点为 `(c[0]+c[4])/2, (c[1]+c[5])/2`（`:24-29`） |
| `DOM.resolveNode` | `nodeId: int` | `src/octop_browser/actions/interact.py:239` | `object["objectId"]` 缺失抛 `CDPSessionError`（`:240-242`） |
| `Runtime.callFunctionOn` | `objectId`, `functionDeclaration`（设置 value 并派发 `input`/`change`）, `arguments: [{"value": value}]`, `returnByValue: True` | `src/octop_browser/actions/interact.py:243-257` | 不读取返回，仅以成功为准 |
| `Input.dispatchMouseEvent`（点击） | `type` 依次 `mousePressed`/`mouseReleased`, `x`, `y`, `button: "left"`, `clickCount: 1` | `src/octop_browser/actions/interact.py:74-84` | 无返回体 |
| `Input.dispatchMouseEvent`（滚轮） | `type: "mouseWheel"`, `x: 400`, `y: 300`, `deltaX`, `deltaY` | `src/octop_browser/actions/interact.py:120-133` | `down`→`deltaY=amount`，`up`→`-amount`，`left/right` 仅设 `deltaX` |
| `Input.dispatchMouseEvent`（悬停） | `type: "mouseMoved"`, `x`, `y` | `src/octop_browser/actions/interact.py:152-159` | 无返回体 |
| `Input.dispatchKeyEvent`（键入） | `type: "char"`, `text: 单字符` | `src/octop_browser/actions/interact.py:103-104`, `src/octop_browser/actions/interact.py:197-198` | 逐字符发送，`fill` 前先按 Ctrl/Meta+A 与 Backspace（`:180-196`） |
| `Input.dispatchKeyEvent`（按键） | `type` 为 `keyDown`/`keyUp`, `key`, `code` | `src/octop_browser/actions/interact.py:209-220` | `Enter/Tab/Escape/Backspace` 有显式 `code` 映射，其余 `code=key` |

`click` 的目标解析顺序为 `ref → selector → (x,y)`，三者皆无抛 `ValueError`（`src/octop_browser/actions/interact.py:32-60`）；`ref` 未命中抛 `CDPSessionError("Ref ... not found. Call dom_tree() first.")`（`:41-45`），与 `hover`、`select_value`、`capture.screenshot` 的同类错误文案一致。

### 4.5 截图字典（`src/octop_browser/actions/capture.py:87-228`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `format` | `str` | 必填 | `"png"` | 常量 | `src/octop_browser/actions/capture.py:125` |
| `clip` | `dict` | `element_ref` 命中或 `full_page=True` 时写入 | 视口截图不带该键 | `element_ref` 取 `bbox` 最小值/最大值算 x/y/width/height；`full_page` 取 `cssContentSize` | `src/octop_browser/actions/capture.py:143-149`, `src/octop_browser/actions/capture.py:161-167` |
| `clip.scale` | `int` | 随 `clip` | `1` | 常量 | `src/octop_browser/actions/capture.py:148`, `src/octop_browser/actions/capture.py:166` |
| `captureBeyondViewport` | `bool` | 仅 `full_page` | `True` | 常量 | `src/octop_browser/actions/capture.py:168` |

返回解包：`result["data"]` 为空 base64 时返回 `success=False`，错误文案固定为 `Page.captureScreenshot returned empty data`（`:171-183`）；解码后写盘路径由 `_resolve_path` 决定（`:46-59`）；`metadata` 固定写入 `path/url/title/full_page/element_ref/width/height/size_kb` 八个键（`:206-215`），`ActionMetrics.screenshot_size_kb` 与 `metadata.size_kb` 均为 `len(img_bytes)//1024`（`:225`）。

### 4.6 录制注入与事件回传字典

| 字典方向 | 精确键 | 值来源 | 源码锚点 |
|---|---|---|---|
| `Runtime.addBinding` 请求 | `name` | `binding_name = "__hbr_emit_" + secrets.token_hex(8)` | `src/octop_browser/record/recorder.py:72`, `src/octop_browser/record/recorder.py:170` |
| `Page.addScriptToEvaluateOnNewDocument` 请求 | `source` | `"globalThis.__HBR_RECORDER_CONFIG__ = " + json.dumps(config) + ";\n" + recorder.js` | `src/octop_browser/record/recorder.py:152-163`, `src/octop_browser/record/recorder.py:172` |
| 注入配置字典 | `recordingId`, `bindingName`, `nonce`, `targetId` | manifest 与随机 `secrets.token_urlsafe(32)` | `src/octop_browser/record/recorder.py:155-160` |
| 脚本回传外层字典 | `nonce`, `schemaVersion: "1.0"`, `event` | `emit()` 组装 | `src/octop_browser/record/injected/recorder.js:55-73` |
| `event` 内层字典 | `localSeq`, `kind`, `ts`, `targetId`, `page`, 以及各事件专属键 | `page` 含 `targetId/url/title/viewport{width,height,scrollX,scrollY}` | `src/octop_browser/record/injected/recorder.js:41-53`, `src/octop_browser/record/injected/recorder.js:63-70` |

回传校验：binding 名不符直接丢弃；payload 超过 `max_event_bytes`（默认 65536）或未通过每秒 `max_events_per_second`（默认 100）限流直接丢弃；`nonce` 不符丢弃；`kind` 非字符串丢弃（`src/octop_browser/record/recorder.py:256-286`）。事件 `kind` 全集见 [录制业务流程](../../business/wf-record.md)。

## 5. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| 响应含 `error` 键 | CDP 命令被浏览器拒绝 | `CDPSessionError("CDP error for <method>: <error>")` | `src/octop_browser/cdp/client.py:113-114` |
| `asyncio.TimeoutError` | 等待响应超过 `cfg.cdp_timeout`（默认 30s） | `CDPSessionError("Timeout waiting for response to <method>")` | `src/octop_browser/cdp/client.py:100-104` |
| 未连接时 `send` | WebSocket 为空 | `CDPSessionError("Not connected")`；`browser_tool` 据文案 `not connected` / `connection lost` 判定为重连触发条件 | `src/octop_browser/cdp/client.py:83-84`, `src/octop_browser/tool_interface.py:83-88` |
| 接收循环异常 | 连接中断 | 所有 pending future 置 `CDPSessionError("Connection lost: ...")` | `src/octop_browser/cdp/client.py:172-176` |
| JS 返回 `subtype=error` | 页面脚本抛错 | `ToolResult(success=False, error=description)` | `src/octop_browser/actions/js_eval.py:28-40` |

完整错误字典见 [错误码字典](../../contracts/error-codes.md)。

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **新增 CDP 命令**：在对应 `actions/*.py` 写字典拼装 → 在 [调用链全景](../../overview/callchain-panorama.md) 补 hop → 在 `tests/unit/test_navigate_actions.py` 或对应单测加参数断言 → 若新增事件订阅，同步 `client.on/off` 注销避免泄漏。
- **修改 `CDPClient.send` 帧格式或错误文案**：直接影响 `browser_tool` 的 `_is_disconnected_error` 重连判定（`src/octop_browser/tool_interface.py:83-88`）与录制事件回传校验，必须同步更新并重跑 `tests/unit/test_mcp_server.py`、`tests/unit/test_record_daemon_client.py`。
- **特殊协议陷阱**：`Input` 域没有 `enable` 方法（`src/octop_browser/session.py:67-68`）；`Page.captureScreenshot` 超大响应受 `BROWSER_USE_CDP_MAX_MESSAGE_SIZE` 限制，设为 `0` 时才解除上限（`src/octop_browser/cdp/client.py:67-70`）；全页截图必须配合 `captureBeyondViewport=True`，否则只截可视区。
