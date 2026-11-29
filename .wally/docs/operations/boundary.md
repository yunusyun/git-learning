---
kind: operations
scope: boundary-snapshot
status: draft
origin: generated
source_paths: [readme.md, AGENTS.md, .wally/install-state.json, img/lfs.png, LICENSE, .gitignore, .wally/versions/3f84e7245abcc75d/core/knowledge.md, .wally/profiles/project.md]
symbols: [commit 7e93e6c, external black boxes, wally-open-cli, git binary, IDE transcript internals, docs-only repo]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/pitfalls-and-adr.md, integrations/downstream/remote-git-hosting.md, integrations/downstream/ide-session-stores.md]
---

# 边界快照：提交基线、外部黑盒与动态性局限

## 基线快照

| 项 | 值 |
|---|---|
| 分支 | `chore/wally-init-20261129-c21344` |
| 基线提交 | `7e93e6c1a1a56cc9d4236ee68b0b1402574e9e66`（`chore(wally-init): initialize SOP rules and workspace skeleton for git-learning`） |
| 前一提交 | `3890b2fbe1034cae38a83cbb7b53db21977f6055`（`add all local repository`） |
| 仓库定位 | Git 学习/实践仓库（`readme.md:1-3`）+ Wally SOP 治理工作区；文档即主体，无可运行应用 |
| 安装状态 | `.wally/install-state.json:4` revision `3f84e7245abcc75d`，schema 2，六阶段，语言 en，commit "no" |

本知识库全部 `path:行号` 锚点按上述提交的工作树核验；工作树对源码零改动（仅新增 `.wally/docs/` 管理页）。

## 外部黑盒清单（本仓无实现、仅契约观测）

| 黑盒 | 交互面 | 契约页 |
|---|---|---|
| Git 二进制 | subprocess argv（三处只读探测） | [Git CLI 下游契约](../integrations/downstream/git-cli.md) |
| IDE/CLI 会话存储（CodeBuddy/Claude/Cursor/Codex 转录与索引） | 只读文件，字段拼写仅观测归纳 | [IDE 会话存储契约](../integrations/downstream/ide-session-stores.md) |
| 远程 Git 托管平台（GitHub / 自建 `10.x` 系内网服务） | 教学文档记录的命令与错误字面量；零代码调用 | [远程托管平台契约](../integrations/downstream/remote-git-hosting.md) |
| `wally-open-cli` 开源托管服务 | `.agents/skills/wally-open-cli/SKILL.md:10-20` 委派流（npm 包 `@tencent/wally-open-cli`、`api_base_url` 配置）；本仓零代码集成 | [外部黑盒：本仓未包含服务端与 CLI 实现] |
| wally-init 安装器 | 生成 `.wally/` 骨架与指纹；本体不在仓内 | [外部黑盒：仅 `install-state.json` 记录其产物] |

## 动态分发与推断局限

- **符号链接农场**：`.claude/skills/`、`.codebuddy/skills/` 等链接在 `git ls-files` 中显示为链接条目；文档引用 `.agents/skills/` 规范源即覆盖全部分发端，但悬空检测需 `ls -l` 实测（[多客户端分发](../architecture/multi-client-distribution.md)）。
- **四份拷贝一致性**：`_token_common.py` 的 4 份拷贝与 `token_report.py` 的 3 份拷贝以「逐字节相同」为前提描述（拷贝机制注释 `.claude/hooks/_token_common.py:13-15`、`.codebuddy/scripts/token_report.py:35-36`）；本快照下经 diff 核验一致，漂移检测命令见 [研发与测试](dev-and-test.md)。
- **`fileToDocs` 是提示非证明**：`.wally/versions/3f84e7245abcc75d/core/knowledge.md:5` 明示影响提示语义；引用闭包以 G3 门禁实测为准。
- **教学文档语言混杂**：根 `git-*.md` 中英混排（`git-branch.md:3-57` 中文叙述、`git-basic.md:1-94` 英文注释）；本知识库以 zh-CN 行文但原文锚点保持原样。

## 资产与环境面

| 资产 | 位置 | 说明 |
|---|---|---|
| 唯一二进制资产 | `img/lfs.png` | 被 `git-lfs.md:4` 引用的 LFS 示意图 |
| 许可 | `LICENSE`（10 字节占位） | 无具体条款 |
| 发布排除面 | `.gitignore:2-12` | `.wally` 白名单纳管但 local/plans 台账/备份排除 |
| 外部权威页 | `.wally/docs/{apis,sqls,unittest,integration_test,devops}/` | SOP 执行规范，codewiki 只链接（`.wally/versions/3f84e7245abcc75d/core/knowledge.md:3-12` 约定） |

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 基线推进（新提交） | 本页快照表、`.wiki-meta.json` 的 `commitHash`、全站锚点复验 | `git log -1` 对账 |
| 新增黑盒依赖（网络/服务） | 本页黑盒表、对应下游契约页、[配置字典](../contracts/configuration.md) | 依赖出现处 `grep` 对账 |
| 权威页目录迁移 | [INDEX](../INDEX.md) 外部页链接、`.wally/profiles/project.md:8` Technical Docs 行 | 链接可达性检查 |

全部黑盒交互的拓扑汇总见 [集成总览](../integrations/index.md)；本仓分层见 [系统架构](../overview/system-architecture.md)；雷区与 ADR 见 [高危雷区与 ADR](pitfalls-and-adr.md)。
