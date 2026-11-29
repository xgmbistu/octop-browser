---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [src/octop_browser/record/replay.py, src/octop_browser/record/matcher.py, src/octop_browser/record/url_filter.py, src/octop_browser/record/store.py, src/octop_browser/tool_interface.py]
symbols: [ReplayRunner.run, match_target, is_transient_auth_or_risk_url, _run_verification, _capture_failure_artifacts, _fallback_dom_action]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/recording-artifacts.md, integrations/downstream/chrome-cdp.md]
---

# WF-03 · 录制工作流回放闭环

回放不重放坐标或 ref，而是按 `steps.json` 的语义步骤重新定位元素并调用浏览器动作；失败即写取证目录，成功后写 `replay_*.json` 报告。整条链路以 `browser_tool` 为唯一执行出口，因而复用会话路由与断线重连能力。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Command: replay run <id> --input k=v -> src/octop_browser/cli.py:610 _run_replay()
  └─ src/octop_browser/record/replay.py:25 ReplayRunner.run(recording_id, profile, inputs)
       ├─ src/octop_browser/record/store.py:111 read_steps() -> StepsDocument
       ├─ [guard] src/octop_browser/record/replay.py:45 steps 为空 -> RuntimeError("Recording has no replayable steps")
       ├─ [loop: 每个 SemanticStep] src/octop_browser/record/replay.py:47
       │    ├─ open       -> src/octop_browser/record/replay.py:53 _resolve_url -> browser_tool("navigate")
       │    ├─ new_tab    -> src/octop_browser/record/replay.py:66 browser_tool("new_tab", force_new=True) -> target_map
       │    ├─ click/fill/select/set_checked
       │    │    ├─ [if target_map 命中] src/octop_browser/record/replay.py:307 _switch_for_step_target -> browser_tool("switch_tab")
       │    │    ├─ src/octop_browser/record/replay.py:112 browser_tool("dom_tree", level="structured")
       │    │    ├─ src/octop_browser/record/matcher.py:19 match_target(target, dom_content) -> (ref, matchedBy)
       │    │    ├─ [ref 命中] browser_tool("click"|"fill"|"select"|"eval_js")
       │    │    ├─ [ref 未命中] src/octop_browser/record/replay.py:469 _fallback_dom_action -> selector/xpath JS 或 bbox 坐标
       │    │    └─ [if step.expect.urlContains] src/octop_browser/record/replay.py:189 browser_tool("wait")
       │    ├─ press      -> browser_tool("press")
       │    ├─ navigate   -> src/octop_browser/record/replay.py:208 [guard] is_transient_auth_or_risk_url -> skipped
       │    ├─ scroll_to  -> browser_tool("eval_js", expression="window.scrollTo(...)")
       │    └─ 其他 kind -> status="skipped"
       ├─ [失败短路] src/octop_browser/record/replay.py:272/279 -> _capture_failure_artifacts + status="failed" + break
       ├─ [guard] src/octop_browser/record/replay.py:282 无可执行步骤 -> RuntimeError("Recording has no executable steps")
       ├─ [verification] src/octop_browser/record/replay.py:329 _run_verification -> wait/eval_js 断言
       └─ src/octop_browser/record/replay.py:647 _write_report() -> replay-reports/replay_<ts>.json
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 回放准入 | `ReplayRunner.run` (`src/octop_browser/record/replay.py:45`) | `not steps_doc.steps` | 抛错并写失败报告 | 产物仅报告 |
| 风险 URL 跳过 | `is_transient_auth_or_risk_url` (`src/octop_browser/record/url_filter.py:11-41`) | 命中 `passport.weibo.com/visitor/*`、微博 `/newlogin` 带 query、百度 `wappass.baidu.com/captcha/*`、小红书 `/website-login/error` 四类之一 | 步骤标 `skipped`，`reason="transient_auth_or_risk_redirect"` | 不导航 |
| 可回放 URL 过滤 | `is_replayable_page_url` (`src/octop_browser/record/url_filter.py:44-53`) | URL 为 `about:blank`/`chrome://newtab` 或以 `chrome://`/`devtools://` 开头 | 语义化阶段不生成 `new_tab`/`navigate` 步骤 | 影响 WF-02 产物 |
| 目标匹配打分 | `match_target` (`src/octop_browser/record/matcher.py:19-62`) | selector 交集 `+80`、id 相等 `+70`、nameAttr `+60`、name 相等 `+50`、role `+25`、部分 name `+20`；总分 `>= 45` 才算命中 | 返回最高分元素的 `ref` 与 `matchedBy` 原因串 | 无写盘 |
| 匹配兜底顺序 | `_fallback_dom_action` (`src/octop_browser/record/replay.py:469-497`) | 先 `selectorCandidates`/`xpath`，再 `click` 且 `bbox` 有效 | JS 注入或坐标点击；都失败则标 `matchedBy="not-found"` | 失败时写取证目录 |
| 变量注入 | `_resolve_value` (`src/octop_browser/record/replay.py:566-570`) | 值形如 `{{key}}` 时从 `inputs` 取，缺失返回空串 | 密码等敏感值由 `--input sensitive_value=...` 在回放时注入 | 不写回 steps |
| 搜索词改写 | `_replace_known_search_query` (`src/octop_browser/record/replay.py:619-645`) | host 含 `baidu.` 用 `wd`，含 `google.`/`bing.` 用 `q`，且原 query 含该键 | 用 `quote_plus(query)` 替换对应参数 | 仅影响本次 URL |
| 验证类型 | `_run_verification` (`src/octop_browser/record/replay.py:329-423`) | 支持 `url_contains`/`text_contains`/`selector_exists`/`title_contains`/`element_text_contains`/`input_value_equals` | 不支持的 type 标 `skipped`；任一失败立即终止 | 报告 `verification[]` 增项 |
| 终止判定 | `ReplayRunner.run` (`src/octop_browser/record/replay.py:282-290`) | 无 `status != skipped` 的步骤视为失败；验证失败置 `status="failed"` | 全部通过才 `passed` | `report["status"]` 落盘 |

