---
kind: workflow
scope: WF-5
status: draft
origin: generated
source_paths: [git-submodule.md]
symbols: [git submodule add, git submodule init, git submodule update, git submodule sync, git rm --cached, .gitmodule]
upstream: [business/index.md, business/wf-branch-collaboration.md]
downstream: [integrations/downstream/remote-git-hosting.md, operations/pitfalls-and-adr.md]
---

# WF-5：子模块管理流（git-submodule.md）

教学内容层工作流：把独立仓库作为嵌套引用挂进父仓库。源文档 `git-submodule.md` 四节覆盖增、初始化拉取、同步、删除。

## 命令全表（锚定原文）

| 场景 | 命令（文档锚） | 文档注释 |
|---|---|---|
| 添加 | `git submodule add http://10.4.132.141:3000/god_eyes/core_lib.git`（`git-submodule.md:4`） | 示例为自建服务地址 |
| 首次拉取 | `git submodule init`（初始化本地配置）→ `git submodule update`（clone 子模块内容）（`:10-11`） | 两步顺序固定 |
| 同步 | `git submodule sync`（`:16`） | 原文标注「暂时不用」 |
| 删除 | `rm .gitmodule` 或删 `.gitmodule` 内单条记录 → `git rm --cached <submodule_name>`（例：`git rm --cached test1`）→ `git add .` → `git commit -m "test"` → `git push`（`:21-29`） | 五步序列 |

## 删除链的符号级展开（唯一多步流程）

```text
git-submodule.md:19-29 删除子模块
  ├─ rm .gitmodule                      # 或仅删该文件中一条 module 信息 :21
  ├─ git rm --cached submodule_name     # 例: git rm --cached test1  :23
  ├─ git add .                          # :26
  ├─ git commit -m "test"               # :27
  └─ git push                           # :29
```

注意 `.gitmodule` 的文档拼写：实际 Git 生成的文件名为 `.gitmodules`（复数），原文 `:21-23` 三处均写单数；按零幻觉纪律，本页照录原文字面并在 [高危雷区](../operations/pitfalls-and-adr.md) 登记该差异，不擅自「纠正」原文。

## 精确规则与陷阱

- **init/update 缺一不可**（`:10-11`）：clone 父仓库后子模块目录为空壳，必须先 init 写本地配置再 update 拉内容。
- **删除不等于目录清干净**：文档五步只处理配置与索引；`.git/modules/<name>` 残留与工作区目录残留未在原文覆盖（登记为文档未记录，见 [高危雷区](../operations/pitfalls-and-adr.md)）。
- **`--cached` 语义**：`git rm --cached` 只从索引摘除保留工作区文件（`:23`），与 `git-basic.md:46` 的 `git rm` 全删语义形成对照——两条流共用 git 索引心智模型。
- **sync 的「暂时不用」**（`:16`）：仅在子模块远端地址变更后才有意义，本流不主动触发。
- 子模块远端属外部黑盒，命令面转录见 [远程 Git 托管平台契约](../integrations/downstream/remote-git-hosting.md)。

## 触发角色

| 角色 | 触点 |
|---|---|
| 父仓库维护者 | add 与删除链（`:4,21-29`） |
| 父仓库克隆者 | init/update 两步（`:10-11`） |
| 迁移场景 | sync（`:16`，暂不用） |

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `git-submodule.md` 节变更 | 本页全表与删除链树、[远程托管契约](../integrations/downstream/remote-git-hosting.md) 子模块行 | `grep -n "submodule" git-submodule.md` 对账 |
| 修正 `.gitmodule` 拼写 | [高危雷区](../operations/pitfalls-and-adr.md) 差异登记条目、本页「精确规则」节 | diff 确认三处一致替换 |
| 增补新版删除法（`git submodule deinit`） | 本页规则节标注「原文未记录」 | 原文锚点检索为空 |

前置协作心智（分支与推送）见 [分支协作流](wf-branch-collaboration.md)；业务流总索引见 [业务流程总表](index.md)。
