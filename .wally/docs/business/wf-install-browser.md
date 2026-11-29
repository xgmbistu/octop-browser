---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/linux_deps.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py]
symbols: [ensure_chromium, install_chromium_stream, verify_chromium, race_download_sources, build_install_steps, _handle_install_browser]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/playwright-installer.md, operations/deployment-and-runtime.md]
---

# WF-04 · Chromium 二进制引导安装闭环

`install-browser` 是运行前的**一次性**引导：按需自举 Playwright 包，竞速下载源取 Chromium，补系统共享库与中文字体，最后用 `chrome --version` 判定成功。存在同步 CLI 与流式 MCP 两条执行形态，共用同一套判据。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
CLI: octop-browser install-browser -> src/octop_browser/cli.py:637 main()
  ├─ src/octop_browser/cli.py:638 chromium_executable() 已存在 -> 打印路径并 return 0（幂等短路）
  └─ src/octop_browser/cli.py:642 ensure_chromium(quiet=args.quiet) -> bool -> 退出码 0/1

MCP: tool install_browser -> src/octop_browser/mcp_server.py:393 _handle_install_browser()
  └─ async for event in install_chromium_stream():
       ├─ [log] 累积 event["log"]
       └─ [done] success=event["success"], error=event["error"] -> TextContent("OK|FAILED...\n" + logs)

ensure_chromium (src/octop_browser/install.py:280)
  ├─ [fast path] src/octop_browser/install.py:294 chromium_executable() + verify_chromium() -> True 直接返回
  ├─ [broken binary] src/octop_browser/install.py:305 _run_install_deps() 后重新 verify_chromium
  ├─ [pip] src/octop_browser/install.py:316 [if not _playwright_available() and not _skip_pip_bootstrap()]
  │    └─ _run_pip_install() -> uv pip install / python -m pip install
  ├─ [download] src/octop_browser/install.py:332 race_download_sources(build_download_candidates())
  │    └─ 逐候选 _playwright_install_cmd() 子进程，首个返回 0 即 break
  ├─ [deps] src/octop_browser/install.py:361 _run_install_deps()（Linux best-effort）
  └─ [verify] src/octop_browser/install.py:364 verify_chromium() -> 唯一成功判据

install_chromium_stream (src/octop_browser/install.py:486) —— 同阶段但每步 yield InstallEvent
  └─ [disconnect] src/octop_browser/install.py:401 is_disconnected() 为真 -> proc.kill()
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 幂等短路 | `cli.main` (`src/octop_browser/cli.py:638-641`) / `install_chromium_stream` (`src/octop_browser/install.py:511-518`) | `chromium_executable()` 非空且验证通过 | 打印已有路径、返回成功，不下载 | 无写盘 |
| 损坏二进制修复 | `ensure_chromium` (`src/octop_browser/install.py:301-310`) | 二进制存在但 `verify_chromium` 失败 | 先 `_run_install_deps` 再复验，成功即返回 | 安装系统库 |
| pip 跳过开关 | `_skip_pip_bootstrap` (`src/octop_browser/install.py:123-125`) | `OCTOP_SKIP_PLAYWRIGHT_PIP` 或 `HARNESS_SKIP_PLAYWRIGHT_PIP` 值属于 `1/true/yes/on` | 跳过 pip，要求环境已装 Playwright | 无 |
| 多 pip 候选 | `_multi_pip_bootstrap_enabled` (`src/octop_browser/install.py:145-149`) | `OCTOP_MULTI_PIP_BOOTSTRAP` 或 `HARNESS_MULTI_PIP_BOOTSTRAP` 为真 | 依次尝试 `uv pip` 与 `python -m pip`，否则只取首选 | 子进程安装 |
| 探测超时 | `probe_source` (`src/octop_browser/playwright_download.py:20`, `:83-105`) | `_PROBE_TIMEOUT_S = 4.0`，1 KiB Range GET，5xx 视为失败 | 失败候选从竞速排名中剔除 | 无 |
| 竞速并发度 | `race_download_sources` (`src/octop_browser/playwright_download.py:122`) | `workers = min(len(candidates), 3)` | 最多 3 个并行探测；全部失败按原顺序兜底 | 无 |
| 包管理器选择 | `detect_package_manager` (`src/octop_browser/linux_deps.py:182-187`) | 顺序 `apt-get, dnf, yum, zypper, pacman, apk` | 首个在 PATH 中的管理器生效；未识别时仅跑 Playwright 命令 | 决定安装命令 |
| 提权策略 | `with_privileges` (`src/octop_browser/linux_deps.py:190-206`) | 非 root 且存在 `sudo` 时加 `sudo -n --` | 不交互等待密码，失败立即返回 | 子进程安装 |
| 字体可选性 | `build_install_steps` (`src/octop_browser/linux_deps.py:236-248`) | 字体步骤 `optional=True`，库步骤 `optional=False` | 字体失败不翻转整体结果；库首个成功后跳过后续库步骤 | 无 |
| 验证超时 | `verify_chromium` (`src/octop_browser/install.py:241-248`) | 子进程 `timeout=10` | 返回 `(False, "Chromium verification timed out")` | 判失败 |

## 3. 状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> probing: chromium_executable()
    probing --> verified: verify_chromium() == True
    probing --> fixing: 二进制存在但不可运行
    fixing --> verified: install-deps 后复验通过
    fixing --> downloading: 复验失败
    verified --> [*]
    downloading --> deps: 下载成功
    deps --> verifying: 依赖步骤完成或跳过
    verifying --> verified: chrome --version rc=0
    verifying --> failed: 否则
    failed --> [*]
```

- **不变量**：下载命令返回 0 不等于安装成功（`src/octop_browser/install.py:349-369`）；只有 `verify_chromium` 为真才可向 CLI/MCP 返回成功。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 重复安装 | `src/octop_browser/install.py:294-300` | 已验证二进制直接短路，避免重复下载 |
| 下载源失败 | `src/octop_browser/install.py:352-356`, `src/octop_browser/install.py:598-600` | 逐候选尝试并记 warning，全部失败才返回 False |
| 子进程不存在 | `src/octop_browser/install.py:165-167`, `src/octop_browser/install.py:346-348` | 记 error 并跳到下一个候选 |
| 消费者断开 | `src/octop_browser/install.py:401-407` | `proc.kill()` 并终止事件流 |
| 系统依赖不可装 | `src/octop_browser/install.py:186-222` | 仍继续验证，由验证结果给出精确缺库诊断 |
| 缺库诊断 | `src/octop_browser/install.py:256-267` | 从 stderr 抽首条含 `.so` 的行拼入 `manual_hint()` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 修改安装步骤：改 `install.py` 的流水线后必须同步流式版 `install_chromium_stream`（两处逻辑独立，不可只改同步版），并更新 [Playwright 安装器契约](../integrations/downstream/playwright-installer.md)。
2. 新增环境变量开关：登记到 [配置手册](../contracts/configuration.md) 与 `install.py` 模块 docstring（`src/octop_browser/install.py:1-41`）。
3. 新增发行版支持：改 `linux_deps.py` 的 `_MANAGERS`/`_PACKAGES`/`_FONT_PACKAGES`/`_INSTALL_PREFIX` 四张表，跑 `tests/unit/test_linux_deps.py`。
4. 必跑回归：`uv run pytest tests/unit/test_install.py tests/unit/test_playwright_download.py tests/unit/test_linux_deps.py -q`。
