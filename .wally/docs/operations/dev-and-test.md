---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [Makefile, pyproject.toml, .github/workflows/ci.yml, tests/unit/conftest.py, tests/integration/conftest.py]
symbols: [make_all, pytest_asyncio_mode, _isolate_octop_env, pytest_collection_modifyitems]
upstream: [INDEX.md]
downstream: [contracts/api-reference.md, architecture/index.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

本仓为 Python 库 + CLI + MCP 服务，无前端构建步骤；接口清单见 [入向接口参考](../contracts/api-reference.md)，进程与目录契约见 [部署与运行时](deployment-and-runtime.md)。所有质量命令经 `Makefile` 与 `uv`，`make all` 是提交门禁（format + lint + typecheck + test），CI 在 Python 3.11/3.12 双版本上跑同一套门禁。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源 | 备注 / 前置条件 |
|---|---|---|---|
| 安装依赖 | `make install`（`uv sync --extra dev`，无 uv 时 `pip install -e ".[dev]"`） | `Makefile:156-163` | Python >= 3.11（`pyproject.toml:14`） |
| 启用提交门禁 | `make install-hooks`（一次） | `Makefile:148-154` | 设置 `core.hooksPath=.githooks`，每次 commit 跑 `make all` |
| 全量门禁 | `make all` | `Makefile:120-121` | format → lint → typecheck → test |
| 格式化 | `make format` | `Makefile:130-134` | `ruff check --fix` + `ruff format`，会改写文件 |
| Lint | `make lint` | `Makefile:123-128` | `ruff check` + `ruff format --check`；规则 `E F I N W`，行宽 88（`pyproject.toml:55-62`） |
| 类型检查 | `make typecheck` | `Makefile:136-139` | `mypy src`，strict=true、Python 3.11（`pyproject.toml:73-76`） |
| 全量单测 | `make test` | `Makefile:141-144` | `pytest --cov=octop_browser --cov-report=term-missing` |
| 仅单测（无 Chrome） | `uv run pytest tests/unit/ -q` | `CODEBUDDY.md` Commands 节 | `asyncio_mode="auto"`（`pyproject.toml:78-83`） |
| 单文件/单用例 | `uv run pytest tests/unit/test_mode.py -q` / `...::test_env_override_browser_mode -q` | 同上 | 改单模块优先精准跑 |
| 集成测试 | `uv run pytest tests/integration/ -v` | `tests/integration/conftest.py:5-11` | 无 Chrome 时整组 skip |
| 启动 MCP | `make mcp` | `Makefile:114-116` | `python -m octop_browser.mcp_server`，默认 stdio |
| 构建包 | `make build` | `Makefile:64-77` | `uv build` 产出 wheel + sdist 到 `dist/` |
| 冒烟 CLI | `octop-browser --help` / `--version` | `src/octop_browser/cli.py:111-116` | 输出命令表与版本号 |

CI 入口：PR 触发 `.github/workflows/ci.yml:1-9`，矩阵 Python 3.11/3.12，依次 `make install` → 安装 Chromium → `make lint` → `make typecheck` → `make test`（`.github/workflows/ci.yml:25-44`）。发布由 `v*` tag 触发 `.github/workflows/release.yml`，构建后发 PyPI 并建 GitHub Release。

## 2. 源码模块 → 必跑回归测试映射表

| 被修改的源码文件 / 目录 | 必跑测试文件 | 覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `src/octop_browser/session.py` | `tests/unit/test_session.py`, `tests/integration/test_session.py` | 会话创建、动作分发、标签切换、metrics | `uv run pytest tests/unit/test_session.py -q` |
| `src/octop_browser/tool_interface.py` | `tests/unit/test_tool_interface.py` | 动作白名单、会话复用、断线重连、close_session | `uv run pytest tests/unit/test_tool_interface.py -q` |
| `src/octop_browser/cli.py` | `tests/unit/test_cli.py` | 参数映射、JSON 输出、退出码 | `uv run pytest tests/unit/test_cli.py -q` |
| `src/octop_browser/mcp_server.py` | `tests/unit/test_mcp_server.py` | Tool 列表、ACTION_MAP、call_tool 分支 | `uv run pytest tests/unit/test_mcp_server.py -q` |
| `src/octop_browser/settings.py`, `mode.py` | `tests/unit/test_settings.py`, `tests/unit/test_mode.py` | 环境变量覆盖、三态模式解析 | `uv run pytest tests/unit/test_settings.py tests/unit/test_mode.py -q` |
| `src/octop_browser/hooks.py`, `idle.py` | `tests/unit/test_hooks.py`, `tests/unit/test_idle.py` | 事件触发、回调异常隔离、idle 回收 | `uv run pytest tests/unit/test_hooks.py tests/unit/test_idle.py -q` |
| `src/octop_browser/profile.py` | `tests/unit/test_profile.py` | 端口分配、target 粘性、旧版兼容读取 | `uv run pytest tests/unit/test_profile.py -q` |
| `src/octop_browser/cdp/launcher.py`, `launch_prep.py` | `tests/unit/test_launcher.py`, `tests/unit/test_launch_prep.py` | 启动标志、附着、失败自愈、清理锁 | `uv run pytest tests/unit/test_launcher.py tests/unit/test_launch_prep.py -q` |
| `src/octop_browser/dom/builder.py`, `dom/refs.py` | `tests/unit/test_dom_builder.py`, `tests/unit/test_refs.py` | 四级 DOM、ref 生成与失效 | `uv run pytest tests/unit/test_dom_builder.py tests/unit/test_refs.py -q` |
| `src/octop_browser/actions/navigate.py`, `capture.py` | `tests/unit/test_navigate_actions.py`, `tests/unit/test_capture.py` | 导航 ref 失效、截图路径与 metadata | `uv run pytest tests/unit/test_navigate_actions.py tests/unit/test_capture.py -q` |
| `src/octop_browser/record/recorder.py`, `daemon.py` | `tests/unit/test_record_daemon_client.py` | IPC 请求/响应、事件脱敏与限流 | `uv run pytest tests/unit/test_record_daemon_client.py -q` |
| `src/octop_browser/record/semantic.py`, `matcher.py` | `tests/unit/test_record_replay_semantic.py` | 事件折叠、变量推断、匹配打分 | `uv run pytest tests/unit/test_record_replay_semantic.py -q` |
| `src/octop_browser/record/replay.py` | `tests/unit/test_record_replay_replay_runner.py`, `tests/integration/test_record_replay_e2e.py` | 逐步回放、验证、失败取证 | `uv run pytest tests/unit/test_record_replay_replay_runner.py -q` |
| `src/octop_browser/record/store.py`, `skill_generator.py` | `tests/unit/test_record_replay_store_skill.py` | 制品读写、Skill 生成 | `uv run pytest tests/unit/test_record_replay_store_skill.py -q` |
| `src/octop_browser/install.py`, `linux_deps.py`, `playwright_download.py` | `tests/unit/test_install.py`, `tests/unit/test_linux_deps.py`, `tests/unit/test_playwright_download.py` | 安装流水线、包管理表、下载源竞速 | `uv run pytest tests/unit/test_install.py tests/unit/test_linux_deps.py tests/unit/test_playwright_download.py -q` |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

1. **环境变量隔离**：`tests/unit/conftest.py:9-24` 的 autouse fixture 删除所有 `BROWSER_USE_*` 变量，并重置模块级 `settings` 单例的每个 dataclass 字段（`:18-24`）。新增单测不得直接修改全局单例。
2. **集成测试条件跳过**：`tests/integration/conftest.py:5-11` 用 `pytest_collection_modifyitems` 在 `find_chrome()` 返回 `None` 时给整组打 skip 标记；不得把 skip 当作通过。
3. **异步测试**：`pyproject.toml:79` 设 `asyncio_mode="auto"`，async 测试函数无需装饰器。
4. **mock 边界**：单测只 mock CDP/WebSocket、HTTP 探测与子进程边界，禁止 mock 业务规则本身；`ruff` 对测试文件放宽 `E501`（`pyproject.toml:61-62`）。
5. **提交禁令**：禁止提交 `dist/`、`.coverage`、`htmlcov/`、临时 profile 目录或录制样本；`make clean` 清理这些产物（`Makefile:170-180`）。

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 修改 `pyproject.toml` 依赖：说明新增运行依赖的理由（仓库 AGENTS.md 技术约束），同步 `uv.lock` 与 CI；禁止新增 Playwright/Selenium 运行时依赖。
- 修改 Makefile 目标：同步 `CODEBUDDY.md` 的 Commands 节与本页命令表。
- 修改 CI 矩阵或门禁：同步 `.github/workflows/release.yml` 的 `make test` 步骤与提交钩子的 `make all`。
