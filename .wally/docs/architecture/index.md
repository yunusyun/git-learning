---
kind: panorama
scope: architecture-index
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/scripts/create_task.py, .claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codebuddy/scripts/token_report.py, AGENTS.md]
symbols: [sop-context-routing, task-factory, token-collection-pipeline, multi-client-distribution, tier-3 tools]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/sop-context-routing.md, architecture/task-factory.md, architecture/token-collection-pipeline.md, architecture/multi-client-distribution.md, architecture/module-dep-matrix.md]
---

# 架构索引：多态组件总表

本仓代码按多态组件分类（判定依据：无 HTTP 面、事件驱动钩子、纯 stdlib 脚本）。四个一级组件各有独立深潜页；Tier 3 轻量工具归档于此。

## 组件总表（Tier 1/2）

| 组件 | 类型 | 核心入口（源码锚） | 深潜页 |
|---|---|---|---|
| SOP 路由与确认引擎 | 核心引擎 | `.wally/scripts/sop_context.py:394`（`main`） | [sop-context-routing.md](sop-context-routing.md) |
| 任务工厂 | 核心引擎 | `.wally/scripts/create_task.py:164`（`main`） | [task-factory.md](task-factory.md) |
| Token 采集管线 | 定时与异步 Worker（事件驱动） | `.codebuddy/hooks/stop_token_collect.py:373`（`main`）等四采集器 + `.claude/hooks/_token_common.py:639`（`sync_task_store`） | [token-collection-pipeline.md](token-collection-pipeline.md) |
| 多客户端分发包 | UI/CLI 接线层 | `.claude/settings.json:1`、`.codebuddy/settings.json:1`、`.codex/hooks.json:1`、`.cursor/hooks.json:1` | [multi-client-distribution.md](multi-client-distribution.md) |

无 API 服务组件（全仓零路由注册、零 socket import）；无 DAO/ORM 组件（持久化全部为 JSON/Markdown 文件，字段字典归入领域模型层）。

## Tier 3 轻量工具归档

| 工具 | 位置 | 用途 | 说明 |
|---|---|---|---|
| token 报告器 | `.codebuddy/scripts/token_report.py`、`.claude/scripts/token_report.py`、`.codex/scripts/token_report.py`（同源三入口） | Commit 前汇总回写 00-overview | 逻辑并入 [token-collection-pipeline.md](token-collection-pipeline.md) 第 5 节，不单独立页 |
| Codex 采集器 | `.codex/hooks/codex_token_collect.py`（614 行，sqlite 读侧） | Codex 会话用量采集 | 与共享底座一起在管线页统一描述 |
| 根指令三联 | `AGENTS.md` + `CLAUDE.md`/`CODEBUDDY.md` 符号链接 | 请求分类与 SOP 入口 | 分发页第 1 节 |
| 确认状态簿读写 | `.wally/scripts/sop_context.py:293-322` | pending/approved 持久化 | 路由引擎页第 2 节 |

## 源码目录映射对账

| 源码目录/文件 | 归属组件或去向 |
|---|---|
| `.wally/scripts/` | 路由引擎 + 任务工厂 |
| `.wally/core/`、`.wally/versions/`、`.wally/rules/`、`.wally/profiles/`、`.wally/review.md`、`.wally/config.json`、`.wally/install-state.json` | 规则体系：路由/工厂消费，模型与配置页归档 |
| `.claude/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/`、`.agent/`、`.github/`、`.agents/` | 分发包 + 采集管线 |
| 根 `git-*.md`、`img/`、`readme.md` | 内容层：业务流（[business/index](../business/index.md)）与边界页 |
| `.wally/docs/`（apis/sqls/unittest/integration_test/devops + 本知识库） | 外部权威页 + codewiki 管理页，见 [INDEX](../INDEX.md) |

未映射源码目录 = 0（对账明细见 [模块依赖矩阵](module-dep-matrix.md) 与 [边界快照](../operations/boundary.md)）。

## 组件装配全景

```mermaid
graph TB
    subgraph clients["IDE 客户端 (8家)"]
        A["settings/hooks 接线"]
    end
    subgraph engine["SOP 引擎"]
        B["sop_context.py 路由+确认"]
        C["create_task.py 工厂"]
    end
    subgraph collect["采集管线"]
        D["4x collector"]
        E["_token_common 底座"]
        F["token_report.py"]
    end
    subgraph store["文件系统账本"]
        G[".wally/plans/<task>/"]
        H["claims + confirmations"]
    end
    A --> B
    A --> D
    B --> C
    B --> G
    C --> G
    D --> E
    E --> G
    E --> H
    F --> G
```

各组件间的依赖边与扇入统计见 [模块依赖矩阵](module-dep-matrix.md)；由组件支撑的业务闭环见 [业务流程总表](../business/index.md)。
