---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: []
symbols: []
upstream: [INDEX.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

本页界定 `.wally/docs/` 已核验的源码快照边界、仓库外不可见黑盒、静态分析局限与生成物可信度，防止 Agent 把弱命中当字面证据或脑补仓外实现；总入口见 [INDEX](../INDEX.md)，外部依赖清单见 [集成总览](../integrations/index.md)。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c68537` @ `96e1424a77e4b6d69ba1ec3ed10f0cfdf725702e`。
- **生成模式与覆盖目录**：`full`；已完整扫描 `src/octop_browser/`（含 `actions/`、`cdp/`、`dom/`、`record/`、`record/injected/`）、`tests/`、`pyproject.toml`、`Makefile`、`.github/workflows/`、`.wally/config.json` 与 `README.md`/`AGENTS.md`。
- **生成物可信度声明**：除显式标为 `origin: human` / `status: verified` 的人工精修页外，其余页面均为 `status: draft`、`origin: generated`。Agent 改动核心逻辑前必须按页内 `路径:行号` 回读源码字面核验。
- **外部权威页**：`apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/` 下的文件属 SOP 专用/外部权威文档，仅在 `INDEX.md` 中链接，不复制正文、不套用 codewiki 模板，也不计入 `.wiki-meta.json` 的 `pageOrder`。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓存在出向调用封装或子进程调用，其服务端内部实现不在本仓内；出向契约已按本仓代码记录，远端内部逻辑严禁猜测。

| 外部黑盒目标 | 本仓边界文件 | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| Chrome / Chromium 浏览器 | `src/octop_browser/cdp/client.py:75-116`, `src/octop_browser/cdp/launcher.py:497-615` | CDP 命令字与参数字典、事件订阅、启动标志、HTTP 目标发现 | 浏览器内部渲染、CDP 服务端实现、站点页面逻辑 |
| Chrome HTTP Debug Endpoint | `src/octop_browser/cdp/launcher.py:369`, `:677`, `:695` | `/json`、`/json/version`、`/json/new` 请求与返回解包 | Chrome 远端调试服务内部实现 |
| Playwright CLI 与 CDN | `src/octop_browser/install.py:178-183`, `src/octop_browser/playwright_download.py:46-80` | 子进程 argv、环境变量字典、下载源竞速、`InstallEvent` 字段 | Playwright 安装器内部、CDN 实际可用性与配额 |
| 系统包管理器 | `src/octop_browser/linux_deps.py:160-169`, `:182-206` | 命令前缀、包名表、sudo 策略 | 发行版仓库状态、权限策略 |
| 目标网站页面 | `src/octop_browser/record/injected/recorder.js:1-349`, `src/octop_browser/record/matcher.py:19-62` | 注入事件结构、目标描述字段、匹配打分 | 站点业务语义、登录态、验证码策略 |
| MCP 客户端宿主 | `src/octop_browser/mcp_server.py:482-530` | Tool Schema、stdio/SSE 传输、错误文本 | 客户端工具编排、鉴权与网络策略 |

## 3. 动态分发与运行期注入边界

| 动态机制位置 | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop_browser/tool_interface.py:180` | `getattr(sess, action)(**kwargs)` 动态分发，静态搜索无法直接看到调用边 | 新增动作必须同时登记 `_KNOWN_ACTIONS`、MCP `_ACTION_MAP` 与 CLI `_ACTION_ALIAS` |
| `src/octop_browser/record/injected/recorder.js:1-349` | 注入脚本以字符串形式随 `Page.addScriptToEvaluateOnNewDocument` 下发，含独立配置与事件结构 | 修改 JS 后需同步 Python 侧字段模型与脱敏规则 |
| `src/octop_browser/settings.py:128-180` | 配置字段用 `default_factory` 在实例化时读环境 | 单测必须重置单例或新建 `OctopSettings()` |
| `src/octop_browser/cdp/launcher.py:163-187` | Chrome 二进制路径来自环境变量、系统路径、PATH 与 Playwright 缓存四级探测 | 本机探测结果不在 Git 仓内；排障需结合运行宿主 |
| `src/octop_browser/record/daemon.py:132-137` | socket/pid 路径由 `BROWSER_RECORD_REPLAY_DIR` 决定 | 宿主机文件内容与残留 socket 不在 Git 仓内 |
| `src/octop_browser/mcp_server.py:491-499` | SSE 模式由 `MCP_PORT`/`MCP_HOST` 动态决定 | 未配置时为 stdio，不要假设存在监听端口 |

## 4. 主观边界与局限

- 本套文档基于**静态源码阅读**生成，未执行浏览器端到端验证；集成测试在无 Chrome 环境下会自动跳过（`tests/integration/conftest.py:5-11`）。
- token 数值（如 DOM 四级的 ~50/~200-500/~1k-3k）来自 `README.md:255-265` 的经验区间，不是来自运行时精确计量；`ActionMetrics.estimated_tokens` 是 `len(content)//4` 的估算而非真实 tokenizer 计数。
- 外部站点页面结构、登录态与风控策略随运行期变化，录制/回放的稳定性结论仅适用于录制时的页面状态。
- 未找到的字面实现一律如实写明；本仓不存在 HTTP REST 服务、数据库、数字错误码枚举或 `degraded` 字面量，相关页面已按真实形态记录而非套用模板占位。
