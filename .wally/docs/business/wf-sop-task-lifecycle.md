---
kind: workflow
scope: WF-1
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/scripts/sop_context.py, .wally/core/entry.md, .wally/core/scope.md, .wally/versions/3f84e7245abcc75d/core/workflow.md, .wally/versions/3f84e7245abcc75d/core/gates.md, .wally/versions/3f84e7245abcc75d/plans-template/00-overview.md, .wally/versions/3f84e7245abcc75d/commit.md, .wally/review.md, .wally/config.json]
symbols: [create, route, checkpoint_issue, require_confirmation, accept_confirmation, method_configured, execution_config, 00-overview.md, execution.json, CONFIRM SOP]
upstream: [business/index.md, architecture/sop-context-routing.md, architecture/task-factory.md]
downstream: [business/domain-models/sop-task-artifacts.md, contracts/api-reference.md, contracts/error-codes.md, operations/runbook-and-observability.md]
---

# WF-1：SOP 六阶段开发任务生命周期

本仓唯一的代码级业务闭环：从「用户提出开发请求」到「授权提交」，全部状态推进以 `.wally/plans/<task>/00-overview.md` 为唯一事实源（`.wally/versions/3f84e7245abcc75d/core/workflow.md:53`）。咨询、只读分析与纯文档编辑不触发本流程（`.wally/core/scope.md:4`）。

## 状态机与推进条件

```mermaid
stateDiagram-v2
    s0: 未建任务（分支未绑定）
    s1: 任务已创建
    s2: "01 Clarify 完成"
    s3: "02 Plan 完成"
    s4: "03 Implement+UT+Docs"
    s5: "04 Deploy"
    s6: "05 IT"
    s7: "06 Review+Commit"
    s0 --> s1: create_task.py 建目录
    s1 --> s2: clarify skill 产出01
    s2 --> s3: 计划与测试设计
    s3 --> s4: checkpoint implement 通过
    s4 --> s5: --checkpoint deploy
    s5 --> s6: --checkpoint it
    s6 --> s7: 时间日志审计+报告
```

每个转换都有硬校验，全部失败路径的字面错误消息收录于 [错误码](../contracts/error-codes.md)。

## 阶段推进调用树（含守卫与短路出口）

```text
WF-1 主干（Agent 视角）
  ├─ [Phase 0 分类] .wally/core/scope.md:3-5 —— 咨询/只读/纯文档 => 直接处理，流程终止
  ├─ [Phase 0 路由] python3 .wally/scripts/sop_context.py
  │    -> .wally/scripts/sop_context.py:87 route()
  │    ├─ [0 命中] :108-114 提示先问用户是否开新分支（entry.md:9 终止本回合）
  │    └─ [1 命中] 返回 task/core/phase/documents
  ├─ [建任务] python3 .wally/scripts/create_task.py YYYY-MM-DD_title --branch <非默认分支>
  │    -> .wally/scripts/create_task.py:69 create()  # 校验链见组件页
  ├─ [01 Clarify] .agents/skills/clarify/SKILL.md:19-27 触发契约
  │    └─ 产物 .wally/plans/<task>/01-clarify.md（Discovery→Challenge→需求卡 :64-122）
  ├─ [02 Plan] workflow.md:24 —— 影响面/调用链/兼容性/UT-IT 设计
  ├─ [03 前置] python3 .wally/scripts/sop_context.py --checkpoint implement
  │    -> checkpoint_issue :260-274
  │    ├─ [01/02 未勾选或空模板] exit 3 + "CONFIRM SOP <token>" 等待用户逐字回复
  │    └─ 通过 => Red→Green→Refactor + 覆盖率 + 增量CR（gates.md:19-24）
  ├─ [04/05] 读 <task>/execution.json
  │    ├─ [双空且非 pending] 自动 SKIPPED（create_task.py:137-143 决策时刻行）
  │    ├─ [readiness pending] BLOCKED，向用户索取 gaps（config.json:15-20）
  │    └─ [已配置] 执行客户命令；失败阻断，不得伪装跳过（gates.md:27-31）
  ├─ [06] .wally/review.md:3-6 P0 合规闸 + 时间日志六行审计（gates.md:40-44）
  │    └─ token_report.py 汇总（gates.md:35-38）=> patch_overview 写回
  └─ [提交] .wally/versions/3f84e7245abcc75d/commit.md:1-7
       └─ 仅授权 git add/commit/push；准备≠交付（:4）
```

