---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [readme.md, AGENTS.md, .wally/core/scope.md, git-basic.md, git-branch.md, git-lfs.md, git-remote.md, git-submodule.md, .wally/versions/3f84e7245abcc75d/core/workflow.md, .wally/versions/3f84e7245abcc75d/core/gates.md]
symbols: [trigger roles, business domains, WF master table, global invariants]
upstream: [INDEX.md]
downstream: [business/index.md, overview/glossary.md, overview/system-architecture.md]
---

# 业务架构：触发角色、业务域与全局不变量

## 触发角色矩阵

| 角色 | 进入本仓的诉求 | 首跳文档 |
|---|---|---|
| git 学习者 | 查 tips、练 git 操作（`readme.md:1-3`） | [WF-2..WF-6](../business/index.md) |
| AI Coding Agent | 分类请求、路由 SOP 任务、采集 token | [API 参考](../contracts/api-reference.md) → [WF-1](../business/wf-sop-task-lifecycle.md) |
| IDE 宿主 | 钩子事件拉起采集与护栏 | [多客户端分发](../architecture/multi-client-distribution.md) |
| 用户（开发者本人） | 授权确认、Commit/Push、填补执行缺口 | [错误码](../contracts/error-codes.md) 的确认协议节 |

## 业务域划分

| 业务域 | 内容 | 核心流程 | 价值 |
|---|---|---|---|
| Git 学习内容域 | 5 份 `git-*.md`（本地基础/分支协作/LFS/子模块/远程迁移）+ 配图 | WF-2..WF-6 | 仓库名义产品：可检索的 git 实践知识 |
| SOP 治理域 | 六阶段任务生命周期 + 质量门禁 + 确认协议 | WF-1 | 把「Agent 开发」变成有证据链的交付过程 |
| Token 计量域 | 四客户端采集 → 台账 → 回合汇总 → Commit 报告 | [WF-1](../business/wf-sop-task-lifecycle.md) 第 06 阶段 | 用量可审计（`.wally/versions/3f84e7245abcc75d/core/gates.md:35-48`） |

## WF-* 总表（跨域索引）

| ID | 域 | 一句话流程 | 详情 |
|---|---|---|---|
| WF-1 | SOP 治理 | 建任务 → 六阶段推进（检查点+确认） → 审计 → 授权提交 | [wf-sop-task-lifecycle.md](../business/wf-sop-task-lifecycle.md) |
| WF-2 | 学习内容 | init/add/commit → status/diff → 回退/撤销/删除 → 首推远程 | [wf-local-repo-basics.md](../business/wf-local-repo-basics.md) |
| WF-3 | 学习内容 | push 被拒 → pull → set-upstream → 解冲突 → 再 push | [wf-branch-collaboration.md](../business/wf-branch-collaboration.md) |
| WF-4 | 学习内容 | track（`.gitattributes` 必须入库）→ clone → delete/untrack/skip | [wf-lfs-large-files.md](../business/wf-lfs-large-files.md) |
| WF-5 | 学习内容 | submodule add → init/update → sync → 五步删除 | [wf-submodule-management.md](../business/wf-submodule-management.md) |
| WF-6 | 学习内容 | remote remove → `-v` 核对 → re-add 新服务器 | [wf-remote-migration.md](../business/wf-remote-migration.md) |

## 全局不变量

1. **请求三分法**（`.wally/core/scope.md:3-5`）：开发走 SOP；咨询/只读/纯文档直接处理——本知识库的生成本身即「纯文档编辑」类。
2. **证据链完整**：SKIPPED ≠ PASSED；未采集 ≠ 零用量；确认 ≠ 通过（三处字面锚见 [系统架构](system-architecture.md) 诚实性切面）。
3. **规则不可回退**：任务永远按创建时 revision 解释（`.wally/versions/3f84e7245abcc75d/core/workflow.md:14` "Never overwrite an existing task using templates from another version"）。
4. **破坏性命令须授权**：教学文档中的 `reset --hard` 等与真实 Commit/Push 同受 `AGENTS.md:52-56` 约束。
5. **时间即证据**：六行时间日志审计，缺证据回炉重做（`.wally/versions/3f84e7245abcc75d/core/gates.md:40-44`）。

## 术语 ↔ 代码符号映射

需求词到符号的完整映射表见 [术语表](glossary.md)；分层实现见 [系统架构](system-architecture.md)；流程详情与交叉索引见 [业务流程总表](../business/index.md)。
