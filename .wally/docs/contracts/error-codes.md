---
kind: error-dict
scope: errors-and-exit-codes
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/scripts/create_task.py, .codebuddy/scripts/token_report.py, .claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .wally/versions/3f84e7245abcc75d/core/workflow.md]
symbols: [ValueError, SOP checkpoint failed, CONFIRM SOP, LockTimeout, permissionDecision deny, [ERROR], [SKIP], [OK], RuntimeError, exit 3]
upstream: [contracts/api-reference.md, business/wf-sop-task-lifecycle.md]
downstream: [operations/runbook-and-observability.md, architecture/sop-context-routing.md]
---

# 错误码与降级字面量字典

本仓错误面 = 两个脚本的 `ValueError` 字面消息 + 进程退出码 + 钩子降级输出 + 报告器前缀。全部消息 100% 从源码转录；无 HTTP 状态码（无服务面）、无下游翻译层（[Git CLI 契约](../integrations/downstream/git-cli.md) 的失败全部被就地吞掉降级）。

## 路由错误（sop_context.py · 全量）

| 字面消息（源码锚） | 触发条件 | 消费方表现 |
|---|---|---|
| `SOP context warning: <exc>` 包装 | 任何路由 OSError/ValueError/SubprocessError（`.wally/scripts/sop_context.py:410-411`） | CLI 打印后退出 1（`:413-415`）；钩子模式附加到输出尾部（`:444-445`） |
| `Cannot route SOP without an actual Git branch; resolve Git state first.` | 分支探测空（`:95`） | 同上 |
| `Multiple SOP tasks match branch <branch>; resolve ambiguity before changes.` | 同分支多任务（`:106-107`） | 同上 |
| `No SOP task for branch <branch>. ...`（长提示，含建任务指引） | 零命中（`:108-114`） | CLI 退出 1；钩子模式特判降级为 `No development task is bound. This is informational, not a blocker...`（`:440-441`） |
| `SOP path escapes repository: <path>` | `inside()` 封闭校验（`:76`） | 同上 |
| `Missing SOP file: <path>` | 工件缺失（`:83`） | 同上 |
| `invalid or missing Core export markers: <start>` | workflow 导出段损坏（`:32`） | 同上 |
| `empty Core export: <start>` | 导出段为空（`:35`） | 同上 |
| `Missing current phase section in task overview` / `Missing current phase file link in task overview` | overview 缺当前阶段（`:51,58`） | 同上 |
| `Historical task is missing its compat/v1 policy snapshot; do not use current rules.` | 旧任务无快照（`:120-121`） | 同上 |
| `Historical phase link escapes its task` | 旧任务链接越界（`:123-124`） | 同上 |
| `Invalid bound SOP Rules path; do not use the latest rules as a fallback.` | 绑定路径非法（`:132`） | 同上 |
| `Missing or invalid current phase in task overview.` | 阶段行非法（`:135-136`） | 同上 |
| `Current phase number and file link disagree; repair the overview before implementation` | 阶段号/文件不一致（`:141-142`） | 同上 |
| `rule file escapes rules directory` / `rules directory escapes allowed boundary` | 03 阶段规则目录越界（`:157-158,163`） | 同上 |
| `Invalid SOP confirmation state` / `Invalid pending SOP confirmation` | 确认账结构非法（`:299-307`） | 转为 `SOP user confirmation required: ... Confirmation state could not be verified: <exc>`（`:337-340`） |
| `SOP confirmation is unknown or stale; rerun the checkpoint and request a new confirmation. No authorization was recorded.` | 令牌失配（`:366`） | 作为 receipt 附加到钩子输出（`:443`） |
| `SOP checkpoint failed: <exc>` | main 未捕获异常（`:473`） | stderr + 退出 1 |

## 检查点与确认（状态前缀）

| 字面量（锚） | 语义 |
|---|---|
| `SOP checkpoint ready (prerequisites satisfied or exception explicitly confirmed). This is not evidence of execution or a passed test.`（`:418`） | 通过文案（防伪声明） |
| `SOP user confirmation required: <reason> ... CONFIRM SOP "<token>" ...`（`:341-345`） | 退出码 3 的等待确认文案 |
| `User confirmed this SOP exception. Retry the checkpoint/operation. Record missing evidence honestly; this is not a passed gate.`（`:365`） | 确认成功 receipt |

