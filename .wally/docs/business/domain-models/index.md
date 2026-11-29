---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [.wally/versions/3f84e7245abcc75d/plans-template/00-overview.md, .wally/config.json, .wally/install-state.json, .claude/hooks/_token_common.py, .wally/scripts/sop_context.py]
symbols: [sop-task-artifacts, token-store-and-ledgers, execution.json, token.json, claims, confirmations]
upstream: [business/index.md, INDEX.md]
downstream: [business/domain-models/sop-task-artifacts.md, business/domain-models/token-store-and-ledgers.md]
---

# 领域模型索引

本仓全部持久化实体为文件型（无数据库）；两个实体族：

| 实体族 | 实体 | Writer/Reader 概览 | 详情页 |
|---|---|---|---|
| SOP 任务工件 | 任务目录（00-overview 6 区块 + 01..06 工件 + execution.json） | 工厂创建 / 路由与报告读取 | [sop-task-artifacts.md](sop-task-artifacts.md) |
| Token 存储与状态账 | token.json、token_claims.json、sop-confirmations.json + 全局配置（install-state.json、config.json） | 采集器写 / 报告器读；确认账由路由引擎读写 | [token-store-and-ledgers.md](token-store-and-ledgers.md) |

选路：改任务模板或 Meta 表结构 → 前者；改 usage 字典、账本路径或确认状态 → 后者。两族的写路径原子性约定一致（tmp + `os.replace`，`.claude/hooks/_token_common.py:444-449` 与 `.wally/scripts/sop_context.py:311-322`）。

上游流程见 [业务流程总表](../index.md)；字段读写的拓扑映射见 [拓扑与映射](../../integrations/topology-and-mapping.md)。
