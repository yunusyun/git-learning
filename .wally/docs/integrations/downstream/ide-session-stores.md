---
kind: downstream-contract
scope: ide-session-stores
status: draft
origin: generated
source_paths: [.claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .gitignore]
symbols: [token.json, token_claims.json, sop-confirmations.json, IDE_DATA_ROOTS, trusted_roots, transcript_path, collection, debug log]
upstream: [integrations/index.md, architecture/token-collection-pipeline.md]
downstream: [business/domain-models/token-store-and-ledgers.md, operations/deployment-and-runtime.md, operations/runbook-and-observability.md]
---

# 下游契约：IDE 会话存储与文件系统账本

出向下游是纯文件系统交互（无网络）：读侧为各客户端会话转录（外部黑盒，字段拼写仅可观测），写侧为仓库内任务台账 + 仓库外两个账本 + 一个调试日志。所有写入走限时锁 + 原子替换（`write_json`：tmp + `os.replace`，`.claude/hooks/_token_common.py:444-449`）。

## 写侧目的地全量表（请求字典 Key 展开）

| 目的地 | 写入方（源码锚） | 完整写入 Key | 生命周期 |
|---|---|---|---|
| `.wally/plans/<task>/token.json`（仓库内台账） | `merge_store` `.claude/hooks/_token_common.py:466-541` | 顶层 `version:1`、`updated_at`、`requests[]`、可选 `collection`；request 条目 12 键：`request_id`、`session_id`、`branch`、`client`、`source`、`transcript_path`、`started_at`、`prompt`、`model`、`usage{input_tokens,uncached_input_tokens,cache_read_tokens,cache_write_tokens,output_tokens,total_tokens,credit}`（store 契约 `:22-45`） | 随任务目录存续；`.gitignore:7-8` 排除 `/.wally/plans/**/token.json` 及 tmp，永不入库 |
| `~/.wally/wally-init/token_claims.json`（认领账本） | `record_claims` `:571-603` | `version:1`、`updated_at`、`claims{request_id -> task_abs_path}`；`MAX_CLAIMS=5000` 按插入序 LRU 裁剪 `:587-588` | 跨分支存续（分支切换隐藏任务目录后仍可仲裁归属，`:65-68` 注释）；`WALLY_TOKEN_CLAIMS` 环境变量可重定向 `:551-553` |
| `/tmp/wally_debug/stop_token_collect.log`（调试日志） | `log` `:93-103` | 逐行 `[YYYY-MM-DD HH:MM:SS] <message>` | 临时诊断；锁文件 `token-<sha256前16>.lock` 同目录 `:404-406` |
| `.wally/local/sop-confirmations.json`（确认状态簿） | `save_confirmation_state` `.wally/scripts/sop_context.py:311-322` | `pending{scope -> {scope,fingerprint,checkpoint,reason,token}}`、`approved{scope -> fingerprint}`（`:293-308` 校验） | 临时授权状态；原子写 + 唯一 token；`/.wally/local/` 整目录被 `.gitignore:3` 排除 |
| `<task>/00-overview.md` 的 TOKEN_USAGE 区块 | `patch_overview` `.codebuddy/scripts/token_report.py:417-427` | 在 `<!-- TOKEN_USAGE_START/END -->` 标记（`:31-32`）间整体替换：13 列表 + Total 行 + 健康注记 | 每次报告运行重写；标记缺失抛 `RuntimeError`（`:423`） |

## 读侧来源（外部黑盒，观测到的字段面）

