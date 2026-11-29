---
kind: workflow
scope: WF-4
status: draft
origin: generated
source_paths: [git-lfs.md, img/lfs.png]
symbols: [git lfs track, .gitattributes, git lfs clone, git lfs untrack, GIT_LFS_SKIP_SMUDGE, filter.lfs.smudge]
upstream: [business/index.md, business/wf-local-repo-basics.md]
downstream: [integrations/downstream/remote-git-hosting.md, operations/pitfalls-and-adr.md]
---

# WF-4：LFS 大文件管理流（git-lfs.md）

教学内容层工作流：游戏设计资源等二进制大文件（png/psd）交给 Git LFS 指针化管理。动机：git 的 diff/patch 基于文本行，二进制每次提交都全量入库，clone/pull 体量与在线仓库体积迅速膨胀（`git-lfs.md:2` 原文论证）；体积问题示意见 `img/lfs.png`（`git-lfs.md:4` 引用）。

## 生命周期状态机

```mermaid
stateDiagram-v2
    n: 普通二进制全量入库
    t: LFS 追踪中
    c: 指针入库+内容存LFS
    d: 文件已删除(远端仍占体积)
    n --> t: git lfs track "cat.png" 生成.gitattributes
    t --> c: git add .gitattributes + 文件 + commit + push
    t --> n: git lfs untrack "*.psd"
    c --> d: git rm + commit + push(本地命令删除)
```

## 命令速查（锚定原文）

| 场景 | 命令（文档锚） | 关键约束 |
|---|---|---|
| 查看追踪模式 | `git lfs track`（`git-lfs.md:11`） | 无参数形态 |
| 开始追踪 | `git lfs track "cat.png"`（`:12`） | 生成 `.gitattributes`；**该文件必须一并提交，否则他人 clone 时 LFS 不生效**（`:13-14` 原文） |
| 完成入库 | `git add .gitattributes` → `git add cat.png` → `git commit -m "xxx"` → `git push`（`:15-18`） | 双 add 顺序：属性文件先于资产 |
| LFS 克隆 | `git lfs clone <url>`（`:22`） | 语义等价普通 clone + smudge 取回内容 |
| 删除 LFS 文件 | `git rm file` → `git commit -m` → `git push`（`:27-29`） | 原文注明：GitLab Web 页面删不掉，需接口/本地命令删除（`:25`） |
| 取消追踪 | `git lfs untrack "*.psd"`（`:34`） | 模式语法与 track 对称 |
| 免 LFS 克隆 | `GIT_LFS_SKIP_SMUDGE=1 git clone <url>` 或 `git -c filter.lfs.smudge= -c filter.lfs.required=false clone <url>`（`:38-40`） | 原文注明同样适用 checkout、reset 等命令（`:41-42`）；只取指针不下载内容 |

## 精确规则与陷阱

- **`.gitattributes` 是生效开关**（`git-lfs.md:13-14`）：漏提交它，远端 clone 得到的 LFS 追踪完全失效——这是本流最易踩的全局性坑，运维红线收录见 [高危雷区](../operations/pitfalls-and-adr.md)。
- **删除≠释放空间**（`:25`）：Push 过的大文件在服务端残留，Web UI 无删除入口，必须走本地 `git rm` + push（`:27-29`）；体积治理需服务端介入（外部黑盒）。
- **免取回模式是环境级前缀**（`:38-42`）：`GIT_LFS_SKIP_SMUDGE=1` 或两个 `-c filter.lfs.*` 内联参数，均可平移到 checkout/reset。
- **本仓库自身未启用 LFS**：`img/lfs.png`（唯一二进制资产）为普通入库，`.gitattributes` 不存在（`git ls-files` 无记录）；文档描述的是目标仓库实践而非本仓状态。

## 触发角色

| 角色 | 触点 |
|---|---|
| 资产作者 | track/add/commit/push 主链（`:11-18`） |
| 克隆者 | `git lfs clone` 或 SKIP_SMUDGE 免下载（`:22,38-41`） |
| 仓库治理者 | untrack 与服务端残留清理（`:25-34`） |

远端 LFS 对象存储属外部黑盒，其交互命令面转录见 [远程 Git 托管平台契约](../integrations/downstream/remote-git-hosting.md)。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `git-lfs.md` 节变更 | 本页状态机与速查表、[远程托管契约](../integrations/downstream/remote-git-hosting.md) LFS 命令行 | `grep -n "lfs" git-lfs.md` 对账 |
| `img/lfs.png` 替换/删除 | `git-lfs.md:4` 引用、本页动机节、[边界快照](../operations/boundary.md) 资产清单 | `git ls-files img/` 核对 |
| 本仓若真实启用 LFS | `.gitattributes` 入库、[配置字典](../contracts/configuration.md) 环境变量面、本页「本仓库未启用」声明需重写 | `git lfs track` 空跑验证 |

前置概念（add/commit/push 基础）见 [本地仓库基础流](wf-local-repo-basics.md)；术语锚见 [术语表](../overview/glossary.md)。
