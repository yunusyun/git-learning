---
kind: workflow
scope: WF-6
status: draft
origin: generated
source_paths: [git-remote.md, git-basic.md]
symbols: [git remote remove origin, git remote -v, git remote add origin]
upstream: [business/index.md, business/wf-branch-collaboration.md]
downstream: [integrations/downstream/remote-git-hosting.md, operations/pitfalls-and-adr.md]
---

# WF-6：远程源迁移流（git-remote.md）

教学内容层最小工作流：更换仓库的 origin 服务器。源文档 `git-remote.md` 仅三节 17 行，是五份 git 教学文档中最薄的一篇；本页按薄包装流程如实提炼，不扩展原文之外的操作。

## 三步迁移调用树

```text
git-remote.md 迁移三步
  ├─ [1] git remote remove origin            # 删除旧远程 :3
  ├─ [2] git remote -v                        # 核对删除结果 :7
  │    └─ 迁移前的样例输出（文档回显）: origin  http://10.190.5.6:3000/... (fetch/push) :9-10
  └─ [3] git remote add origin http://10.190.5.22:3000/cameraworld/experimentdata.git   # 指向新服务器 :15
```

文档记录的实例均为内网自建 Git 服务（`10.190.5.x` 内网地址 3000 端口形态，`git-remote.md:9-15`）；`git-basic.md:68` 的 `git remote add origin https://github.com/...` 是同一命令的公网首推场景，两处互为参照。

## 精确规则与边界

- **删除前先看**：`git remote -v` 回显 fetch/push 双 URL（`git-remote.md:7-11`），是迁移前后的核对手段；本流第 2 步在文档中列于删除之后（`:6-11` 节序），实操语义为「删除后核对 + 新址生效后再核对」。
- **同址双写**：fetch 与 push URL 默认同源（`:9-10`）；文档未覆盖分离场景（如只读镜像 + 独立 push 源），此为 [远程托管契约](../integrations/downstream/remote-git-hosting.md) 的「未记录」边界。
- **迁移不移动数据**：三步只改本地 remote 配置；已推送历史留在旧服务器，新服务器需要另行 push/mirror——原文未包含该步（诚实边界：文档未记录）。
- **与 `-u` 的关系**：`git-basic.md:69` 的 `git push -u origin master` 在换源后需要重跑一次以重建上游绑定；该推论有 `git-branch.md:45-47`（无跟踪信息需 set-upstream-to）的同类证据支撑，但原流程未明写，执行前应向用户确认。

## 触发角色

| 角色 | 触点 |
|---|---|
| 仓库所有者 | 三步命令执行者（`:3-15`） |
| Agent | 用户提供新服务器地址后按序执行；`git remote add` 涉及配置写入，属用户授权操作（`AGENTS.md:52-56`） |

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `git-remote.md` 节变更 | 本页三步树、[远程托管契约](../integrations/downstream/remote-git-hosting.md) remote 命令行 | `grep -n "remote" git-remote.md` 对账 |
| 示例服务器地址脱敏 | 本页实例引用、[边界快照](../operations/boundary.md) 文档环境面 | 全文检索旧 IP 残留 |
| 增补 mirror/push 全量迁移 | 本页「迁移不移动数据」边界须同步改写 | 原文锚点检索为空再补 |

关联流：换源后的首次推送衔接 [本地仓库基础流](wf-local-repo-basics.md) 的 `-u` 首推命令；多人协作语义见 [分支协作流](wf-branch-collaboration.md)；业务流总索引见 [业务流程总表](index.md)。
