---
kind: panorama
scope: business-index
status: draft
origin: generated
source_paths: [git-basic.md, git-branch.md, git-lfs.md, git-remote.md, git-submodule.md, .wally/versions/3f84e7245abcc75d/core/workflow.md, .wally/versions/3f84e7245abcc75d/core/gates.md, readme.md]
symbols: [WF-1, WF-2, WF-3, WF-4, WF-5, WF-6, domain models]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/wf-sop-task-lifecycle.md, business/wf-local-repo-basics.md, business/wf-branch-collaboration.md, business/wf-lfs-large-files.md, business/wf-submodule-management.md, business/wf-remote-migration.md, business/domain-models/index.md]
---

# 业务流程总表：WF-* 交叉索引

本仓业务域分两块：SOP 治理域（代码驱动，WF-1）与 Git 学习内容域（文档驱动，WF-2..WF-6）。全量 6 条工作流如下，无未编号流程。

## WF-* 总表

| ID | 流程 | 触发角色 | 主证据源（源码锚） | 流程页 |
|---|---|---|---|---|
| WF-1 | SOP 六阶段开发任务生命周期 | 用户 / Agent / IDE 钩子 | `.wally/scripts/sop_context.py:87`（`route`）、`.wally/scripts/create_task.py:69`（`create`） | [wf-sop-task-lifecycle.md](wf-sop-task-lifecycle.md) |
| WF-2 | 本地仓库基础操作流 | git 学习者 | `git-basic.md:1-94` | [wf-local-repo-basics.md](wf-local-repo-basics.md) |
| WF-3 | 多人分支协作与冲突解决 | 仓库所有者 + 同伴 | `git-branch.md:1-58` | [wf-branch-collaboration.md](wf-branch-collaboration.md) |
| WF-4 | LFS 大文件管理 | 资产作者 / 克隆者 | `git-lfs.md:1-43` | [wf-lfs-large-files.md](wf-lfs-large-files.md) |
| WF-5 | 子模块管理 | 父仓库维护者 / 克隆者 | `git-submodule.md:1-31` | [wf-submodule-management.md](wf-submodule-management.md) |
| WF-6 | 远程源迁移 | 仓库所有者 | `git-remote.md:1-17` | [wf-remote-migration.md](wf-remote-migration.md) |

## 与接口/错误码的交叉索引

| 交叉面 | WF-1 | WF-2..WF-6 |
|---|---|---|
| 入向接口 | [API 参考](../contracts/api-reference.md) 全部 3 CLI + 4 客户端钩子 | 用户终端命令（教学文档面，无代码入口） |
| 错误字典 | [错误码](../contracts/error-codes.md)（ValueError 族 + 退出码 0/1/3） | `non-fast-forward`、`no tracking information`（`git-branch.md:31-37,45` 字面转录，见 [远程托管契约](../integrations/downstream/remote-git-hosting.md)） |
| 下游契约 | [Git CLI](../integrations/downstream/git-cli.md)、[IDE 会话存储](../integrations/downstream/ide-session-stores.md) | [远程托管平台](../integrations/downstream/remote-git-hosting.md)（外部黑盒） |
| 领域模型 | [SOP 任务工件](domain-models/sop-task-artifacts.md)、[Token 存储与账本](domain-models/token-store-and-ledgers.md) | 文件区/暂存区/提交历史状态（[WF-2](wf-local-repo-basics.md) 状态机） |

## 阅读路径建议

- 改 `.wally/` 或钩子代码 → WF-1 → [架构索引](../architecture/index.md)。
- 用户问 git 操作症状 → [术语表](../overview/glossary.md) → 对应 WF-2..WF-6 → 需要远端语义时进 [远程托管契约](../integrations/downstream/remote-git-hosting.md)。
- 数据落盘问题 → [领域模型索引](domain-models/index.md)。

## 维护规约

- 新增工作流：赋下一个 WF 编号建 `business/wf-<slug>.md`（要素：状态机/调用树、命令表锚定 `path:行号`、触发角色、共变清单），并在本表与 `.wiki-meta.json` 的 `pageOrder`/`fileToDocs` 同步登记。
- 教学文档 `git-*.md` 任何节变更：对应 WF 页命令表先行对账（`grep -n` 锚点），再复核 [远程托管契约](../integrations/downstream/remote-git-hosting.md) 命令面与 [高危雷区](../operations/pitfalls-and-adr.md) 差异登记。
- 流程编号不回收：废弃流程页删除时保留编号空洞，避免旧引用错位。

全局不变量（跨流程）：任务绑定不可回退（WF-1）；破坏性 git 命令须授权（WF-2..WF-6 共用，`AGENTS.md:52-56`）；SKIPPED ≠ PASSED（WF-1，`.wally/versions/3f84e7245abcc75d/core/gates.md:31`）。业务域与角色全景见 [业务架构](../overview/business-architecture.md)。
