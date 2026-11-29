# INDEX — Agent 读取规程与意图路由（`.wally/docs/`）

> 基准：分支 `chore/wally-init-20261129-c21344` @ `7e93e6c` · 模式 FULL · 语言 zh-CN · 管理页 33 篇（本文件不含 YAML 头，其余每页带 8 键路由头）· 元数据见 [`.wiki-meta.json`](.wiki-meta.json)。

## Agent 读取规程

1. 先按下表按「任务意图」跳 1 跳到目标页；再按「源码路径反向索引」从改动文件直达影响页。
2. 每页顶部 YAML `source_paths`/`symbols` 声明证据源；结论引用一律 `path:行号`，可直接 `Read(path, offset, limit)` 核验。
3. 保护契约：标 `origin: human` 或 `status: verified` 的页面增量生成时禁改写（当前无此类页）；所有生成页 `status: draft`、`origin: generated`。
4. 修改源码后：从 `.wiki-meta.json` 的 `fileToDocs` 找受影响页 → 更新叶子页 → 复核本 INDEX 与上层汇总页（规程源：`.wally/versions/3f84e7245abcc75d/core/knowledge.md`）。

## 任务意图路由表

| 意图（用户在问什么） | 首跳页 | 二跳 |
|---|---|---|
| 这个仓库是干嘛的 / 分层结构 | [overview/system-architecture.md](overview/system-architecture.md) | [architecture/index.md](architecture/index.md) |
| 有哪些业务流程 / WF-* | [overview/business-architecture.md](overview/business-architecture.md) → [business/index.md](business/index.md) | 对应 `business/wf-*.md` |
| SOP 怎么建任务/推进阶段/确认 | [business/wf-sop-task-lifecycle.md](business/wf-sop-task-lifecycle.md) | [architecture/sop-context-routing.md](architecture/sop-context-routing.md) |
| sop_context.py / create_task.py 行为 | [overview/callchain-panorama.md](overview/callchain-panorama.md) | 对应 architecture 组件页 |
| token 采集/报告/用量对不上 | [architecture/token-collection-pipeline.md](architecture/token-collection-pipeline.md) | [operations/runbook-and-observability.md](operations/runbook-and-observability.md) |
| 钩子接线 / 新客户端接入 | [architecture/multi-client-distribution.md](architecture/multi-client-distribution.md) | [contracts/configuration.md](contracts/configuration.md) |
| 某命令/字段发往下游的完整 Key | [integrations/topology-and-mapping.md](integrations/topology-and-mapping.md) → [integrations/index.md](integrations/index.md) | `integrations/downstream/*.md` |
| 全部入口命令与参数 | [contracts/api-reference.md](contracts/api-reference.md) | [contracts/error-codes.md](contracts/error-codes.md) |
| 报错字面量定位 | [contracts/error-codes.md](contracts/error-codes.md) | [operations/runbook-and-observability.md](operations/runbook-and-observability.md) |
| 环境变量/配置/开关 | [contracts/configuration.md](contracts/configuration.md) | [operations/deployment-and-runtime.md](operations/deployment-and-runtime.md) |
| 怎么跑/怎么验证 | [operations/dev-and-test.md](operations/dev-and-test.md) | [operations/runbook-and-observability.md](operations/runbook-and-observability.md) |
| git 教学：回退/撤销/分支/LFS/子模块/换远程 | [business/index.md](business/index.md) 选 WF-2..WF-6 | [integrations/downstream/remote-git-hosting.md](integrations/downstream/remote-git-hosting.md) |
| 数据存在哪个文件/字段含义 | [business/domain-models/index.md](business/domain-models/index.md) | 两张实体页 |
| 高危操作/历史决策/死代码 | [operations/pitfalls-and-adr.md](operations/pitfalls-and-adr.md) | [operations/boundary.md](operations/boundary.md) |
| 术语 ↔ 符号 | [overview/glossary.md](overview/glossary.md) | — |

## 源码路径反向索引（fileToDocs 摘要）

