---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [.claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codebuddy/scripts/token_report.py, .wally/scripts/sop_context.py, .wally/versions/3f84e7245abcc75d/core/gates.md, .wally/review.md]
symbols: [/tmp/wally_debug/stop_token_collect.log, render_health, collection status, checkpoint exit 3, [OK]/[SKIP]/[ERROR], log lines, decision tree]
upstream: [INDEX.md, architecture/token-collection-pipeline.md, contracts/error-codes.md]
downstream: [operations/dev-and-test.md, operations/boundary.md]
---

# Runbook 与可观测性：健康信号、日志与故障定位决策树

可观测面 = 单一调试日志（`/tmp/wally_debug/stop_token_collect.log`）+ 报告器健康注记 + 检查点退出码。无 metrics/tracing（零网络，见 [部署与运行时](deployment-and-runtime.md)）。

## 健康检查信号

| 信号 | 采集点（源码锚） | 判读 |
|---|---|---|
| 钩子存活 | 日志出现 `sync task=<name> source=<path> scanned=N added=N updated=N other-task=N total=N pending=N`（`.codebuddy/hooks/stop_token_collect.py:418-422`） | 采集管线健康的一条完整证据链 |
| 死线触发 | `deadline: abort after 2.5s`（`.claude/hooks/_token_common.py:128`） | 偶发可接受（下事件重试）；频发说明转录过大 |
| 锁竞争 | `skip merge: lock timeout <path>` / `skip claims: lock timeout`（`:539-540,599-600`） | 并发采集争用；数据无损 |
| 采集跳过族 | `skip: no .wally near cwd=`（`.codebuddy/hooks/stop_token_collect.py:383`）、`skip: token collect disabled on branch=`（`:388`）、`skip: no task for branch=`（`:392`）、`skip: transcript not found session=`（`:397`） | 依次定位：目录、分支黑名单、任务绑定、会话解析 |
| 信任拒绝 | `ignore untrusted transcript_path=<path>`（`:117`） | payload 指向非信任根（Bugbot 等），回退 session_id 定位 |
| 预算截断 | `find_task_dir: stop scan, budget left=`（`.claude/hooks/_token_common.py:269`）、`scan_ide/scan_cli: stop early`（`.codebuddy/hooks/stop_token_collect.py:258,346`） | 时间预算耗尽的软截断，非错误 |
| 报告健康注记 | `render_health`（`.codebuddy/scripts/token_report.py:368-399`）：`collected snapshot / partial data / missing log / legacy cumulative logs unsupported / waiting for persisted usage` 状态字典（`:380-381`） | 直接渲染进 overview Token 区块 |
| 用量非零断言 | `No usage records collected; this does not mean complete zero usage.`（`:398`）、`Usage ledger missing or unreadable; do not assume zero usage.`（`:469`） | 诚实规则：未采集 ≠ 零用量（`.wally/versions/3f84e7245abcc75d/core/gates.md:38` 同义转述） |

## 检查点诊断（退出码路由）

| 退出码/输出 | 含义 | 下一步 |
|---|---|---|
| `SOP checkpoint ready ...` 退出 0 | 前置证据齐全或例外已确认 | 放行进入阶段工作（非测试通过声明，`.wally/scripts/sop_context.py:418`） |
| `SOP user confirmation required: <reason> ... CONFIRM SOP "<token>"` 退出 3 | 01/02 未完成 / Deploy/IT 未配置 | 展示缺口；等用户逐字回复或补齐前置（协议 `.wally/versions/3f84e7245abcc75d/core/workflow.md:45`：不得代发、不得循环重试） |
| `SOP context warning: ...` 退出 1 | 路由失败（分支/任务/规则版本问题） | 按 [错误码字典](../contracts/error-codes.md) 路由表定位字面消息 |

## 故障定位决策树（确定性）

```text
症状: token 报告为空 / [ERROR] Cannot find 00-overview.md
  ├─ Q1 分支? git branch --show-current
  │    ├─ main/master/release* -> 预期停用（token_report.py:449-451 [SKIP]）
  │    └─ 任务分支 -> Q2
  ├─ Q2 有任务目录? ls .wally/plans/
  │    ├─ 无 -> 未建任务（create_task.py）
  │    └─ 有 -> Q3 overview Branch 字段与分支一致?
  │           ├─ 否 -> 修正 Meta 表（路由正则 :19 匹配失败）
  │           └─ 是 -> Q4
  ├─ Q4 token.json 存在且可解析?
  │    ├─ 否 -> warning "Usage ledger missing"（:469）,检查 /tmp/wally_debug 日志
  │    └─ 是 -> Q5 日志有 skip: 行?
  │           ├─ transcript not found -> 检查会话信任根/环境变量（配置字典）
  │           ├─ lock timeout -> 并发争用,重跑报告即可
  │           └─ sync 行正常 -> 采集健康,问题在报告参数（--branch/--overview）
症状: 钩子无输出/疑似挂死
  ├─ 查 /tmp/wally_debug/stop_token_collect.log 最后行
  │    ├─ deadline 行 -> 转录过大,属软失败
  │    └─ 无任何行 -> 钩子未触发:核对 settings 接线（多客户端分发页）
症状: 确认卡死在 pending
  ├─ 用户回复未逐字匹配 CONFIRM SOP <token>（大小写不敏感但须完整 :352-354）
  ├─ scope 变化（分支/阶段/证据指纹 :360-362）-> 重跑 checkpoint 取新 token
  └─ 状态文件损坏 -> ValueError + 阻断提示（:337-340）,人工核对 JSON
```

## 审计与提交前检查清单

来自 `.wally/versions/3f84e7245abcc75d/core/gates.md:35-48` 与 `.wally/review.md:3-6`：Commit 前主动运行 `python3 .codebuddy/scripts/token_report.py` 并检视结果（不重用旧报告、不手写用量）；时间日志六行审计（`:40-44`）；overview 的 Token 区块与采集健康注记一并纳入 Review 证据。`.wally/scripts/sop_context.py:418` 与 `.codebuddy/scripts/token_report.py:394,398` 的「非通过声明」文案是防伪审计锚点。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 日志行格式 | 本页信号表、决策树 Q5、四份采集器拷贝 | 触发 Stop 后 diff 日志 |
| 健康状态字典 `:380-381` | `render_health:368-399` 消费方 | 伪造 partial 状态跑报告 |
| 退出码 3 语义 | `.wally/versions/3f84e7245abcc75d/core/workflow.md:45` 协议、[错误码](../contracts/error-codes.md)、[API 参考](../contracts/api-reference.md) | 走一遍 pending→确认→重跑 |

验证命令清单见 [研发与测试](dev-and-test.md)；信号来源的组件机制见 [Token 采集管线](../architecture/token-collection-pipeline.md)。
