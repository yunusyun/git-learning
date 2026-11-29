---
kind: glossary
scope: repository-wide
status: draft
origin: generated
source_paths: [readme.md, AGENTS.md, .wally/core/entry.md, .wally/core/scope.md, .wally/install-state.json, .wally/versions/3f84e7245abcc75d/core/workflow.md, .wally/versions/3f84e7245abcc75d/plans-template/00-overview.md]
symbols: [SOP, Core, Profile, revision, task, phase, checkpoint, confirmation, claim, ledger, rollup, collector]
upstream: [INDEX.md]
downstream: [overview/system-architecture.md, business/index.md, contracts/api-reference.md]
---

# 术语表：自然语言 ↔ 代码符号映射

本页锁定全站命名。Agent 收到含糊需求词时，先在此映射到精确文件与符号，再跳转对应层页面。仓库名义上是「git 学习仓库」（`readme.md:1-3`），实际由两块组成：Git 协作知识文档（根目录 `git-*.md`）与 Wally SOP 工作区（`.wally/` 及各 IDE 客户端目录）。

## 角色与流程术语

| 自然语言需求词 | 精确符号 / 文件 | 说明 |
|---|---|---|
| 开发 SOP / 六阶段流程 | `.wally/versions/3f84e7245abcc75d/core/workflow.md:18-49`（`root-summary` 导出段） | 01 Clarify → 02 Plan → 03 Implement+UT+Docs → 04 Deploy → 05 IT → 06 Review+Commit |
| 请求分类（是否进入 SOP） | `.wally/core/scope.md:1-5`（`Classify the request`） | 咨询、只读分析、纯文档编辑直接处理，不建任务 |
| SOP 任务 | `.wally/plans/<YYYY-MM-DD_title>/`（由 `.wally/scripts/create_task.py:69-161`（`create`）创建） | 一个任务绑定一个分支与一份不可变规则版本 |
| 任务总览 / 00-overview | `.wally/versions/3f84e7245abcc75d/plans-template/00-overview.md:5-46` | Meta 表、Progress 复选、Current phase、Time log、Token report 标记 |
| 当前阶段 | `.wally/versions/3f84e7245abcc75d/plans-template/00-overview.md:32-36`（`Phase: 01.` 行） | 由 `PHASE` 正则解析：`.wally/scripts/sop_context.py:21` |
| 检查点 checkpoint | `.wally/scripts/sop_context.py:398`（`--checkpoint implement|deploy|it`） | 进入 Implement/Deploy/IT 前强制运行，退出码 3 表示等待确认 |
| 人工确认令牌 | `CONFIRM SOP <12位十六进制>`，`.wally/scripts/sop_context.py:348-366`（`accept_confirmation`） | 用户在聊天中逐字回复，由 UserPromptSubmit 钩子记录 |
| 确认状态簿 | `.wally/local/sop-confirmations.json`（`.wally/scripts/sop_context.py:293-308`（`confirmation_state`）读写） | `pending`/`approved` 两字典，仓库外不入库 |

## 规则体系术语

| 自然语言需求词 | 精确符号 / 文件 | 说明 |
|---|---|---|
| Core（核心规则） | `.wally/versions/3f84e7245abcc75d/core/` | 不可变规则版本目录：workflow/gates/interaction/clarify/knowledge |
| 规则版本 revision | `.wally/install-state.json:4`（`"revision": "3f84e7245abcc75d"`） | 16 位十六进制；任务绑定时固化，禁止回退最新版 |
| SOP Rules 绑定 | 任务 Meta 表 `SOP Rules` 行，由 `RULES` 正则解析：`.wally/scripts/sop_context.py:20` | 值必须匹配 `\.wally/versions/[0-9a-f]{16}/core`（`.wally/scripts/sop_context.py:131`） |
| Profile（项目画像） | `.wally/profiles/project.md:1-32` | generic 扩展、质量阈值、Deploy/IT 执行适配器 |
| 项目规则 | `.wally/rules/README.md:1-9` | 目前仅目录说明：无额外项目规则时如实记录 |
| 管理文件指纹 | `.wally/install-state.json:27-52`（`managed_files` 哈希表） | wally-init 生成物的完整性清单 |
| 外部权威页 | `.wally/docs/apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/`（`.wally/versions/3f84e7245abcc75d/core/knowledge.md:3-12` 约定） | SOP 执行规范；codewiki 只链接不复制 |

## Token 计量术语

| 自然语言需求词 | 精确符号 / 文件 | 说明 |
|---|---|---|
| 采集器 collector | `.codebuddy/hooks/stop_token_collect.py:373-422`（`main`）等四客户端钩子 | IDE 事件驱动的增量采集进程 |
| 用量归一化 | `.claude/hooks/_token_common.py:294-360`（`normalize_usage`） | 四客户端字段拼写折叠为统一 `usage` 字典 |
| 任务台账 token.json | `.claude/hooks/_token_common.py:22-45`（store 契约文档字符串） | `.wally/plans/<task>/token.json`，每请求一行 |
| 认领账本 claim ledger | `.claude/hooks/_token_common.py:551-603`（`claim_ledger_path`/`record_claims`） | `~/.wally/wally-init/token_claims.json`，跨分支归属仲裁 |
| 汇总 rollup | `.codebuddy/scripts/token_report.py:195-230`（`rollup_turns`） | 每用户回合一行写回 00-overview 的 TOKEN_USAGE 标记区 |
| 钩子死线 | `.claude/hooks/_token_common.py:81-84`（`HOOK_DEADLINE_SEC=2.5` 等） | SIGALRM 自杀 + 超时跳过，保证钩子 3s 内退出 |

## Git 知识文档术语

| 自然语言需求词 | 精确符号 / 文件 | 说明 |
|---|---|---|
| 版本回退 | `git-basic.md:23-31`（`git reset --hard HEAD^` / `git reflog`） | 学习文档中的灾难恢复操作 |
| 多人协作分支流 | `git-branch.md:51-57`（flow 总结） | push 失败 → pull → 解决冲突 → 再 push |
| 上游跟踪 | `git-branch.md:46-47`（`git branch --set-upstream-to=origin/dev dev`） | pull 失败「no tracking information」的修复 |
| LFS 大文件 | `git-lfs.md:11-18`（`git lfs track`） | 二进制资产走指针存储 |
| 子模块 | `git-submodule.md:4-29` | 独立仓库嵌套引用 |
| 远程源迁移 | `git-remote.md:3-15`（remove/-v/add 三步） | 更换 origin 服务器 |

映射不全时按 [任务意图路由表](../INDEX.md) 逐层下钻；架构分层见 [系统架构](system-architecture.md)，全部业务流编号见 [业务流程总表](../business/index.md)，入口命令契约见 [API 参考](../contracts/api-reference.md)。