## 精确规则阈值与补偿回滚

- **阶段回退**：设计缺陷退回 02，代码/测试/文档缺陷退回 03，环境修复后重跑；重验受影响证据而非仅改复选框（`.wally/versions/3f84e7245abcc75d/core/workflow.md:56`）。
- **时间日志**：新任务 01–06 恰好六行；每完成阶段需起止到秒、时长、会话轮次（`.wally/versions/3f84e7245abcc75d/core/workflow.md:53-54`、模板 `.wally/versions/3f84e7245abcc75d/plans-template/00-overview.md:38-46`）；自动跳过的 Deploy/IT 记决策时刻而非执行时刻（`.wally/versions/3f84e7245abcc75d/core/gates.md:44`）。缺失证据只能用可辨识的会话证据回填，否则回炉重做（`.wally/versions/3f84e7245abcc75d/core/gates.md:43`）。
- **确认补偿**：`CONFIRM SOP` 只允许带缺口继续（`.wally/scripts/sop_context.py:365`），缺口与授权范围必须写入 overview 的 Cross-phase decisions 区（模板 `.wally/versions/3f84e7245abcc75d/plans-template/00-overview.md:55`）；SKIPPED 永不等价 PASSED（`.wally/versions/3f84e7245abcc75d/core/gates.md:31`）。
- **兼容回滚**：04 Deploy 要求基线保留与可执行回滚（`.wally/versions/3f84e7245abcc75d/core/workflow.md:27`）；缺陷 A/B 验证在 05 关闭（`.wally/versions/3f84e7245abcc75d/core/gates.md:30`）。

## 触发角色与不变量

| 角色 | 触点 |
|---|---|
| 用户 | 请求分类裁决（`.wally/core/scope.md:4`）、分支选择（`.wally/core/entry.md:9`）、`CONFIRM SOP` 逐字确认、Commit/Push 授权 |
| Agent | 运行 sop_context/create_task、填充阶段工件、如实记录 SKIPPED |
| IDE 钩子 | PreToolUse 编辑护栏、UserPromptSubmit 确认接收（`.wally/scripts/sop_context.py:426-429`） |
| 采集器 | Stop 事件增量写 token.json（06 的数据来源） |

全局不变量：任务绑定规则版本不可回退到 latest（`.wally/scripts/sop_context.py:131-132`）；单分支单任务（`.wally/scripts/create_task.py:98-104`）；历史任务走 `.wally/compat/v1` 快照（`.wally/core/entry.md:7`、`.wally/scripts/sop_context.py:116-129`）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 阶段数量/名称 | `.wally/scripts/create_task.py:57-58` steps==6 硬校验、plans-template 全套、`.wally/scripts/sop_context.py:22-23`（`FILENAMES`）、`.wally/versions/3f84e7245abcc75d/core/workflow.md:30-39` 依赖表、`.wally/versions/3f84e7245abcc75d/core/gates.md:42` 六行审计 | 新建任务后六文件齐全 |
| 确认协议文案 | `.wally/scripts/sop_context.py:341-345` 提示串、`.wally/versions/3f84e7245abcc75d/core/workflow.md:45` 协议描述、[错误码](../contracts/error-codes.md) | 走一遍 pending→CONFIRM→重跑 |
| `execution.json` 语义 | `.wally/scripts/create_task.py:114-146` 预判、`.wally/scripts/sop_context.py:276-284` 检查、[配置字典](../contracts/configuration.md) | 双空 config 建任务应生成 SKIPPED 行 |
| 00-overview 表结构 | `.wally/scripts/sop_context.py:19-21` 三正则、`.claude/hooks/_token_common.py:280`、`.codebuddy/scripts/token_report.py:100` 同名正则、[任务工件模型](../business/domain-models/sop-task-artifacts.md) | 改表头后三处正则对账 |

组件级实现细节见 [SOP 路由引擎](../architecture/sop-context-routing.md) 与 [任务工厂](../architecture/task-factory.md)；排障决策树见 [Runbook](../operations/runbook-and-observability.md)。