| 来源 | 读取方 | 关键入向 Key（逐字核验） | 信任边界 |
|---|---|---|---|
| CodeBuddy IDE `index.json` | `scan_ide` `.codebuddy/hooks/stop_token_collect.py:236-278` | `messages[]{id,role}`、`requests[]{id,usage,startedAt,messages[]}`、消息文件 `messages/<id>.json` 的 `message.content`、`extra.modelName/modelId` | 信任根 `:69-100`：`~/.codebuddy/projects` + `IDE_DATA_ROOTS`（macOS/Linux/Windows 三套 `:58-62`）+ `CODEBUDDY_EXTENSION_DATA`；显式拒绝 `.bugbot` 与 `codebuddy-config-dir`（`:90-100`） |
| CodeBuddy CLI `*.jsonl` | `scan_cli` `:319-370` | 逐行 JSON 消息：`role`、`id`、`parentId`、`sessionId`、`timestamp`、`content`、`providerData{requestModelName,requestModelId,model,usage,rawUsage{credit}}` | 同上信任根；用户回溯 `cli_user_message` `:299-316` 沿 `parentId` 上溯跳过 role-less 簿记记录 |
| Claude Code 会话转录 | `.claude/hooks/claude_token_collect.py:1-11` | 助手条目 `message.usage{input_tokens,cache_read_input_tokens,cache_creation_input_tokens,output_tokens}` 与 `requestId`/`message.id` | 信任根 `:32-42`：`~/.claude/projects` + `CLAUDE_CONFIG_DIR/projects` |
| Cursor 会话 payload/stage | `.cursor/hooks/cursor_token_collect.py` | 宿主 payload 的 `model_id`（resolved）与 `model`（legacy slug）（`resolve_model` `:125-128`）、`workspace_roots[]`、`cwd`（`repo_candidates` `:127-140`） | stage 文件按 `generation_id` 读取（`read_stage` `:110-117`）；多根工作区候选序 env → workspace_roots → cwd → getcwd |
| Codex 会话 sqlite | `.codex/hooks/codex_token_collect.py:38-42` | 状态目录 `WALLY_CODEX_STATE_DIR` 覆盖、`CODEX_HOME`（`:299`）；`token_usage_record` 是唯一计量源、`token_count` 仅诊断（docstring `:4-6`） | 仓库外状态；刷新入口 `.codebuddy/scripts/token_report.py:402-414`（`--refresh-task`，10s 超时） |

入向字段到统一 `usage` 字典的折叠规则（`normalize_usage` 全表）见 [拓扑与映射](../topology-and-mapping.md)；字段语义与不变式见 [Token 存储与账本模型](../../business/domain-models/token-store-and-ledgers.md)。

## 一致性与隔离机制

- **并发写**：同一台账的写入方共享 `file_lock("store:<abs>")`（`:485`）；认领账本用 `file_lock("claims:<path>")`（`:581`）。锁超时返回 None/跳过（`:539-541`），调用方不得记认领（`:481-482` 注释）。
- **跨任务防串账**：`foreign_ids`（`:613-636`）以兄弟台账 + 认领账本双重仲裁，先到先得；单聊天窗连续切换任务时保证两个独立 store（`sync_task_store` 模块文档 `:9-11`）。
- **敏感面**：prompt 原文随记录入台账（`prompt` 键），因此 `.gitignore:7` 硬排除 token.json；报告渲染时 `markdown_prompt`（`.codebuddy/scripts/token_report.py:137-147`）做管道符转义与换行折叠防表格注入，Codex/Claude 行不显示 credit（`:320-321`）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| token.json 增删字段 | `token_report.py` 读取点（`load_requests:109-121`、`render:278-365`）、[Token 存储与账本模型](../../business/domain-models/token-store-and-ledgers.md)、`.gitignore` 排除规则 | 旧 schema 文件跑报告确认降级提示 |
| 认领账本路径/上限 | `claim_ledger_path:551-553`、`MAX_CLAIMS:69`、四份 `_token_common.py` 拷贝 | 两任务同窗先后写确认归属不串 |
| 信任根调整（新增客户端目录） | `trusted_roots` / `IDE_DATA_ROOTS` / [配置字典](../../contracts/configuration.md) 环境变量项 | 用 config-dir 伪造 payload 确认被拒且写调试日志 |
| 确认状态簿 schema | `.wally/scripts/sop_context.py:293-308` 校验 + [SOP 路由引擎](../../architecture/sop-context-routing.md) 状态机 | 构造非法 JSON 断言 ValueError |

磁盘目录树契约与 IPC 边界见 [部署与运行时](../../operations/deployment-and-runtime.md)；排障入口见 [Runbook 与可观测性](../../operations/runbook-and-observability.md)；调用总览见 [集成总览](../index.md)。
