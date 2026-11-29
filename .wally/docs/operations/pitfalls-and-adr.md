---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/install-state.json, .claude/hooks/_token_common.py, .codebuddy/scripts/token_report.py, git-basic.md, git-branch.md, git-submodule.md, .gitignore, .wally/versions/3f84e7245abcc75d/core/workflow.md]
symbols: [immutable revision, symlink farm, claim ledger, scope_summary dead code, ssh-keygen typo, .gitmodule spelling, reset --hard, checkout -- file]
upstream: [INDEX.md, architecture/index.md]
downstream: [business/wf-local-repo-basics.md, business/wf-submodule-management.md, operations/boundary.md]
---

# 核心 ADR、高危雷区（Danger Zones）与存量死代码警示

## 核心 ADR（决策记录）

| ADR | 决策 | 依据（源码锚） | 影响 |
|---|---|---|---|
| ADR-1 规则不可变版本化 | 任务绑定 16 位 revision 的 core 目录，缺失即报错，禁止回退 latest | `.wally/scripts/sop_context.py:131-132`、`.wally/scripts/create_task.py:89-94`、`.wally/core/entry.md:8` | 历史任务的规则语义永不漂移；升级并存新目录 |
| ADR-2 规范源唯一 + 符号链接农场 | Skills 只在 `.agents/skills/` 实体化，客户端目录全链接 | `AGENTS.md:24`、`.codebuddy/skills/` 链接清单 | 修改一处生效 8 端；悬空链接是升级事故面 |
| ADR-3 管理文件指纹锁定 | wally-init 产物哈希记于 install-state，防漂移改写 | `.wally/install-state.json:27-52`（`managed_files`） | 升级时 diff 指纹而非盲目覆盖 |
| ADR-4 认领账本置于仓库外 | `~/.wally/wally-init/token_claims.json` 而非仓内 | `.claude/hooks/_token_common.py:65-68` | 分支切换隐藏任务目录后归属仲裁仍可用；代价是账本与仓库生命周期解耦 |
| ADR-5 钩子自杀式死线 | SIGALRM `os._exit(0)` 而非优雅退出 | `.claude/hooks/_token_common.py:112-140` | 宁可丢一次增量也绝不阻塞 IDE；依赖「增量幂等重试」补偿 |
| ADR-6 工作流失败不扩大化 | 钩子兜底输出 `{}` 退出 0 | `.wally/scripts/sop_context.py:466-473` | SOP 检查器故障不得演化为全面禁用工具 |
| ADR-7 原子交付任务目录 | 临时目录 staging + 单次 rename | `.wally/scripts/create_task.py:148-159` | 并发路由扫描永远看不到半成品任务 |
| ADR-8 确认走逐字令牌 + 指纹 | scope+evidence 双重 SHA256，用户聊天逐字回复 | `.wally/scripts/sop_context.py:287-288,348-366` | 防陈旧/重放确认；与 `.wally/versions/3f84e7245abcc75d/core/workflow.md:45` 协议绑定 |

## 高危雷区（Danger Zones）

| 雷区 | 位置 | 后果 | 缓解 |
|---|---|---|---|
| `git reset --hard <id>` 无确认丢提交 | `git-basic.md:24-31` | 工作区与提交历史不可逆丢失（教学文档明确其破坏面） | 执行前用户授权（`AGENTS.md:52-56`）；兜底仅 `git reflog`（`:31`） |
| 撤销语义按暂存态二分 | `git-basic.md:36-39` | `checkout -- file` 对已 add 文件救不回暂存内容 | 先 `reset HEAD file` 再 checkout（原文顺序） |
| 教学笔误 `ssh-keygen -t -rsa` | `git-basic.md:56` | 按字面执行产生错误选项解析（正确为 `-t rsa`） | 本站仅原文存档，执行前修正（[远程托管契约](../integrations/downstream/remote-git-hosting.md) 诚实边界第 3 条） |
| `.gitmodule` 拼写 | `git-submodule.md:21-23` | 实际文件名为 `.gitmodules`，照抄命令操作错文件 | 已登记差异；执行时用真实文件名（[WF-5](../business/wf-submodule-management.md)） |
| submodule 删除残留 | `git-submodule.md:19-29` | 五步后 `.git/modules` 与工作区目录残留，同名重建异常 | 文档未记录的补步：清理残留目录（如实标注未记录） |
| 覆盖 `origin: human/verified` 文档 | 本知识库 G1 门禁 | 人工定制被生成器抹掉 | codewiki 增量运行只报漂移不覆写 |
| 提交 token.json / 确认账 | `.gitignore:3,7-8` | prompt 原文与授权状态泄入版本库 | 提交前 `git status --ignored` 抽查（`.wally/versions/3f84e7245abcc75d/commit.md:5` 禁令） |
| 四份 `_token_common.py` 拷贝漂移 | `.claude/`、`.codebuddy/`、`.codex/`、`.cursor/hooks/` | 并发写语义分叉、台账互损 | 修改必四目录同步 + diff 验证（[Token 采集管线](../architecture/token-collection-pipeline.md)） |
| 同分支多任务 | `.wally/scripts/create_task.py:98-104` 拒绝 | 路由歧义（`.wally/scripts/sop_context.py:106-107`） | 建任务前查 plans 目录 Branch 字段 |

## 存量死代码警示（已核验未挂载）

| 死代码 | 位置 | 证据 |
|---|---|---|
| `scope_summary` 函数 | `.wally/scripts/sop_context.py:44-45` | 全仓 `grep scope_summary` 仅命中定义行本身，无任何调用点（与 `workflow_summary` 不同，后者在 `:183` 被 compact 路径使用）；其设计意图（导出 scope 段）已由 main 里直接拼接 `.wally/core/scope.md` 全文（`:436-439`）取代。删除前注意：`exported_section`（`:28-36`）仍被 `workflow_summary` 使用，不可一并删 |

教学文档层的「存量历史内容」：`git-basic.md:52-70` SSH/GitHub 首推段含个人目录与个人仓库示例（`c:user/yunxu/.ssh`、`yun-xu/road_segmentation`），属作者历史笔记，复用时只取流程骨架（[WF-2](../business/wf-local-repo-basics.md) 已标注）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 删除死代码 `scope_summary` | 无调用方；保留 `exported_section` | `python3 -c "import ast; ast.parse(open('.wally/scripts/sop_context.py').read())"` + 冒烟 |
| 修正教学笔误（`:56`、`.gitmodule`） | 对应 WF 页与远程托管契约的差异登记条目 | `grep` 对账变更点唯一 |
| ADR 变更（如钩子死线策略） | 本页 ADR 表、[Token 采集管线](../architecture/token-collection-pipeline.md) 保险表、`.claude/hooks/_token_common.py:112-140` 注释 | 阻塞实验复测 |

架构决策的落点分布见 [架构索引](../architecture/index.md)；边界与外部黑盒清单见 [边界快照](boundary.md)。
