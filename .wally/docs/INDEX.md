# octop-browser · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。本次生成未发现此类页面。基准提交：`chore/wally-init-20261129-c68537` @ `96e1424a77e4b6d69ba1ec3ed10f0cfdf725702e`，模式 `FULL`。

本仓是发布到 PyPI 的轻量浏览器自动化库：CLI / MCP / Python SDK 三条入向统一经 `browser_tool` 分发，以手写 CDP WebSocket 帧驱动 Chromium，返回统一 `ToolResult`；附带录制守护进程、语义回放与一次性 Chromium 安装器。无 HTTP REST 服务、无数据库、无前端构建步骤。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **新增/修改浏览器动作或 MCP Tool** | [入向接口参考](contracts/api-reference.md) → [MCP 接入组件](architecture/mcp-api-service.md) → [CDP 出向契约](integrations/downstream/chrome-cdp.md) |
| **上游加字段透传/组装给下游** | [参数组装与字段映射](integrations/topology-and-mapping.md) → [CDP 出向契约](integrations/downstream/chrome-cdp.md) → [入向接口参考](contracts/api-reference.md) |
| **对接新下游或修改返回解析** | [集成总览](integrations/index.md) → 对应 `integrations/downstream/` 契约页 → [错误码字典](contracts/error-codes.md) |
| **修改录制规则 / 状态流转 / 脱敏** | [业务总表](business/index.md) → [录制流程](business/wf-record.md) → [录制制品模型](business/domain-models/recording-artifacts.md) |
| **修复回放找不到元素 / 验证失败** | [回放流程](business/wf-replay.md) → [排障 Runbook](operations/runbook-and-observability.md) → [错误码字典](contracts/error-codes.md) |
| **修改环境变量 / 启动模式 / profile 端口** | [配置手册](contracts/configuration.md) → [Profile 与存储底座](architecture/profile-and-storage.md) → [会话持久化流程](business/wf-profile-persistence.md) |
| **安装引导、CDN 或系统依赖失败** | [安装流程](business/wf-install-browser.md) → [安装器契约](integrations/downstream/playwright-installer.md) → [部署与运行时](operations/deployment-and-runtime.md) |
| **定位报错 / 异常 / 降级原因** | [错误码字典](contracts/error-codes.md) → [调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop_browser/cli.py` | UI & CLI | [cli 组件](architecture/cli.md) | [CLI 契约](contracts/api/cli.md) |
| `src/octop_browser/mcp_server.py` | API Service（MCP） | [MCP 组件](architecture/mcp-api-service.md) | [MCP 契约](contracts/api/mcp.md) |
| `src/octop_browser/tool_interface.py` | 无状态分发层 | [会话引擎](architecture/browser-session-engine.md) | [WF-01](business/wf-browser-action.md) |
| `src/octop_browser/session.py` | Core Engine | [会话引擎](architecture/browser-session-engine.md) | [工具返回模型](business/domain-models/tool-result.md) |
| `src/octop_browser/actions/`, `src/octop_browser/dom/` | DOM 与动作引擎 | [DOM 与动作](architecture/dom-and-actions.md) | [CDP 契约](integrations/downstream/chrome-cdp.md) |
| `src/octop_browser/cdp/client.py` | 传输底座 | [CDP 传输](architecture/cdp-transport.md) | [chrome-cdp](integrations/downstream/chrome-cdp.md) |
| `src/octop_browser/cdp/launcher.py`, `launch_prep.py` | 进程管理与自愈 | [CDP 传输](architecture/cdp-transport.md) | [chrome-debug-http](integrations/downstream/chrome-debug-http.md) |
| `src/octop_browser/profile.py`, `settings.py`, `mode.py` | 配置与本地状态 | [Profile 与存储](architecture/profile-and-storage.md) | [配置手册](contracts/configuration.md) |
| `src/octop_browser/models.py`, `record/models.py` | 领域模型 | [模型总览](business/domain-models/index.md) | [工具返回](business/domain-models/tool-result.md), [录制制品](business/domain-models/recording-artifacts.md) |
| `src/octop_browser/record/recorder.py`, `daemon.py` | Async Worker | [录制回放子系统](architecture/record-replay-subsystem.md) | [WF-02](business/wf-record.md), [IPC 契约](integrations/downstream/record-daemon-ipc.md) |
| `src/octop_browser/record/semantic.py`, `matcher.py`, `replay.py` | 回放引擎 | [录制回放子系统](architecture/record-replay-subsystem.md) | [WF-03](business/wf-replay.md) |
| `src/octop_browser/record/store.py`, `skill_generator.py` | 制品存储 | [录制制品模型](business/domain-models/recording-artifacts.md) | [WF-02](business/wf-record.md) |
| `src/octop_browser/install.py`, `linux_deps.py`, `playwright_download.py` | 一次性引导 Worker | [安装器组件](architecture/chromium-installer.md) | [WF-04](business/wf-install-browser.md) |
| `src/octop_browser/hooks.py`, `idle.py` | 横切机制 | [会话引擎](architecture/browser-session-engine.md) | [高危雷区](operations/pitfalls-and-adr.md) |
| `tests/`, `pyproject.toml`, `Makefile`, `.github/workflows/` | 验证与发布 | [构建与单测映射](operations/dev-and-test.md) | [部署与运行时](operations/deployment-and-runtime.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型 | 核心源码路径 | 核心入口符号 | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `cli` | UI & CLI | `src/octop_browser/cli.py` | `main` (`src/octop_browser/cli.py:631`) | 用户 shell | `tool_interface` | [查看](architecture/cli.md) |
| `mcp-api-service` | API Service | `src/octop_browser/mcp_server.py` | `call_tool` (`src/octop_browser/mcp_server.py:392`) | MCP 客户端 | `tool_interface`, 录制/回放 | [查看](architecture/mcp-api-service.md) |
| `browser-session-engine` | Core Engine | `session.py`, `tool_interface.py`, `hooks.py`, `idle.py` | `browser_tool` (`src/octop_browser/tool_interface.py:91`) | CLI/MCP/SDK | CDP 底座、动作引擎 | [查看](architecture/browser-session-engine.md) |
| `dom-and-actions` | Core Engine | `src/octop_browser/dom/`, `actions/` | `DOMBuilder.build` (`src/octop_browser/dom/builder.py:160`) | 会话引擎 | CDP 底座 | [查看](architecture/dom-and-actions.md) |
| `cdp-transport` | Data & Adapter | `src/octop_browser/cdp/` | `CDPClient.send` (`src/octop_browser/cdp/client.py:75`) | 会话引擎、录制 | Chrome CDP | [查看](architecture/cdp-transport.md) |
| `profile-and-storage` | Data & Adapter | `profile.py`, `settings.py`, `mode.py` | `ProfileManager.get_or_create` (`src/octop_browser/profile.py:165`) | 全仓 | 磁盘状态 | [查看](architecture/profile-and-storage.md) |
| `record-replay-subsystem` | Async/Cron Worker | `src/octop_browser/record/` | `RecordDaemon.dispatch` (`src/octop_browser/record/daemon.py:39`) | CLI/MCP | socket、磁盘制品 | [查看](architecture/record-replay-subsystem.md) |
| `chromium-installer` | Async Worker | `install.py`, `linux_deps.py`, `playwright_download.py` | `ensure_chromium` (`src/octop_browser/install.py:280`) | CLI/MCP | 子进程与包管理器 | [查看](architecture/chromium-installer.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [CDP](integrations/downstream/chrome-cdp.md) · [Chrome HTTP](integrations/downstream/chrome-debug-http.md) · [安装器](integrations/downstream/playwright-installer.md) · [录制 IPC](integrations/downstream/record-daemon-ipc.md) · [入向接口](contracts/api-reference.md) · [CLI](contracts/api/cli.md) · [MCP](contracts/api/mcp.md) · [Python SDK](contracts/api/python-sdk.md) · [错误码](contracts/error-codes.md) · [配置](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [WF-01](business/wf-browser-action.md) · [WF-02](business/wf-record.md) · [WF-03](business/wf-replay.md) · [WF-04](business/wf-install-browser.md) · [WF-05](business/wf-profile-persistence.md) · [模型总览](business/domain-models/index.md) · [工具返回模型](business/domain-models/tool-result.md) · [录制制品模型](business/domain-models/recording-artifacts.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与 ADR](operations/pitfalls-and-adr.md) · [认知边界](operations/boundary.md)
- **SOP 专用 / 外部权威页（仅链接，不改写、不计入 codewiki 管理页）**：[apis/index.md](apis/index.md) · [apis/_template.md](apis/_template.md) · [sqls/README.md](sqls/README.md) · [unittest/unittest.md](unittest/unittest.md) · [integration_test/integration_test.md](integration_test/integration_test.md) · [devops/env.md](devops/env.md) · [devops/test-env-deploy.md](devops/test-env-deploy.md)
