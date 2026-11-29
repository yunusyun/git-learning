---
kind: component
scope: token-collection-pipeline
status: draft
origin: generated
source_paths: [.claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .wally/versions/3f84e7245abcc75d/core/gates.md]
symbols: [sync_task_store, merge_store, foreign_ids, record_claims, normalize_usage, merge_cumulative_usage, install_deadline, read_stdin_json, find_task_dir, token_work_disabled, rollup_turns, patch_overview, render_health]
upstream: [overview/callchain-panorama.md, architecture/index.md]
downstream: [integrations/downstream/ide-session-stores.md, integrations/topology-and-mapping.md, business/domain-models/token-store-and-ledgers.md, operations/runbook-and-observability.md]
---

# Token 采集管线（事件驱动 Worker + 存储底座）

事件驱动的异步采集组件群：四家 IDE/CLI 客户端钩子在会话生命周期事件上被拉起，把已完成请求的用量增量合并进当前 SOP 任务的 `token.json` 台账；Commit 阶段再由 `token_report.py` 汇总回写 00-overview。共享逻辑全部下沉在 `_token_common.py`（四份逐字节一致的拷贝分别位于 `.claude/hooks/`、`.codebuddy/hooks/`、`.codex/hooks/`、`.cursor/hooks/`，文档字符串 `.claude/hooks/_token_common.py:4-15` 说明这是防并发漂移的单模块策略，必须 stdlib-only 且不得反向 import 采集器）。

## 硬时限纪律（钩子 3 秒预算）

采集器是 IDE 宿主的 Stop/PreToolUse 钩子，宿主超时 3s（`.claude/hooks/_token_common.py:79-80`）。底座提供的四道保险（`:81-84` 常量表）：

| 保险 | 符号（行号） | 行为 |
|---|---|---|
| SIGALRM 自杀 | `install_deadline` `.claude/hooks/_token_common.py:112-140`（2.5s `os._exit(0)`） | 卡死进程被硬杀，宿主不会 SIGKILL 到写一半 |
| 非阻塞 stdin | `read_stdin_json` `:153-193`（0.8s select 轮询） | 宿主写完 JSON 不关管道时也能解析完整对象即返回 |
| 限时 flock | `file_lock` `:397-441`（0.4s `LOCK_EX\|LOCK_NB`，超时抛 `LockTimeout`） | 写锁争用直接放弃本次合并 |
| git 限时 | `git_branch` `:237-255`（1s 超时，`symbolic-ref` 优先、`branch --show-current` 兜底） | 分支探测永不阻塞 |

放弃是安全的：采集为增量幂等设计，下一个事件重试即可（`:17-20` 模块注释）。`.codebuddy/hooks/stop_token_collect.py:426-430` 与 `.claude/hooks/claude_token_collect.py` 同样把所有异常吞进 `/tmp/wally_debug/` 日志并 `sys.exit(0)`。

## 归一化与合并核心（对称契约）

`normalize_usage`（`.claude/hooks/_token_common.py:294-360`）是四客户端入向字段的统一折叠器：`output_tokens|outputTokens|completion_tokens` → `output_tokens`；`cache_read_input_tokens|cache_read_tokens|cacheTokens|inputTokensDetails[].cached_tokens` → `cache_read_tokens`；`cache_creation_input_tokens|cache_write_tokens|cachedWriteTokens` → `cache_write_tokens`；不变式 `input = uncached + cache_read + cache_write`、`total = input + output`（`:297-303` 注释）。Cursor 的整回合累计计数用 `merge_cumulative_usage`（`:363-393`）按元素最大值合并——累加会导致翻倍，最大值在乱序事件下收敛于最终值。

`sync_task_store`（`:639-666`）是全部采集器的唯一写入口：

```text
collector main() -> sync_task_store(repo, task_dir, incoming)
  ├─ ids = {request_id...} :652
  ├─ foreign_ids(repo, task_dir, ids) :613-636  # 同窗多任务防串账
  │    ├─ 扫 .wally/plans/*/token.json 兄弟存储 :627-632
  │    └─ 查 ~/.wally/wally-init/token_claims.json 认领账本 :633-635
  ├─ mine = incoming - foreign :654
  ├─ merge_store(task_dir/token.json, mine, usage_merger?) :466-541
  │    ├─ file_lock("store:<abs path>") :485
  │    ├─ 按 request_id 去重合并 :492-516（保留首见 branch :507-508）
  │    └─ write_json 原子替换 :444-449（tmp + os.replace）
  └─ record_claims(task_dir, mine 的 ids) :571-603  # MAX_CLAIMS=5000 LRU 裁剪 :587-588
```

