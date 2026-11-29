---
kind: workflow
scope: WF-2
status: draft
origin: generated
source_paths: [git-basic.md, readme.md]
symbols: [git init, git add, git commit -m, git status, git diff, git reset --hard HEAD^, git reflog, git checkout -- file, git reset HEAD file, git rm, ssh-keygen, git push -u origin master, git branch]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/wf-branch-collaboration.md, integrations/downstream/remote-git-hosting.md, operations/pitfalls-and-adr.md]
---

# WF-2：本地仓库基础操作流（git-basic.md）

教学内容层工作流：单机从零初始化仓库、日常改动检查、版本回退与撤销、文件删除，以及首次对接远程。源文档 `git-basic.md` 全文 9 节；本页只做符号级提炼与危险点标注，命令语义以原文为准。

## 状态机：工作区 ↔ 暂存区 ↔ 提交历史

```mermaid
stateDiagram-v2
    w: 工作区已修改
    s: 已暂存
    c: 已提交 HEAD
    l: 版本丢失风险区
    w --> s: git add <file>
    s --> c: git commit -m
    w --> c: 直接入库前撤销
    w --> w2: git checkout -- file 丢弃改动
    s --> w: git reset HEAD file
    c --> l: git reset --hard HEAD^
    l --> c: git reflog 找回 commit id 后 reset --hard <id>
```

## 命令速查（全部锚定原文行号）

| 场景 | 命令（文档锚） | 备注 |
|---|---|---|
| 身份配置 | `git config --global user.name/user.email`（`git-basic.md:3-4`） | 仅展示作者身份 |
| 建库 | `mkdir <dir>` → `git init` → `git add <file>` → `git commit -m "message"`（`:9-13`） | 多文件可一次 add 后合并提交 |
| 检查 | `git status`（修改清单）/ `git diff`（具体差异）（`:17-18`） | |
| 回退 | `git reset --hard HEAD^`、`HEAD^^`、`HEAD~100`（`:24-26`）；`git log` 看全部版本（`:23`） | HEAD^=上一版，HEAD~N=倒数第 N 版 |
| 找回 | `git reflog` → `git reset --hard <commit id>`（`:30-31`） | 回退过头的补救 |
| 撤销未 add | `git checkout -- file`（`:36`） | |
| 撤销已 add | `git reset HEAD file` → 再 `git checkout -- file`（`:38-39`） | 两步：先退暂存再弃工作区 |
| 删除 | `rm file`（仅工作区）vs `git rm file` + `commit`（入库删除）；误删用 `git checkout file` 恢复（`:44-49`） | |
| SSH 认证 | `ssh-keygen -t -rsa -C "<email>"`（`:56`） | 原文笔误形态，见雷区页 |
| 首推 | `git remote add origin <url>` → `git push -u origin master`（`:68-69`） | `-u` 绑定上游 |
| 分支基础 | `git branch` / `<name>` / `checkout <name>` / `checkout -b <name>` / `merge <name>` / `branch -d <name>`（`:75-81`） | 深入场景转 WF-3 |
| 图形化历史 | `git log --graph --pretty=oneline --abbrev-commit`（`:85`） | |

## 精确规则与风险阈值

- **`reset --hard` 无确认即丢提交**（`git-basic.md:24`）：唯一兜底是 `reflog`（`:31`）；仓库级红线见 [高危雷区与 ADR](../operations/pitfalls-and-adr.md)。
- **撤销语义按暂存状态二分**：`checkout -- file` 只救「未 add」（`:36` 注释 "just not add file"）；已 add 必须先 `reset HEAD file`（`:38`）。
- **删除语义二分**：`rm` 只动工作区，`git rm + commit` 才同步删库（`:44-47`）。
- **SSH 段（`:54-69`）整体为历史存量内容**：密钥路径写死个人目录 `c:user/yunxu/.ssh`（`:56`），示例 remote 指向具体个人仓库（`:68`）；对外复用时只取流程骨架。

## 触发角色

| 角色 | 触点 |
|---|---|
| git 学习者 | 本页全部命令的执行者（readme.md:1-3 声明的 "git tips / git practice" 用途） |
| Agent | 被要求演示/执行这些命令时，破坏性命令须用户授权（`AGENTS.md:52-56`） |
| 首次远程对接 | 依赖 [远程 Git 托管平台](../integrations/downstream/remote-git-hosting.md) 契约页 |

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `git-basic.md` 增删节 | 本页命令表、[分支协作流](wf-branch-collaboration.md)（`:75-81` 分支节是 WF-3 入口）、[远程托管契约](../integrations/downstream/remote-git-hosting.md) 命令面 | `grep -c '^##' git-basic.md` 与本页场景行对账 |
| 修正 `:56` ssh-keygen 笔误 | [远程托管契约](../integrations/downstream/remote-git-hosting.md) 诚实边界、[高危雷区](../operations/pitfalls-and-adr.md) | diff 仅一处变更 |
| 补充现代替代命令（如 `git restore`） | 本页速查表 + 雷区页兼容性记录 | 原文检索确认新增命令有锚 |

本流向上衔接 [分支协作流](wf-branch-collaboration.md)（多人场景）与 [LFS 大文件流](wf-lfs-large-files.md)（二进制资产）；词汇定义见 [术语表](../overview/glossary.md)。