## 工厂错误（create_task.py · 全量 14 条）

`task name must be YYYY-MM-DD_title without path separators`（`:72`）、`supply the actual non-default task branch`（`:75`）、`finish pending project translations before creating a new task`（`:85`）、`upgrade SOP initialization before creating six-phase tasks`（`:87`）、`invalid SOP revision`（`:90`）、`missing bound SOP rule: <name>`（`:94`）、`task already exists: <name>`（`:97`）、`branch already belongs to task: <name>`（`:104`）、`missing bound overview template`（`:107`）、`task appeared while preparing: <name>`（`:158`）、`path escapes repository: <rel>`（`:80`）、`execution configuration escapes repository`（`:30`）、`broken execution configuration link`（`:32`）、`invalid execution configuration schema`（`:40`）、`invalid execution method/readiness/gaps: <phase>`（`:45-50`）、`ready execution method requires a command or guide: <phase>`（`:52`）。统一输出形态：`[ERROR] <msg>` + 退出 1（`:172-173`）。

## 采集与报告降级字面量

| 字面量（锚） | 级别 |
|---|---|
| `LockTimeout` 异常 → `skip merge: lock timeout <path>` / `skip claims: lock timeout`（`.claude/hooks/_token_common.py:539-540,599-600`） | 静默放弃（下事件重试） |
| `deadline: abort after <n>s`（`:128`） | SIGALRM 自杀前最后日志 |
| `skip: no .wally near cwd=` / `skip: token collect disabled on branch=` / `skip: no task for branch=` / `skip: transcript not found session=` / `skip: transcript glob: budget left=`（`.codebuddy/hooks/stop_token_collect.py:383-397,124-125`） | 采集跳过族 |
| `ignore untrusted transcript_path=<path>`（`:117`） | 信任根拒绝 |
| `fatal <Type>: <error>`（`:430`） | 采集器兜底（仍退出 0） |
| `invalid token store: <path>`（`.claude/hooks/_token_common.py:489`，strict 模式） | 台账损坏 |
| `[ERROR] Cannot find the .wally directory` / `[ERROR] Cannot find 00-overview.md for branch <b>`（`.codebuddy/scripts/token_report.py:446,454`） | 报告器失败退出 1 |
| `[SKIP] Token rollup is disabled for branch <b>`（`:450`） | main/release 分支退出 0 |
| `Codex backfill is incomplete; values include saved usage only.` / `... or timed out; ...`（`:411-413`） | 刷新降级注记 |
| `Usage ledger missing or unreadable; do not assume zero usage.`（`:469`） | 台账缺失注记 |
| `<path> missing Token marker` / `<path> Token marker is not unique`（`RuntimeError`，`:423,426`） | overview 标记损坏 |
| hook 兜底 `{}` + 退出 0（`.wally/scripts/sop_context.py:466-473`） | 工作流失败不扩大化 |

`degraded` 语义总则：钩子失败 ≠ 禁用工具（`:469-470` 注释）；采集跳过 ≠ 零用量（`.codebuddy/scripts/token_report.py:394,398` 健康注记）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 新增/改写 ValueError 文案 | 本字典、`[错误码→排障]` 决策树（[Runbook](../operations/runbook-and-observability.md)） | 触发对应分支比对字面 |
| 退出码语义变更 | `api-reference` 退出码表、`.wally/versions/3f84e7245abcc75d/core/workflow.md:45`（exit 3 协议）、客户端 hook 兜底 | 逐码走查 |
| 报告前缀（OK/SKIP/ERROR） | `gates` 消费语义（`.wally/versions/3f84e7245abcc75d/core/gates.md:35-38`） | 三种分支各跑一次 |

排障入口与诊断决策树见 [Runbook 与可观测性](../operations/runbook-and-observability.md)；产生这些错误的调用面见 [API 参考](api-reference.md) 与 [WF-1](../business/wf-sop-task-lifecycle.md)。
