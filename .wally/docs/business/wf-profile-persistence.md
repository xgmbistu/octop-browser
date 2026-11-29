---
kind: workflow
scope: WF-05
status: draft
origin: generated
source_paths: [src/octop_browser/profile.py, src/octop_browser/idle.py, src/octop_browser/session.py, src/octop_browser/settings.py, src/octop_browser/cdp/launcher.py]
symbols: [ProfileManager.get_or_create, Profile.load_target, Profile.save_target, idle_controller_for, BrowserIdleController.reap_now, terminate_browser]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/chrome-debug-http.md, business/domain-models/tool-result.md]
---

# WF-05 · 配置 Profile 的会话持久化与跨进程重连闭环

CLI 每条命令都是短生命周期进程，本流程用「同名 profile → 固定 user-data-dir + 固定 CDP 端口 + 目标标签粘性文件」三件套保证登录态与当前标签跨命令延续，并用 idle 回收器在空闲超时后停止本地 Chrome。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
BrowserSession.create(profile="work") -> src/octop_browser/session.py:198
  ├─ src/octop_browser/profile.py:165 ProfileManager.get_or_create(name)
  │    ├─ src/octop_browser/profile.py:169 data_dir = base_dir / name; mkdir(parents=True)
  │    ├─ src/octop_browser/profile.py:151 _assign_port: 读 .octop-browser-profiles.json，占用则从 cdp_port_start 递增
  │    └─ src/octop_browser/profile.py:172 Profile(name, data_dir, cdp_port)
  ├─ src/octop_browser/idle.py:132 idle_controller_for(profile, cfg)
  │    └─ [guard] timeout<=0 或 cdp_ws_url 非空或 host 非本地 -> None
  ├─ src/octop_browser/session.py:59 launch_or_attach(profile, headless)
  │    └─ [if 端口在用] 直接 attach；[else] 本地启动 Chrome（见 chrome-debug-http 契约）
  ├─ src/octop_browser/cdp/launcher.py:618 get_page_ws_url(port, profile)
  │    ├─ [1] profile.load_target() 的粘性 id 若仍存活 -> 复用
  │    ├─ [2] 首个非 about:blank 页面 -> [3] 任意页面 -> [4] 创建空白页
  │    └─ profile.save_target(chosen["id"]) 写回状态文件
  └─ src/octop_browser/idle.py:43 controller.start() -> asyncio.Task(_run)

命令结束 -> CLI 进程退出但 Chrome 存活（start_new_session=True）
下一次 CLI 调用 -> 同名 profile -> _assign_port 命中已有端口 -> attach -> load_target 恢复标签

关闭与回收:
  close_session(kill=False) -> src/octop_browser/tool_interface.py:125 仅断开 CDP，Chrome 继续运行
  close_session(kill=True)  -> src/octop_browser/tool_interface.py:140 terminate_browser()
  idle 超时             -> src/octop_browser/idle.py:98 _check_once() -> :70 reap_now()
                             -> _drop_session + terminate_browser + 注销 controller
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 目录创建 | `ProfileManager.get_or_create` (`src/octop_browser/profile.py:169-170`) | `name not in self._profiles` 时才创建目录 | 重复调用命中内存缓存 | 写 `profiles_dir/<name>/` |
| 端口分配 | `_assign_port` (`src/octop_browser/profile.py:151-163`) | 已分配则复用；否则从 `cdp_port_start`（默认 9222）起找未用端口 | 端口写回 `.octop-browser-profiles.json` | 同名 profile 端口稳定 |
| 旧版兼容 | `load_target` / `_load_ports` (`src/octop_browser/profile.py:55-60`, `:125-129`) | 新文件不存在时读 `.harness-browser-*` 旧文件 | 老用户 cookies 与端口不丢失 | 只读 |
| 粘性标签 | `get_page_ws_url` (`src/octop_browser/cdp/launcher.py:651-669`) | 缓存 id 在存活页面列表中 → 复用；否则 `clear_target()` 后走启发式 | 避免每次 CLI 调用落到 `about:blank` | 覆写 `.octop-browser-target.json` |
| 空白页复用 | `new_tab` (`src/octop_browser/session.py:578-590`) | `not force_new and url and current_url in _REUSABLE_BLANK_URLS` | 复用当前空白标签而非新建 | 减少标签数 |
| idle 启用条件 | `idle_controller_for` (`src/octop_browser/idle.py:137-139`) | `timeout_seconds <= 0` 或 `cdp_ws_url` 非空或 `cdp_host not in {localhost,127.0.0.1,::1}` | 返回 `None`，不启动回收器 | 无后台任务 |
| 超时换算 | `idle_controller_for` (`src/octop_browser/idle.py:137`) | `max(float(idle_timeout_minutes), 0.0) * 60.0` | 环境变量单位为分钟，默认 0 即关闭 | 决定 watchdog 周期 |
| 活动判定 | `_check_once` (`src/octop_browser/idle.py:98-109`) | `_active_commands == 0` 且 `idle_for >= timeout_seconds` | 触发 `reap_now()` | 停止 Chrome |
| 活动刷新 | `activity_started/finished` (`src/octop_browser/idle.py:50-60`) | 每次 `CDPClient.send` 默认 `track_activity=True` | 刷新 `_last_activity`；`send_passive` 不刷新（`src/octop_browser/cdp/client.py:118-122`） | 健康探测不会延长寿命 |
| 回收失败重试 | `reap_now` (`src/octop_browser/idle.py:86-89`) | `terminate_browser` 返回 False | 把 `_last_activity` 回拨到即将到期，稍后重试 | 不误判已回收 |