任务定位前置链：`find_repo`（`:210-220`，向上找 `.wally` 目录）→ `token_work_disabled`（`:223-234`，main/master/release* 分支直接停采）→ `find_task_dir`（`:258-291`，按 overview 分支正则匹配 + mtime 最新优先，剩余预算 <0.15s 中断扫描 `:267-270`）。

## 四客户端采集器差异

| 采集器 | 触发事件（配置文件） | 会话源 | 记录 source 标签 |
|---|---|---|---|
| `.codebuddy/hooks/stop_token_collect.py:373-422` | Stop（`.codebuddy/settings.json:3-13`） | IDE `index.json`（`scan_ide` `:236-278`）或 CLI jsonl（`scan_cli` `:319-370`）；信任根 `:69-100` 拒绝 Bugbot config-dir | `ide_index` / `cli_jsonl` |
| `.claude/hooks/claude_token_collect.py:1-11` | Stop（`.claude/settings.json:3-13`） | `~/.claude/projects` 下 JSONL 转录（`CLAUDE_CONFIG_DIR` 可覆盖 `:32-42`） | Claude 记录带 `client: claude` |
| `.cursor/hooks/cursor_token_collect.py` | beforeSubmitPrompt/afterAgentResponse/stop（`.cursor/hooks.json:2-17`） | 宿主 payload + 会话 stage 文件（`read_stage` `:110-117`）；多根工作区候选 `:127-140` | `generation` 回合语义 |
| `.codex/hooks/codex_token_collect.py:1-38` | 6 类事件（`.codex/hooks.json`）；状态目录 `WALLY_CODEX_STATE_DIR` `:42` | sqlite 会话库；`token_usage_record` 为唯一计量源、`token_count` 仅诊断（docstring `:4-6`） | `codex` + agent_kind/agent_type |

## 汇总与回写（token_report.py）

`.codebuddy/scripts/token_report.py`（`.claude/scripts/`、`.codex/scripts/` 为同源拷贝，`:35-36` 注释说明为何不共享 import）在 Commit 准备期运行：`find_overview`（`:91-106`）按分支定位任务 → `refresh_codex`（`:402-414`，10s 超时）刷新 Codex 记录 → `rollup_turns`（`:195-230`）把每请求台账折叠为每用户回合一行（Cursor 回合不求和、Codex 按 `root_turn_id` 分组求和、CodeBuddy 按同会话连续同 prompt 聚合 `:185-192`）→ `render`（`:278-365`）生成 13 列 Markdown 表与 `render_health`（`:368-399`）采集健康注记 → `patch_overview`（`:417-427`）在 `TOKEN_USAGE_START/END` 标记（`:31-32`）间整体替换。`.wally/versions/3f84e7245abcc75d/core/gates.md:35-38` 规定 Commit 前必须主动运行对应入口且检查结果；`.wally/versions/3f84e7245abcc75d/core/gates.md:48` 禁止提交原始 token.json。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `_token_common.py` 任一函数 | 其余三份逐字节拷贝（`.codebuddy/hooks/_token_common.py`、`.codex/hooks/_token_common.py`、`.cursor/hooks/_token_common.py`） | 四目录 `diff` 必须为空 |
| `normalize_usage` 字段映射 | 上游 IDE 字段拼写（外部黑盒，仅观测）、[topology 映射表](../integrations/topology-and-mapping.md)、`token_report.py` 的 `_merge_turn` `:233-275` | 构造含 cache 字段的最小 payload 走 `sync_task_store` 断言不变式 |
| token.json schema（`:22-45`） | `token_report.py` 全部读取点、[Token 存储与账本模型](../business/domain-models/token-store-and-ledgers.md) | 删掉 collection 字段跑报告，确认不炸且健康注记降级 |
| `token_work_disabled` 分支黑名单 `:223-234` | `.codebuddy/scripts/token_report.py:58-62` 同名函数 | 在 main 分支跑报告应 `[SKIP]` 退出 0 |
| HOOK_DEADLINE 等时限常量 `:81-84` | 宿主 settings 里的 `timeout: 3`（见 [多客户端分发](multi-client-distribution.md)） | 人为锁住 token.json 0.5s 验证放弃合并而非挂起 |

出向存储与 IDE 会话黑盒的键级契约见 [IDE 会话存储下游契约](../integrations/downstream/ide-session-stores.md)；运维排障决策树见 [Runbook 与可观测性](../operations/runbook-and-observability.md)；全景见 [调用链全景](../overview/callchain-panorama.md)。