| 源码路径 | 文档 |
|---|---|
| `.wally/scripts/sop_context.py` | [architecture/sop-context-routing.md](architecture/sop-context-routing.md)、[business/wf-sop-task-lifecycle.md](business/wf-sop-task-lifecycle.md)、[contracts/api-reference.md](contracts/api-reference.md)、[contracts/error-codes.md](contracts/error-codes.md)、[operations/runbook-and-observability.md](operations/runbook-and-observability.md) 等 |
| `.wally/scripts/create_task.py` | [architecture/task-factory.md](architecture/task-factory.md)、[business/domain-models/sop-task-artifacts.md](business/domain-models/sop-task-artifacts.md) |
| `.claude/.codebuddy/.codex/.cursor` hooks（`_token_common.py`、`*_token_collect.py`） | [architecture/token-collection-pipeline.md](architecture/token-collection-pipeline.md)、[integrations/downstream/ide-session-stores.md](integrations/downstream/ide-session-stores.md)、[integrations/downstream/git-cli.md](integrations/downstream/git-cli.md) |
| `.codebuddy/.claude/.codex` scripts（`token_report.py`） | [architecture/token-collection-pipeline.md](architecture/token-collection-pipeline.md)、[operations/runbook-and-observability.md](operations/runbook-and-observability.md) |
| 8 客户端 settings/hooks JSON、rules、skills | [architecture/multi-client-distribution.md](architecture/multi-client-distribution.md)、[contracts/configuration.md](contracts/configuration.md) |
| `.wally/versions/3f84e7245abcc75d/**`（core/plans-template/commit） | [business/wf-sop-task-lifecycle.md](business/wf-sop-task-lifecycle.md)、[business/domain-models/sop-task-artifacts.md](business/domain-models/sop-task-artifacts.md) |
| `.wally/config.json`、`.wally/install-state.json` | [contracts/configuration.md](contracts/configuration.md)、[operations/deployment-and-runtime.md](operations/deployment-and-runtime.md) |
| `git-basic.md` | [business/wf-local-repo-basics.md](business/wf-local-repo-basics.md)、[integrations/downstream/remote-git-hosting.md](integrations/downstream/remote-git-hosting.md) |
| `git-branch.md` | [business/wf-branch-collaboration.md](business/wf-branch-collaboration.md) |
| `git-lfs.md` + `img/lfs.png` | [business/wf-lfs-large-files.md](business/wf-lfs-large-files.md) |
| `git-submodule.md` | [business/wf-submodule-management.md](business/wf-submodule-management.md) |
| `git-remote.md` | [business/wf-remote-migration.md](business/wf-remote-migration.md) |
| `AGENTS.md`（+CLAUDE/CODEBUDDY 链接）、`readme.md`、`LICENSE`、`.gitignore` | [overview/business-architecture.md](overview/business-architecture.md)、[architecture/multi-client-distribution.md](architecture/multi-client-distribution.md)、[operations/boundary.md](operations/boundary.md)、[contracts/configuration.md](contracts/configuration.md) |

## SOP 外部权威页（不在 codewiki 管理页集合，仅链接）

| 路径 | 用途 |
|---|---|
| [apis/index.md](apis/index.md)、[apis/_template.md](apis/_template.md) | SOP API 契约规范模板 |
| [sqls/README.md](sqls/README.md) | 数据库/SQL 文档规范 |
| [unittest/unittest.md](unittest/unittest.md) | 单测规范（版本/分层/TDD/覆盖率/Mock） |
| [integration_test/integration_test.md](integration_test/integration_test.md) | IT 执行与证据规范 |
| [devops/env.md](devops/env.md)、[devops/test-env-deploy.md](devops/test-env-deploy.md) | 环境与测试部署规范 |

排除理由：以上属 wally-init SOP 执行规范（`.wally/versions/3f84e7245abcc75d/core/knowledge.md` 约定 codewiki 只链接不复写），不纳入 `pageOrder`/G1 双射统计。