## 3. 状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> no_profile: 首次引用 profile
    no_profile --> attached: 分配端口并启动/附着 Chrome
    attached --> attached: 同名命令复用端口与粘性 target
    attached --> detached: close_session(kill=false) / 进程退出
    detached --> attached: 下一条 CLI 命令重新附着
    attached --> reaped: kill=true 或 idle 超时
    reaped --> no_profile: controller 与 registry 注销
```

- **不变量**：登录态只由 Chrome user-data-dir 承载（`src/octop_browser/profile.py:169`），不得新增旁路 cookie 文件；多用户共享进程时 `ensure_profile_writable` 只改单个 `profile.data_dir`，不改全局 `BROWSER_USE_PROFILES_DIR`（`src/octop_browser/cdp/launch_prep.py:144-152`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 端口已被外部进程占用 | `src/octop_browser/cdp/launcher.py:508-514` | 判定为附着，不启动新 Chrome |
| profile 目录不可写或位于 `/root` | `src/octop_browser/cdp/launch_prep.py:160-186` | 重命名为 `<name>.stale-<ts>` 并迁到 `/tmp/octop-browser-profiles-<uid>/` |
| 陈旧 SingletonLock 导致退出码 21 | `src/octop_browser/cdp/launcher.py:583-599` | `recover_profile` 后重新准备环境并重试一次 |
| 状态文件损坏 | `src/octop_browser/profile.py:61-65`, `:130-134` | `json.JSONDecodeError`/`OSError` 时返回空并记 debug |
| target 已失效 | `src/octop_browser/cdp/launcher.py:656-660` | `clear_target()` 后回退到非空白页面 |
| 优雅关闭超时 | `src/octop_browser/cdp/launcher.py:479-483` | 兜底 `pkill_chrome_profile` + `clear_profile_locks` |
| 远程 CDP 无法关闭 | `src/octop_browser/cdp/launcher.py:452-453` | 非本地 host 直接返回 False，不尝试杀进程 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 修改 profile 目录布局：同步 `state_dir()`（`src/octop_browser/settings.py:78-92`）、`RecordingStore.base_dir`（`src/octop_browser/record/settings.py:24-29`）与 [部署与运行时目录契约](../operations/deployment-and-runtime.md)。
2. 修改端口分配规则：同步 `launcher` 的远程主机拒绝逻辑（`src/octop_browser/cdp/launcher.py:517-523`）与 `tests/unit/test_profile.py`、`tests/unit/test_launcher.py`。
3. 新增导航类动作：必须清 `RefCache`，否则粘性 target 切换到新标签后旧 ref 会指向错误 nodeId（见 [WF-01](wf-browser-action.md)）。
4. 修改 idle 逻辑：同步 `CDPClient.send` 的 `track_activity` 语义与 `tests/unit/test_idle.py`；禁止把 `send_passive` 计入活动。
