---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, .github/workflows/release.yml, src/octop_browser/settings.py, src/octop_browser/record/store.py, src/octop_browser/record/daemon.py]
symbols: [state_dir, RecordingStore.create, socket_path, chromium_executable]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md]
---

# 部署产物、进程拓扑与持久化目录契约

本仓是发布到 PyPI 的 Python 库，不构建容器镜像，也没有常驻 HTTP 服务。运行期拓扑为「短生命周期 CLI/MCP 进程 + 被 detach 的 Chrome 进程 + 可选录制守护进程」，持久化全部落在用户态目录。

## 1. 构建资产清单

| 构建文件 | 构建产物 | 关键约束 |
|---|---|---|
| `pyproject.toml:1-6` | hatchling 构建后端，版本 `1.0.0`（`:10`） | `hatchling>=1.25,<1.33`，避免 Core Metadata 2.5 与旧 twine 不兼容 |
| `pyproject.toml:52-53` | wheel 仅含 `src/octop_browser` 包 | `py.typed` 随包发布（`:src/octop_browser/py.typed`） |
| `Makefile:64-77` | `dist/` 下 wheel + sdist | `uv build` 或 `python -m build --no-isolation` |
| `Makefile:81-102` | `make publish` / `publish-test` | `PYPI_TOKEN` 或交互输入；密码不明文落库、不进日志 |
| `.github/workflows/release.yml` | tag `v*` 触发构建 → PyPI 发布 → GitHub Release → 触发 main→develop 同步 | 使用 OIDC/id-token 与 `secrets.PYPI_API_TOKEN`（`.github/workflows/release.yml:9-11`, `:45-50`） |
| `.github/workflows/ci.yml` | PR 质量门禁 | Python 3.11/3.12 双版本 |

运行入口：`octop-browser` console script（`pyproject.toml:49-50`）、`python -m octop_browser`（`Makefile:110-112`）、`python -m octop_browser.mcp_server`（`Makefile:114-116`）。

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

```text
~/.octop-browser/                          # state_dir()，旧版 ~/.harness-browser 存在时复用
├── profiles/
│   ├── .octop-browser-profiles.json       # profile → CDP 端口分配表
│   └── <profile>/                         # Chrome user-data-dir（登录态）
│       ├── .octop-browser-target.json     # 粘性 page target id
│       └── ...                            # Chrome 自身管理的 cookies / storage
├── screenshots/
│   └── octop-<timestamp_ms>.png           # 截图产物（可被 --path 覆盖位置）
└── record-replay/                         # BROWSER_RECORD_REPLAY_DIR
    ├── daemon.sock                        # 录制守护进程 socket
    ├── daemon.pid                         # 录制守护进程 PID
    └── recordings/
        └── rec_<id>/
            ├── manifest.json              # 录制清单
            ├── events.jsonl               # 原始事件流
            ├── steps.json                 # 语义步骤
            ├── draft.skill.md             # 生成的 Skill 草稿
            ├── final.skill.md             # 可选正式 Skill
            ├── screenshots/               # 录制截图
            ├── snapshots/                 # 页面快照
            └── replay-reports/
                ├── replay_<ts>.json       # 回放报告
                └── failure_<stamp>_<step>/# 失败取证
```

权威定义位置：状态根目录 `state_dir`（`src/octop_browser/settings.py:78-92`）；profile 目录与端口表（`src/octop_browser/profile.py:169-174`, `:120-149`）；录制目录创建与子目录（`src/octop_browser/record/store.py:45-62`）；daemon socket/pid（`src/octop_browser/record/daemon.py:132-137`）。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与协议 | 调用模块 | 安全与超时约束 |
|---|---|---|---|
| 入向 CLI | 本地 shell argv | `src/octop_browser/cli.py:631-649` | 无网络监听 |
| 入向 MCP | stdio 默认；`MCP_PORT` 时 SSE `0.0.0.0:<port>` | `src/octop_browser/mcp_server.py:482-530` | 无内建鉴权，须由宿主网络策略限制 |
| 本地子进程 | Chrome `Popen([chrome, ...flags, "about:blank"])` | `src/octop_browser/cdp/launcher.py:566-578` | 固定 argv、无 `shell=True`、`start_new_session=True`（macOS headed 例外） |
| 本地子进程 | 录制 daemon `python -m octop_browser.record.daemon` | `src/octop_browser/record/daemon.py:176-187` | `DEVNULL` 三流、`start_new_session=True` |
| 本地 IPC | Unix socket 单行 JSON | `src/octop_browser/record/daemon.py:114`, `:149-165` | 请求超时 5s |
| 出向 WebSocket | CDP 到 `localhost:<profile-port>` 或 `BROWSER_USE_CDP_WS_URL` | `src/octop_browser/cdp/client.py:67-70` | 帧上限 `cdp_max_message_size`，命令超时 `cdp_timeout` |
| 出向 HTTP | `/json`, `/json/version`, `/json/new` | `src/octop_browser/cdp/launcher.py:369`, `:677`, `:695` | 超时 1–5s，host 走配置不硬编码 |
| 出向网络 | Playwright CDN / npmmirror / 自定义源 | `src/octop_browser/playwright_download.py:46-80` | TTFB 竞速 4s，下载源走 `PLAYWRIGHT_DOWNLOAD_HOST` |
| 进程回收 | `Browser.close` → `pkill -9 -f "user-data-dir=..."` | `src/octop_browser/cdp/launcher.py:440-494`, `src/octop_browser/cdp/launch_prep.py:189-204` | 仅本地回环 host 允许；清 Singleton 锁 |

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 修改目录布局：同步 `state_dir`（`src/octop_browser/settings.py:78-92`）、`RecordingStore`（`src/octop_browser/record/store.py:14-62`）、[目录模型](../business/domain-models/index.md) 与 [配置手册](../contracts/configuration.md)。
- 修改发布流程：同步 `Makefile` 的 `publish`/`publish-test`、`.github/workflows/release.yml` 与 `CONTRIBUTING.md`；凭据一律走环境变量或 Actions secrets。
- 修改子进程参数：保持 argv 列表与 `shell=False`，避免命令注入；同步 `tests/unit/test_launcher.py`、`tests/unit/test_launch_prep.py`。
- 修改 SSE 监听：默认 `0.0.0.0` 属开放绑定，部署时必须配合网络策略；不要改为硬编码内网地址（仓库技术约束）。
