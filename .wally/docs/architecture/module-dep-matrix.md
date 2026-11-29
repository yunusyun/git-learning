---
kind: panorama
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/scripts/create_task.py, .claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codebuddy/scripts/token_report.py, .claude/settings.json, .codebuddy/settings.json, .codex/hooks.json, .cursor/hooks.json, AGENTS.md, .wally/install-state.json]
symbols: [dependsOn, usedBy, high fan-in, cycle check, repo_deps]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [architecture/sop-context-routing.md, architecture/task-factory.md, architecture/token-collection-pipeline.md, architecture/multi-client-distribution.md]
---

# 模块依赖矩阵：依赖边、扇入与环检测

依赖边全部来自真实 import / subprocess 调用 / 文件读写，可按锚点复核。单仓模式（`workspaceMode: single-repo`），无跨仓边（`repo_deps` 为空集——见矩阵末节）。

## 模块级依赖边（dependsOn）

| 模块（源码锚） | dependsOn | 边类型（证据） |
|---|---|---|
| `.wally/scripts/sop_context.py` | `.wally/core/entry.md`、`.wally/plans/*/00-overview.md`、`.wally/versions/<rev>/core/*`、`.wally/profiles/project.md`、`.wally/rules/`、`.wally/local/sop-confirmations.json`、`create_task`（import） | 文件读（`:88,98-169`）+ 确认账读写（`:293-322`）+ `from create_task import method_configured`（`:8`） |
| `.wally/scripts/create_task.py` | `.wally/install-state.json`、`.wally/config.json`、`.wally/versions/<rev>/plans-template/`、`.wally/profiles/project.md` | 文件读（`:83,28,105,109`） |
| `.codebuddy/hooks/stop_token_collect.py` | `_token_common`（同目录） | import（`:43-56`） |
| `.claude/hooks/claude_token_collect.py`、`.cursor/hooks/cursor_token_collect.py`、`.codex/hooks/codex_token_collect.py` | 各自 `_token_common` | import（如 `.claude/hooks/claude_token_collect.py:20-34`） |
| 各 `_token_common.py` | git 二进制（subprocess）、token.json、claims 账本、调试日志 | subprocess（`:237-255`）+ 文件写（`:444-449`） |
| `.codebuddy/scripts/token_report.py`（三入口） | token.json、00-overview.md、`.codex/hooks/codex_token_collect.py`（refresh 子进程） | 文件读写（`:417-427,457-472`）+ subprocess（`:402-414`） |
| 8 个客户端 settings/hooks JSON | `.wally/scripts/sop_context.py`、各采集器 | 命令行接线（`.codebuddy/settings.json:6,22,33` 等） |
| `AGENTS.md` 三联 + rules 副本 | 无（纯文档，被 Agent/分发层引用） | — |

## 高扇入底座（usedBy）

| 底座 | 扇入（usedBy） | 消费形态 |
|---|---|---|
| `.claude/hooks/_token_common.py`（代表四拷贝） | 4 采集器 + 间接 1 报告器 | `sync_task_store`/`normalize_usage`/`install_deadline` 等符号 import（`.codebuddy/hooks/stop_token_collect.py:43-56`） |
| `.wally/plans/<task>/00-overview.md` 结构约定 | `.wally/scripts/sop_context.py:19-21`（路由正则）、`.claude/hooks/_token_common.py:280`（任务定位）、`.codebuddy/scripts/token_report.py:100`（overview 查找）——三处同款 `Branch` 正则 | 高扇入契约：改表结构三处联动 |
| `.wally/install-state.json` | `.wally/scripts/create_task.py:83-90`（校验）、分发页（clients 清单）、boundary 快照 | 安装指纹 |
| `AGENTS.md` | `.github/copilot-instructions.md`、`.cursor/rules/wally-sop.mdc:5`、`.windsurf/rules/wally-sop.md`、`.agent/rules/wally-sop.md`（同源 entry 文本）、根级 `CLAUDE.md`/`CODEBUDDY.md` 符号链接 | 规则分发 |

## 环检测

import 级：`sop_context.py → create_task`（单向，`create_task` 不回引）。文件级读写：`token_report.py → token.json ← collectors`（共享存储、无代码环）。**结论：依赖图无环**（`.wally/scripts/create_task.py:8` 无 import；`_token_common.py` 显式禁止 import 采集器——`:15-16` "never import from a collector"，环被设计性阻断）。

## 跨仓依赖边（repo_deps）

单仓工作区，跨仓边集合为空。唯一的仓外交互为外部黑盒（git 二进制、IDE 会话存储、远程托管平台、wally-open-cli 服务），按 [边界快照](../operations/boundary.md) 黑盒清单归档，不计入 `repo_deps`（无 `repo/path:line` 形式的真实跨仓代码证据，依规范零占位边）。

## 修改传播提示（矩阵使用法）

改任一高扇入底座前，先查 usedBy 列：`00-overview.md` 结构变更必须三正则联动（详见 [SOP 任务工件模型](../business/domain-models/sop-task-artifacts.md)）；`_token_common.py` 变更必须四拷贝同步（[Token 采集管线](token-collection-pipeline.md)）；`AGENTS.md` 变更必须四处 entry 副本对账（[多客户端分发](multi-client-distribution.md)）。

组件分层视图见 [架构索引](index.md)；依赖边驱动的调用全景见 [调用链全景](../overview/callchain-panorama.md)。
