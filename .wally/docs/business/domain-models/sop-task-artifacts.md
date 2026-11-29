---
kind: domain-model
scope: sop-task-artifacts
status: draft
origin: generated
source_paths: [.wally/versions/3f84e7245abcc75d/plans-template/00-overview.md, .wally/scripts/create_task.py, .wally/config.json, .wally/profiles/project.md]
symbols: [00-overview.md, 01-clarify.md, execution.json, Meta, Progress, Current phase, Time log, TOKEN_USAGE, execution status]
upstream: [business/index.md, architecture/task-factory.md]
downstream: [business/wf-sop-task-lifecycle.md, contracts/configuration.md, contracts/error-codes.md]
---

# 领域模型：SOP 任务工件

文件型持久化实体（无数据库）：一个任务 = 一个目录，结构由 `.wally/versions/3f84e7245abcc75d/plans-template/` 模板决定，字段由 `create_task.py` 注入。读取方为路由引擎三正则与 token 报告器。

## 实体结构（ER）

```mermaid
erDiagram
    TASK_DIR ||--|| OVERVIEW : "00-overview.md"
    TASK_DIR ||--|| EXECUTION : "execution.json"
    TASK_DIR ||--|{ PHASE : "01..06 工件"
    TASK_DIR ||--o| TOKENJSON : "token.json"
    OVERVIEW ||--|| META : "分支绑定"
    OVERVIEW ||--|| PROGRESS : "阶段复选"
    OVERVIEW ||--|| TIMELOG : "六行审计"
    OVERVIEW ||--|| TOKENAREA : "标记区块"
    EXECUTION ||--|| DEPLOY : "deploy 方法"
    EXECUTION ||--|| IT : "it 方法"
```

## 00-overview.md 字段字典（写入方与读取方归属）

| 区块（模板锚） | 关键字段 | Writer | Reader |
|---|---|---|---|
| Meta 表（`.wally/versions/3f84e7245abcc75d/plans-template/00-overview.md:5-21`） | `Branch`（`:7`，被 `.wally/scripts/sop_context.py:19` 正则解析）、`SOP Rules`（`:9`，`.wally/scripts/sop_context.py:20`）、`SOP Version`、`Project Profile`（`:10`）、`Task Type`、`Status`、`Created`、`Authorization and stop boundaries`（`:19`） | `.wally/scripts/create_task.py:111-113` 注入分支与日期 | 路由引擎 `route`、采集器 `find_task_dir`（`.claude/hooks/_token_common.py:280` 同款正则）、报告器 `find_overview`（`.codebuddy/scripts/token_report.py:100`） |
| Progress（`:23-30`） | 六个 `- [ ] 0N.` 复选项 | Agent 阶段推进勾选；`.wally/scripts/create_task.py:139-140` 预勾 SKIPPED | `checkpoint_issue`（`.wally/scripts/sop_context.py:269`） 检查 01/02 完成度 |
| Current phase（`:32-36`） | `Phase: 0N.` + `File: [0N-xxx.md](./...)` 链接 | Agent 更新 | `PHASE` 正则（`.wally/scripts/sop_context.py:21`）+ `phase_link`（`:55-59`）+ 一致性校验（`:139-142`） |
| Time log（`:38-46`） | 六行 Start/End/Duration/Rounds/Notes | Agent 按阶段填写；SKIPPED 行由 `.wally/scripts/create_task.py:141-143` 预写 | `.wally/versions/3f84e7245abcc75d/core/gates.md:40-44` 审计；`.wally/scripts/sop_context.py:186-188` compact 路由时截断（防无限增长） |
| Token report（`:49-53`） | `<!-- TOKEN_USAGE_START/END -->` 标记 | `.codebuddy/scripts/token_report.py:417-427` 整块替换 | 06 Review 人工与 gates 核对 |
| Cross-phase decisions / Risks（`:55` 以后） | 决策、授权、未验证边界 | Agent | Review 复核 |

## execution.json 执行配置字段字典

来源即 `.wally/config.json` 快照（`.wally/scripts/create_task.py:114-115`），schema 由 `execution_config`（`.wally/scripts/create_task.py:26-53`）强校验：

| 字段 | 类型约束 | 语义 |
|---|---|---|
| `schema` | 恒 `1`（`:40`） | 配置版本 |
| `deploy.command/guide/verify/rollback` | str | 客户执行方法四元组 |
| `it.command/guide/success_criteria` | str | IT 三元组 |
| `readiness` | `None|pending|ready`（`:46-47`） | `pending`=信息不足 BLOCKED；`ready` 必须至少有 command/guide（`:51-52`） |
| `gaps` | list[str]（`:48-50`） | 缺口清单，向用户索取 |

04/05 工件顶部由工厂追加「执行状态」注解：Status（BLOCKED/PENDING/SKIPPED）+ Reason + 配置快照指针（`.wally/scripts/create_task.py:117-146`），语言随 `.wally/install-state.json:26`（本仓 `en`）。

## 一致性不变量

- **分支唯一性**：`Branch` 字段全局唯一（`.wally/scripts/create_task.py:98-104` 拒绝重复绑定；`.wally/scripts/sop_context.py:106-107` 拒绝多任务同分支）。
- **阶段-文件一致性**：Current phase 数字必须与链接文件名前缀一致（`.wally/scripts/sop_context.py:139-142`）。
- **历史任务只读快照**：无 `SOP Rules` 行的任务走 `.wally/compat/v1`（`.wally/scripts/sop_context.py:116-129`），禁止用当前规则解释旧工件。
- 任务目录外的读写一律被 `inside()`（`.wally/scripts/sop_context.py:71-77`）路径封闭校验拦截。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| Meta 表字段增删 | 三份正则消费方（`.wally/scripts/sop_context.py:19-21`、`.claude/hooks/_token_common.py:280`、`.codebuddy/scripts/token_report.py:100`）+ `install-state.json` 模板指纹 | 建任务后三家解析器全绿 |
| Time log 列扩展 | `.wally/scripts/sop_context.py:186-188` 截断点、`.wally/versions/3f84e7245abcc75d/core/gates.md:40-44` 审计文案 | 超长 overview 走 compact 路由 |
| execution.json 字段 | `.wally/scripts/create_task.py:26-53` 校验、`.wally/scripts/sop_context.py:276-284` 消费、[配置字典](../../contracts/configuration.md) | 非法 schema 建任务必拒绝 |

实体的创建过程见 [任务工厂](../../architecture/task-factory.md)；围绕它的六阶段流转见 [WF-1](../../business/wf-sop-task-lifecycle.md)；同目录的 token.json 实体见 [Token 存储与账本](token-store-and-ledgers.md)。
