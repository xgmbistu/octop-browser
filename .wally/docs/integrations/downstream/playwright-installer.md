---
kind: downstream-contract
scope: playwright-installer
status: draft
origin: generated
source_paths: [src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/linux_deps.py, src/octop_browser/cdp/launcher.py]
symbols: [ensure_chromium, install_chromium_stream, verify_chromium, _stream_subprocess, race_download_sources, env_for_candidate, build_install_steps, _find_playwright_chromium]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Playwright 安装器子进程与外部包管理器

`install-browser` 是**一次性引导**：本仓不把 Playwright 作为运行时依赖，而是通过固定 `argv` 的 `subprocess` 调用 Playwright CLI 下载 Chromium，再用系统包管理器补齐共享库与中文字体。本页逐条展开发往外部 CLI 的命令数组、环境变量字典与 `InstallEvent` 返回字典键；浏览器实际驱动仍走 CDP（见 [chrome-cdp](chrome-cdp.md)）。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装文件 | `src/octop_browser/install.py` | `src/octop_browser/install.py:1-41` |
| 传输机制 | `subprocess.run` / `asyncio.create_subprocess_exec`，固定 `argv` 列表，`shell=False` | `src/octop_browser/install.py:159-164`, `src/octop_browser/install.py:385-390` |
| 安装成功最终判据 | `chrome --version` 返回码 0，而非下载命令返回码 | `src/octop_browser/install.py:230-272` |
| 二进制落点 | Playwright 标准缓存 `~/.cache/ms-playwright/chromium-<rev>/` 或 `$PLAYWRIGHT_BROWSERS_PATH` | `src/octop_browser/cdp/launcher.py:84-123` |
| 事件字典 | `InstallEvent` 为 `TypedDict`，`log` 与 `done/success` 互斥出现 | `src/octop_browser/install.py:81-91` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `ensure_chromium` | `cli.main` 的 `install-browser` 分支 | [WF-04](../../business/wf-install-browser.md) | `src/octop_browser/cli.py:637-643` |
| `install_chromium_stream` | `mcp_server._handle_install_browser` | MCP 工具 `install_browser` | `src/octop_browser/mcp_server.py:372-388` |
| `chromium_executable` | `cli.main`, `_PackageVersion` 之外的安装前判重 | WF-04 | `src/octop_browser/cli.py:638` |
| `find_chrome` / `_find_playwright_chromium` | `cdp.launcher.launch_or_attach` | [WF-01](../../business/wf-browser-action.md) | `src/octop_browser/cdp/launcher.py:525`, `src/octop_browser/cdp/launcher.py:187` |

## 3. 封装方法总清单（外部命令字全集）

| 序号 | 外部命令 | 目的 | 构造符号 | 源码锚点 |
|---|---|---|---|---|
| 1 | `uv pip install playwright --python <sys.executable>` | 首选 pip 引导 | `_pip_install_candidates` | `src/octop_browser/install.py:128-138` |
| 2 | `python -m pip install playwright` | pip 兜底 | `_pip_install_candidates` | `src/octop_browser/install.py:137` |
| 3 | `python -m playwright install chromium` | 下载浏览器二进制 | `_playwright_install_cmd` | `src/octop_browser/install.py:178-179` |
| 4 | `python -m playwright install-deps chromium` | Debian/Ubuntu 共享库 | `_playwright_install_deps_cmd` | `src/octop_browser/install.py:182-183` |
| 5 | `apt-get install -y ...` / `dnf` / `yum` / `zypper` / `pacman` / `apk` | 原生共享库补齐 | `_native_batch_step` | `src/octop_browser/linux_deps.py:251-260` |
| 6 | 各发行版 CJK 字体包命令 | 中文渲染，全部 `optional=True` | `_font_steps` | `src/octop_browser/linux_deps.py:263-285` |
| 7 | `sudo -n -- <cmd>` | 非 root 时提权，绝不交互等待密码 | `with_privileges` | `src/octop_browser/linux_deps.py:190-206` |
| 8 | `<exe> --version` | 最终验证 | `verify_chromium` | `src/octop_browser/install.py:241-246` |

