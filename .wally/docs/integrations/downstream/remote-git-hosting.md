---
kind: downstream-contract
scope: remote-git-hosting
status: draft
origin: generated
source_paths: [git-basic.md, git-branch.md, git-lfs.md, git-remote.md, git-submodule.md, .gitignore]
symbols: [git push -u origin master, git pull, git remote add origin, ssh-keygen, git lfs clone, GIT_LFS_SKIP_SMUDGE]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [business/wf-branch-collaboration.md, business/wf-lfs-large-files.md, business/wf-remote-migration.md, operations/boundary.md]
---

# 下游契约：远程 Git 托管平台（外部黑盒 · 教学文档层）

**[外部黑盒：本仓未包含任何调用远程托管平台的代码实现。]** 本页契约全部来自根目录教学文档记录的命令与错误输出，作用是把「push/pull/clone 拒绝错误」等自然语言症状映射到文档原文与修复流。仓库代码对 Git 的真实调用仅为本地只读探测（见 [Git CLI 下游契约](git-cli.md)），不含任何网络操作。

## 文档记录的出向命令面（请求字典级展开）

| 命令（文档锚） | 方向 | 完整参数面 | 文档记录的返回/错误语义 |
|---|---|---|---|
| `git push -u origin master`（`git-basic.md:68-69`） | 出向首次推送 | remote `origin` = `https://github.com/yun-xu/road_segmentation.git`；`-u` 建立上游 | 文档未记录错误分支 |
| `git push origin dev`（`git-branch.md:16,30`） | 出向分支推送 | 分支 `dev` | `! [rejected] dev -> dev (non-fast-forward)` + `error: failed to push some refs` + 提示 `git pull`（`git-branch.md:31-37`） |
| `git pull`（`git-branch.md:43`） | 入向合并 | 无参数（依赖上游跟踪） | 失败提示 `no tracking information`，修复为 `git branch --set-upstream-to=origin/dev dev`（`:45-47`） |
| `ssh-keygen -t -rsa -C "<email>"`（`git-basic.md:56`） | 认证准备 | 密钥对生成；文档记载产物路径 `c:user/yunxu/.ssh/id_rsa(.pub)` | GitHub 侧路径：login → Account-Settings → SSH-Keys → title/paste（`git-basic.md:60-65` mermaid） |
| `git lfs clone <url>`（`git-lfs.md:22`） | 入向大文件克隆 | LFS 感知克隆 | 文档约定 `.gitattributes` 必须先入库否则 LFS 失效（`git-lfs.md:13-14`） |
| `GIT_LFS_SKIP_SMUDGE=1 git clone <url>`（`git-lfs.md:38-41`） | 入向免 LFS 克隆 | 环境变量前置；等价 `git -c filter.lfs.smudge= -c filter.lfs.required=false clone`；同样适用 checkout/reset | 跳过大文件下载取回指针 |
| `git remote add origin <url>`（`git-basic.md:68`、`git-remote.md:15`） | 配置写入 | 文档实例含自建服务 `http://10.190.5.22:3000/...`（`git-remote.md:9-15`） | `git remote -v` 回显 fetch/push 双 URL（`git-remote.md:7-11`） |
| `git submodule add <url>`（`git-submodule.md:4`） | 入向子模块 | 文档实例 `http://10.4.132.141:3000/...` | `init`/`update` 两步拉取（`git-submodule.md:10-11`） |

## 上游调用方（谁在文档里发起这些命令）

- 多人协作开发流：`git-branch.md:3-20`（同伴 clone 后 `git checkout -b dev origin/dev` 建本地分支）与 `git-branch.md:51-57`（push 失败→pull→冲突→再 push 的五步协作模式）。
- LFS 资产管理流：`git-lfs.md:2-4`（游戏设计资源 png/psd 体积问题动机，配图 `img/lfs.png`）。
- 远程迁移流：`git-remote.md:1-15`（remove → `-v` 核对 → re-add 三步）。
- 服务器地址面：文档同时出现 GitHub（`git-basic.md:68`）与内网自建 Git 服务（`git-remote.md:9-15`、`git-submodule.md:4` 的 `10.x` 系内网地址 3000 端口形态）；两者对上层命令语义一致，本仓不假设任何一家为默认。

## 诚实边界与使用规约

1. 本页所有字段均为文档字面转录，非运行时观测；错误输出原文只存在于 `git-branch.md:31-37` 一处，其余交互未记录返回。
2. 教学命令中的 `reset --hard`（`git-basic.md:24-30`）、`git rm`（`git-basic.md:46-47`）等破坏性操作在仓库代码内零调用；Agent 执行须用户显式授权（`AGENTS.md:52-56`）。
3. `ssh-keygen -t -rsa`（`git-basic.md:56`）的 `-t -rsa` 写法是历史笔误形态（正确为 `-t rsa`），只作原文存档，不作可执行建议；相关雷区详见 [高危雷区与 ADR](../../operations/pitfalls-and-adr.md)。
4. `.gitignore:2`（`!/.wally/`）与远程无关，但它决定哪些本地状态永不进入推送面——与 [IDE 会话存储下游契约](ide-session-stores.md) 的写侧排除表共同构成发布边界。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 教学文档新增远程命令章节 | 本页命令表、[分支协作流](../../business/wf-branch-collaboration.md) 或对应 WF 页、[边界快照](../../operations/boundary.md) | `grep -n "git " git-*.md` 对账无遗漏 |
| 修正 `git-basic.md:56` 笔误 | [高危雷区](../../operations/pitfalls-and-adr.md) 的记录条目、本页诚实边界第 3 条 | diff 确认仅笔误位变更 |
| `.gitignore` 发布边界调整 | [配置字典](../../contracts/configuration.md)、token.json 排除项 | `git status --ignored` 抽查 |

上游拓扑与映射总表见 [拓扑与映射](../topology-and-mapping.md)；集成双边总览见 [集成总览](../index.md)。
