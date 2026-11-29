---
kind: component
scope: chromium-installer
status: draft
origin: generated
source_paths: [src/octop_browser/install.py, src/octop_browser/linux_deps.py, src/octop_browser/playwright_download.py]
symbols: [ensure_chromium, install_chromium_stream, verify_chromium, _stream_subprocess, build_install_steps, race_download_sources]
upstream: [architecture/cli.md, architecture/mcp-api-service.md]
downstream: [integrations/downstream/playwright-installer.md, business/wf-install-browser.md]
---

# `chromium-installer`（一次性引导 / 子进程编排组件）

本组件负责在浏览器首次使用前准备 Chromium：自举 Playwright 包、竞速下载源、补 OS 共享库与 CJK 字体、验证可执行。它有两种面向调用方的形态——同步 `ensure_chromium` 与异步事件流 `install_chromium_stream`，两者共享判据但代码独立。

## 1. 后台任务类型全集（Job Registry）

| 任务标识 | 触发源 | 超时阈值 | 执行主函数 | 产物落点 |
|---|---|---|---|---|
| pip-bootstrap | `ensure_chromium`/流式的 `playwright` 不可导入分支 | `subprocess.run` 无显式超时（同步）/ 由调用方 `is_disconnected` 控制（流式） | `_run_pip_install` (`src/octop_browser/install.py:152-175`) | 当前 Python 环境 |
| chromium-download | 同上 | 探测 `_PROBE_TIMEOUT_S = 4.0`（`src/octop_browser/playwright_download.py:20`） | `race_download_sources` (`:108-148`) | Playwright 缓存目录 |
| system-deps | Linux 且下载后 | 每个包管理器命令无显式超时，sudo 用 `-n` 禁止交互（`src/octop_browser/linux_deps.py:190-206`） | `_run_install_deps` (`src/octop_browser/install.py:186-222`) | 系统共享库/字体 |
| verify | 所有形态的最后一步 | `timeout=10`（`src/octop_browser/install.py:245`） | `verify_chromium` (`:230-272`) | `(bool, str)` |
| stream-events | MCP `install_browser` | 消费者断开即 kill 子进程（`src/octop_browser/install.py:401-407`） | `_stream_subprocess` (`:377-420`) | `InstallEvent` 序列 |

## 2. 执行流与并发控制调用树

```text
install CLI: main (cli.py:637) -> chromium_executable() 短路 or ensure_chromium()
  ensure_chromium (install.py:280)
    ├─ [fast path] :294 verify -> True
    ├─ [pip] :316 -> _playwright_available()? -> _skip_pip_bootstrap()? -> _run_pip_install()
    ├─ [download] :332 race_download_sources(build_download_candidates())
    │     └─ ThreadPoolExecutor(max_workers=3) 并发 TTFB 探测 (playwright_download.py:122-137)
    ├─ [deps] :361 _run_install_deps() -> build_install_steps() (linux_deps.py:220)
    └─ [verify] :364 verify_chromium() -> [exe, "--version"]

MCP: call_tool("install_browser") -> _handle_install_browser (mcp_server.py:372)
  └─ async for event in install_chromium_stream() -> 聚合 log/done/success/error
```

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> probing: chromium_executable()
    probing --> verified: verify rc=0
    probing --> fixing: 二进制存在但不可运行
    fixing --> verified: deps 修复成功
    fixing --> downloading: 修复失败
    downloading --> deps: download rc=0
    deps --> verifying: 完成或跳过
    verifying --> verified: rc=0
    verifying --> failed: rc!=0 / timeout
    failed --> [*]
    verified --> [*]
```

| 状态存储与轮询机制 | 代码实现 | 源码锚点 |
|---|---|---|
| 下载候选排序 | TTFB 升序，失败候选剔除，全失败原序兜底 | `src/octop_browser/playwright_download.py:121-148` |
| 已安装包探测 | `importlib.invalidate_caches()` + `find_spec("playwright")`，避免 pip 后缓存未刷新 | `src/octop_browser/install.py:108-120` |
| 子进程输出 | 流式版逐行 `yield {"log": line}`；同步版 `capture_output=quiet` | `src/octop_browser/install.py:408-415`, `src/octop_browser/install.py:159-164` |
| 进程重启影响 | 无持久任务态；安装结果完全体现在文件系统 | `src/octop_browser/install.py:280-369` |

## 4. 变更爆炸半径与架构审计

- **高扇入底座**：`chromium_executable()`（`src/octop_browser/install.py:94-100`）被 CLI、MCP、安装流水线与 launcher 的 Playwright 回退共用。
- **高扇入底座**：`build_download_candidates()`（`src/octop_browser/playwright_download.py:46-80`）决定下载源；改错会导致离线环境安装失败。
- **并发边界**：`ThreadPoolExecutor` 仅用于网络探测（`src/octop_browser/playwright_download.py:123`），实际下载串行逐候选执行，避免多份二进制同时写入缓存。
- **环境约束**：所有子进程用固定 argv、`shell=False`；`sudo -n` 保证不挂起等待 TTY。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **改安装流水线**：同步版（`src/octop_browser/install.py:280-369`）与流式版（`:486-620`）必须同时改；再更新 [WF-04](../business/wf-install-browser.md) 与 [playwright-installer 契约](../integrations/downstream/playwright-installer.md)。
- **改环境变量开关**：`OCTOP_SKIP_PLAYWRIGHT_PIP`、`HARNESS_SKIP_PLAYWRIGHT_PIP`、`OCTOP_MULTI_PIP_BOOTSTRAP`、`HARNESS_MULTI_PIP_BOOTSTRAP`（`src/octop_browser/install.py:76-78`, `:145-149`）需登记到 [配置手册](../contracts/configuration.md) 与模块 docstring。
- **改包管理表**：`linux_deps.py` 的 `_MANAGERS`/`_PACKAGES`/`_FONT_PACKAGES`/`_INSTALL_PREFIX` 四表必须保持键一致，跑 `tests/unit/test_linux_deps.py`。
- **改事件键**：`InstallEvent`（`src/octop_browser/install.py:81-91`）的 `log/done/success/error` 被 MCP 消费，改键会破坏进度回报。
- **必跑回归**：`uv run pytest tests/unit/test_install.py tests/unit/test_playwright_download.py tests/unit/test_linux_deps.py -q`。