## 4. 逐方法命令字典与环境变量契约

### 4.1 下载源竞速（`src/octop_browser/playwright_download.py:46-148`）

| 字典键 | 类型 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `DownloadCandidate.kind` | `str` | `custom` / `npmmirror` / `official` | 来源类型标识 | `src/octop_browser/playwright_download.py:54`, `src/octop_browser/playwright_download.py:66`, `src/octop_browser/playwright_download.py:75` |
| `DownloadCandidate.host` | `str` | 自定义源为 `PLAYWRIGHT_DOWNLOAD_HOST` 去尾斜杠；官方源为空串 | `_normalize_host` | `src/octop_browser/playwright_download.py:42-43`, `src/octop_browser/playwright_download.py:51` |
| `DownloadCandidate.probe_url` | `str` | `{host}/` 或 `https://cdn.playwright.dev/` | 1 KiB Range GET 探测 TTFB | `src/octop_browser/playwright_download.py:57`, `src/octop_browser/playwright_download.py:77`, `src/octop_browser/playwright_download.py:83-105` |

`PLAYWRIGHT_CDN_MIRROR` 固定为 `https://cdn.npmmirror.com/binaries/playwright`（`:17`）；官方别名集合包含 `cdn.playwright.dev` 两个微软镜像（`:21-27`），命中别名时不重复加入 custom 候选（`:52`）。竞速用最多 3 个 `ThreadPoolExecutor` worker 并行探测，按 TTFB 升序返回；全部探测失败时保留原目录顺序兜底（`:121-148`）。

### 4.2 子进程环境变量字典（`src/octop_browser/playwright_download.py:151-172`）

| 键 | 类型 | 必填 | 默认值 / 固定值 | 作用 | 组装行号 |
|---|---|---|---|---|---|
| `PLAYWRIGHT_DOWNLOAD_HOST` | `str` | 否 | custom/npmmirror 候选时注入，官方候选时 `pop` 移除 | 指定下载源 | `src/octop_browser/playwright_download.py:168-171` |
| `NO_COLOR` | `str` | 是 | `"1"` | 关闭 Node/chalk ANSI 输出 | `src/octop_browser/playwright_download.py:159` |
| `FORCE_COLOR` | `str` | 是 | `"0"` | 同上 | `src/octop_browser/playwright_download.py:160` |
| `NODE_DISABLE_COLORS` | `str` | 是 | `"1"` | 同上 | `src/octop_browser/playwright_download.py:161` |
| `DEBIAN_FRONTEND` | `str` | 仅 apt | `"noninteractive"` | 避免 apt 交互提示挂起 | `src/octop_browser/linux_deps.py:256`, `src/octop_browser/linux_deps.py:277` |

`plain_cli_env` 复制进程环境后再覆盖上述三键；`env_for_candidate` 先处理下载源再调用 `plain_cli_env`（`:165-172`）。安装器引导开关 `OCTOP_SKIP_PLAYWRIGHT_PIP` 与兼容名 `HARNESS_SKIP_PLAYWRIGHT_PIP` 决定是否跳过 pip 步骤（`src/octop_browser/install.py:76-78`, `src/octop_browser/install.py:123-125`）；`OCTOP_MULTI_PIP_BOOTSTRAP` 决定是否尝试多个 pip 候选（`src/octop_browser/install.py:145-149`）。

### 4.3 Linux 系统依赖步骤字典（`src/octop_browser/linux_deps.py:172-285`）

| `InstallStep` 键 | 类型 | 取值规则 | 源码锚点 |
|---|---|---|---|
| `label` | `str` | `playwright install-deps` / 包名 / `{manager} cjk-fonts` | `src/octop_browser/linux_deps.py:241`, `src/octop_browser/linux_deps.py:258`, `src/octop_browser/linux_deps.py:280` |
| `cmd` | `list[str]` | `_INSTALL_PREFIX[manager] + packages`，经 `with_privileges` 处理 | `src/octop_browser/linux_deps.py:251-260` |
| `env` | `dict[str,str] | None` | 当前步骤未单独设 env，apt 通过 `env DEBIAN_FRONTEND=noninteractive` 前缀实现 | `src/octop_browser/linux_deps.py:256` |
| `optional` | `bool` | 字体步骤为 `True`，共享库步骤为 `False` | `src/octop_browser/linux_deps.py:282` |

