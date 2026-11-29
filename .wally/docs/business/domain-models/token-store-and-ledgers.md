---
kind: domain-model
scope: token-store-and-ledgers
status: draft
origin: generated
source_paths: [.claude/hooks/_token_common.py, .codebuddy/scripts/token_report.py, .wally/scripts/sop_context.py, .wally/install-state.json, .wally/config.json, .gitignore]
symbols: [token.json, token_claims.json, sop-confirmations.json, install-state.json, config.json, requests, usage, collection, claims, pending, approved]
upstream: [business/index.md, architecture/token-collection-pipeline.md]
downstream: [integrations/downstream/ide-session-stores.md, contracts/configuration.md, operations/runbook-and-observability.md]
---

# 领域模型：Token 存储与三本状态账

Token 计量域的全部持久化实体：一本入库排除的用量台账（token.json）、一本跨分支认领账（token_claims.json）、一本临时授权账（sop-confirmations.json），外加两份全局配置实体（install-state.json、config.json）。前两者字段契约见 `.claude/hooks/_token_common.py:22-45`（store 文档字符串），写入路径与排除规则见 [IDE 会话存储下游契约](../../integrations/downstream/ide-session-stores.md)。

## 实体关系

```mermaid
erDiagram
    REQUEST ||--|| USAGE : "12键请求条目"
    STORE ||--|{ REQUEST : "requests[]"
    STORE ||--o| COLLECTION : "采集健康"
    LEDGER ||--|{ CLAIM : "request_id归属"
    CONFIRM ||--|{ PENDING : "待确认"
    CONFIRM ||--|{ APPROVED : "已确认(scope指纹)"
    REQUEST ||..|| CLAIM : "先到先得仲裁"
```

## token.json 字段字典（含 Writer/Reader）

| 字段（契约锚） | 类型 | Writer | Reader |
|---|---|---|---|
| `version` | 恒 `1`（`.claude/hooks/_token_common.py:532`） | `merge_store` | `load_store`（`.claude/hooks/_token_common.py:456-463`）、`.codebuddy/scripts/token_report.py:461-467` |
| `updated_at` | iso8601 秒精度（`:534`） | 同上 | 报告快照注记 |
| `requests[].request_id` | str，唯一键（`:28`） | 采集器按客户端 ID 填 | 去重合并 `:492-516`；认领仲裁 `:652` |
| `requests[].session_id / branch / client / source / transcript_path / started_at / prompt / model` | str/数值（`:29-37`） | 采集器 | 报告分组（`rollup_turns:195-230`） |
| `requests[].usage{input_tokens, uncached_input_tokens, cache_read_tokens, cache_write_tokens, output_tokens, total_tokens, credit}` | int/float（`:38-44`） | `normalize_usage:294-360` | 报告 13 列 + 不变式校验 |
| `collection.codex.sessions{}` | dict（`:528-531` 保留合并） | Codex 采集器 | `render_health:368-399` 状态注记 |

不变式：`input = uncached + cache_read + cache_write`、`total = input + output`（`normalize_usage:297-303` 与 `merge_cumulative_usage:372-374` 双处维护）。排除面：`/.wally/plans/**/token.json` 与 tmp（`.gitignore:7-8`）；禁止提交原始台账（`.wally/versions/3f84e7245abcc75d/core/gates.md:48`，另经 `.codebuddy/scripts/token_report.py:356` 报告脚注转述）。

## 两本状态账字段字典

**token_claims.json**（`~/.wally/wally-init/`，`WALLY_TOKEN_CLAIMS` 可重定向 `.claude/hooks/_token_common.py:551-553`）：

| 字段 | 语义 | 维护方 |
|---|---|---|
| `claims{request_id -> task 绝对路径}` | 归属仲裁表，插入序即 LRU 序（`:583-588` pop+re-insert） | `record_claims:571-603`，上限 `MAX_CLAIMS=5000`（`:69`） |
| `version/updated_at` | 同 token.json 风格 | 同上 |

存在理由：分支切换会隐藏已完成任务的目录，兄弟台账扫描失效后由仓库外账本继续仲裁（`:65-68`、`foreign_ids:613-636`）。

**sop-confirmations.json**（`.wally/local/`，整目录不入库 `.gitignore:3`）：

| 字段（校验锚 `.wally/scripts/sop_context.py:293-308`） | 语义 |
|---|---|
| `pending{scope -> {scope, fingerprint, checkpoint, reason, token}}` | 待确认例外；scope 为 `[branch, task, core, phase, checkpoint]` JSON（`:287`），fingerprint 为证据 SHA256（`:288`） |
| `approved{scope -> fingerprint}` | 已通过 `CONFIRM SOP <hex12>` 的例外；重放需指纹一致（`:360-362`） |

写入原子性：`save_confirmation_state`（`:311-322`）tmp + replace + finally 清理，兼容 Python 3.7。

## 全局配置实体

| 实体 | 关键字段 | 消费方 |
|---|---|---|
| `.wally/install-state.json` | `revision`（16 hex，`:4`）、`schema:2`、`steps:6`、`clients[]`（`:16-25`）、`managed_files` 哈希（`:27-52`）、`translation_sources`（`:53`，须为空才可建任务 `.wally/scripts/create_task.py:84-85`） | 任务工厂前置校验、[多客户端分发](../../architecture/multi-client-distribution.md) |
| `.wally/config.json` | `deploy/it` 方法 + `readiness: pending` + 4 条 `gaps`（`:1-21`） | 工厂快照、[WF-1](../../business/wf-sop-task-lifecycle.md) 的 04/05 预判 |

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| usage 字典增字段 | `normalize_usage`、`merge_cumulative_usage`、`token_report.py` 的 totals 初始化 `:281-290` 与表列 `:346-352` | 构造含新字段的记录跑报告不丢列 |
| claims 上限或路径 | `MAX_CLAIMS:69`、`claim_ledger_path:551-553`、四份 `_token_common.py` 拷贝 | 两任务串行写 5001 条验证裁剪 |
| 确认账 pending 字段 | `.wally/scripts/sop_context.py:301-305` 必填校验、`require_confirmation`（`.wally/scripts/sop_context.py:325-345`）提示串 | 非法 JSON 触发 ValueError 并阻断 |
| `.gitignore` 排除面 | token.json/tmp/local 三条规则与 [部署运行时](../../operations/deployment-and-runtime.md) 目录树 | `git status --ignored` 抽查 |

实体的产生与合并过程见 [Token 采集管线](../../architecture/token-collection-pipeline.md)；读侧黑盒字段见 [IDE 会话存储契约](../../integrations/downstream/ide-session-stores.md)；观测入口见 [Runbook](../../operations/runbook-and-observability.md)。