## 3. 状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> running: run() 初始化 report
    running --> failed: 步骤失败 / 验证失败 / 异常
    running --> passed: 有可执行步骤且验证全过
    failed --> [*]: 写 replay_*.json + reportPath
    passed --> [*]: 写 replay_*.json + reportPath
```

- **不变量**：报告字典在入口即初始化固定键 `recordingId/startedAt/status/inputs/stepsLoaded/steps/verification`（`src/octop_browser/record/replay.py:35-43`）；无论成功失败都必须写报告并把 `reportPath` 加回返回值（`:296-298`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 目标标签焦点漂移 | `_switch_for_step_target` (`src/octop_browser/record/replay.py:321-327`) | 即使 `target_id` 看似当前也强制 `switch_tab`，保证多标签回放确定性 |
| 切换标签失败 | `src/octop_browser/record/replay.py:94-108` | 立即写失败取证并 break |
| DOM 快照失败 | `src/octop_browser/record/replay.py:115-116` | `RuntimeError(dom.error or "Could not get DOM snapshot")` |
| 元素找不到 | `src/octop_browser/record/replay.py:154-180` | 失败取证目录含 `reason.txt`、`dom_snapshot.json`、`screenshot.png` 或 `screenshot_error.txt` |
| 截图取证失败 | `src/octop_browser/record/replay.py:461-466` | 写 `screenshot_error.txt`，不中断报告落盘 |
| 顶层异常 | `src/octop_browser/record/replay.py:292-295` | 置 `status="failed"`、`error=str(exc)`、`endedAt`，仍写报告 |
| 报告文件名冲突 | `_write_report` (`src/octop_browser/record/replay.py:651-653`) | 用秒级时间戳 `replay_<YYYYmmdd_HHMMSS>.json`，同一秒内重复回放会覆盖 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增步骤 kind：在 `SemanticStep.kind` 产物侧（`src/octop_browser/record/semantic.py:396-593`）与 `ReplayRunner.run` 分支（`src/octop_browser/record/replay.py:47-271`）同时登记，并在 `SkillGenerator._workflow_md`（`src/octop_browser/record/skill_generator.py:113-174`）补文案。
2. 修改匹配打分阈值 `45`（`src/octop_browser/record/matcher.py:60`）：需同步回归 `tests/unit/test_record_replay_semantic.py` 与多标签回放场景。
3. 修改验证类型：同步 [语义步骤模型](domain-models/recording-artifacts.md) 的 `verification[]` 说明、CLI `--input` 文档与 `browser_tool` 分发（`src/octop_browser/tool_interface.py:91`）。
4. 必跑回归：`uv run pytest tests/unit/test_record_replay_replay_runner.py tests/unit/test_record_replay_semantic.py tests/integration/test_record_replay_e2e.py -q`（集成用例在无 Chrome 时自动跳过，见 [构建与单测映射](../operations/dev-and-test.md)）。