包管理器探测顺序固定为 `apt-get, dnf, yum, zypper, pacman, apk`（`src/octop_browser/linux_deps.py:25`, `src/octop_browser/linux_deps.py:182-187`）。`apt-get` 存在时先跑 Playwright 官方 `install-deps`，再跑原生 apt 兜底；其他管理器跳过 Playwright 命令避免 `apt-get: command not found`（`src/octop_browser/linux_deps.py:236-248`）。任一共享库步骤成功后即跳过后续必选步骤，字体步骤在库成功后逐个独立执行，单个字体包失败不影响整体（`src/octop_browser/install.py:445-471`）。

### 4.4 `InstallEvent` 返回字典（`src/octop_browser/install.py:81-91`, `src/octop_browser/install.py:377-420`）

| 键 | 类型 | 出现条件 | 值来源 | 组装行号 |
|---|---|---|---|---|
| `log` | `str` | 子进程每行 stdout/stderr | `line.decode("utf-8", errors="replace").rstrip("\n")` | `src/octop_browser/install.py:408-412` |
| `done` | `bool` | 终态事件 | 固定 `True` | `src/octop_browser/install.py:415` |
| `success` | `bool` | 终态事件 | `returncode == 0` | `src/octop_browser/install.py:415` |
| `error` | `str` | 调用失败或异常 | 异常字符串 | `src/octop_browser/install.py:394-395`, `src/octop_browser/install.py:420` |

MCP 侧消费规则：累积所有 `log` 行，`done` 时取 `success` 与可选 `error`，最终文本为 `OK` 或 `FAILED: <error>` 加日志正文（`src/octop_browser/mcp_server.py:372-388`）。同步版 `ensure_chromium` 不产事件，直接返回 `bool`（`src/octop_browser/install.py:280-369`）。

## 5. 下游错误码拦截与翻译

| 下游条件 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|
| Playwright 包不可导入且设置了跳过开关 | 返回 `False`，提示手工 `pip install playwright` | `src/octop_browser/install.py:316-325` |
| pip 引导全部失败 | 返回 `False`，记录 `playwright bootstrap failed` | `src/octop_browser/install.py:328-330` |
| 所有下载源失败 | 同步版返回 `False`；流式版产 `{"done": True, "success": False, "error": last_error}` | `src/octop_browser/install.py:357-358`, `src/octop_browser/install.py:600-602` |
| 二进制存在但缺共享库（返回码 127 或含 `shared libraries`） | 返回带 `.so` 行与 `manual_hint()` 的精确诊断 | `src/octop_browser/install.py:256-267` |
| 验证超时 | 返回 `(False, "Chromium verification timed out")` | `src/octop_browser/install.py:247-248` |
| 消费者断连 | `is_disconnected()` 为真时 `proc.kill()` 并终止事件流 | `src/octop_browser/install.py:401-407` |

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **新增下载源或改竞速超时**：改 `build_download_candidates` → 同步 `PLAYWRIGHT_DOWNLOAD_HOST` 文档与 [配置手册](../../contracts/configuration.md) → 更新 `tests/unit/test_playwright_download.py`。
- **新增发行版包名**：改 `_PACKAGES` 与 `_FONT_PACKAGES` → 验证 `_INSTALL_PREFIX` 是否支持该管理器 → 跑 `tests/unit/test_linux_deps.py`；禁止引入交互式 sudo。
- **修改 `InstallEvent` 键**：MCP 消费端 `_handle_install_browser` 与 CLI 输出都要同步，否则进度流会缺失终态。
- **特殊协议陷阱**：Playwright 安装器的 zip 文件名会带 ANSI 加粗，必须保留 `NO_COLOR/FORCE_COLOR/NODE_DISABLE_COLORS` 三键；`verify_chromium` 是唯一成功判据，下载命令返回 0 但二进制不可用时仍须报失败。
