---
kind: workflow
scope: WF-3
status: draft
origin: generated
source_paths: [git-branch.md, git-basic.md]
symbols: [git checkout -b dev origin/dev, git push origin dev, git merge dev, git pull, git branch --set-upstream-to, non-fast-forward, no tracking information]
upstream: [business/index.md, business/wf-local-repo-basics.md]
downstream: [integrations/downstream/remote-git-hosting.md, operations/pitfalls-and-adr.md]
---

# WF-3：多人分支协作与冲突解决流（git-branch.md）

教学内容层工作流：两人以上在 `dev` 分支协作时的「推送 → 被拒 → 拉取 → 冲突 → 再推」闭环。源文档 `git-branch.md` 五节给出一次完整的故障-恢复叙事；`git-basic.md:72-85` 的分支基础命令是其前置。

## 主干冲突解决流程（文档原序，含失败出口）

```text
WF-3 协作闭环（git-branch.md:51-57 原文五步）
  ├─ [1] git push origin <branch-name> 推送自己的修改 (:53)
  │    └─ [被拒] ! [rejected] dev -> dev (non-fast-forward) (:31-37)
  │              error: failed to push some refs —— 远端比本地新
  ├─ [2] git pull 试图合并远端最新提交 (:54, :43)
  │    └─ [失败] "no tracking information" (:45)
  │              └─ 修复: git branch --set-upstream-to=origin/dev dev (:46-47)
  │                  回显: Branch 'dev' set up to track remote branch 'dev' from 'origin'. (:47)
  ├─ [3] 合并有冲突 -> 手动解决（与分支管理解冲突方法一致）(:49)
  ├─ [4] 解决后在本地提交 (:55)
  └─ [5] git push origin <branch-name> 再次推送成功 (:56)
```

同伴侧入口：clone 后默认只见 master，需 `git checkout -b dev origin/dev` 建立本地 dev（`git-branch.md:3-7`）；日常节奏是「改 → add/commit → push origin dev」（`:12-16`）；集成时 `git merge dev` 回主线并 `git branch -d dev` 清理（`:18-20`）。

## 命令与错误字面量对照表

| 命令（文档锚） | 作用 | 记录的失败形态 |
|---|---|---|
| `git checkout -b dev origin/dev`（`git-branch.md:5`） | 从远程 origin/dev 建本地 dev | 文档注明 clone 默认只有 master（`:3`） |
| `git push origin dev`（`:16`） | 推送协作分支 | `non-fast-forward` 拒绝（`:32`） |
| `git pull`（`:43`） | 拉取合并 | 无跟踪信息失败（`:45`） |
| `git branch --set-upstream-to=origin/dev dev`（`:46`） | 绑定上游 | 无（成功回显 `:47`） |
| `git merge dev`（`:18`） | 并回当前分支 | 冲突时手动解（`:49`） |
| `git branch -d dev`（`:20`） | 删除已合并分支 | 无 |
| `git log --graph --pretty=oneline --abbrev-commit`（`git-basic.md:85`） | 可视化合并历史 | 无 |

错误字面量是本工作流的「接口」：Agent 收到用户转述的 `non-fast-forward` / `no tracking information` 症状时，直接路由到上表第 2、3 行的修复命令，不再推测其他原因（字面证据纪律，原文之外的情形标注「文档未记录」）。

## 精确规则

- **推不动先拉**：拒绝的唯一文档化原因是远端更新（`git-branch.md:34-36` hint 原文 "the tip of your current branch is behind its remote counterpart"）；解法只有先 `git pull` 再推（`:41` 原文 "Git 已经提示我们"）。
- **跟踪关系一次性建立**：`--set-upstream-to` 之后 pull/push 不再需要显式 remote 参数（`:45-47` 的因果链）。
- **冲突解决结果必须本地提交**：文档流程在「解决→提交→push」三步闭合（`:49,55-56`），跳过本地提交会让下一次 push 仍被拒。
- 上游交互的黑盒边界与字面错误转录见 [远程 Git 托管平台契约](../integrations/downstream/remote-git-hosting.md)。

## 触发角色

| 角色 | 触点 |
|---|---|
| 仓库所有者 | merge 集成与分支清理（`:18-20`） |
| 协作同伴 | origin/dev 建流、日常 push/pull（`:3-16`） |
| 双方 | 冲突解决（`:49` 手动三步） |

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `git-branch.md` 流程叙述变更 | 本页五步树、[远程托管契约](../integrations/downstream/remote-git-hosting.md) 错误字面量表 | `grep -n "rejected\|tracking\|pull" git-branch.md` 对账 |
| 教学示例分支名 dev 改名 | 本页树与表、`git-basic.md:75-81` 分支节交叉引用 | 全文检索旧名 |
| 增补 rebase 等替代方案 | 本页「精确规则」节须标注原文未含 | 原文锚点检索 |

前置基础见 [本地仓库基础流](wf-local-repo-basics.md)；与 SOP 任务分支纪律（单分支单任务，`.wally/scripts/create_task.py:98-104`）的对照见 [SOP 任务生命周期](wf-sop-task-lifecycle.md)。
