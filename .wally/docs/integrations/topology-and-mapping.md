---
kind: mapping
scope: topology-and-mapping
status: draft
origin: generated
source_paths: [.claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .codex/hooks/codex_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codebuddy/scripts/token_report.py, .wally/scripts/sop_context.py]
symbols: [normalize_usage, scan_ide, scan_cli, rollup_turns, BRANCH regex, tool_input paths, payload fields, usage invariant]
upstream: [integrations/index.md]
downstream: [integrations/downstream/git-cli.md, integrations/downstream/ide-session-stores.md, business/domain-models/token-store-and-ledgers.md, contracts/api-reference.md]
---

# 拓扑与映射：上游入向 DTO → 中间转换器 → 出向字典键

本页是全仓字段级映射中枢：上游事件/转录字段如何经中间转换器折叠为出向 `token.json` 的 12 键条目，以及钩子 payload 字段如何驱动路由与护栏。

## 映射 1：四客户端入向 usage 字段 → 统一 `usage` 字典

中间转换器 `normalize_usage`（`.claude/hooks/_token_common.py:294-360`），入向拼写按字面核验：

| 出向 Key（统一字典） | CodeBuddy IDE / CLI 入向 | Claude 入向 | Cursor 入向 | 归一规则 |
|---|---|---|---|---|
| `output_tokens` | `output_tokens` / `outputTokens` / `completion_tokens`（`:308-311`） | `message.usage.output_tokens`（转录 schema，`.claude/hooks/claude_token_collect.py:5-8`） | `output_tokens` | 取首个存在者，`as_int` |
| `cache_read_tokens` | `cache_read_input_tokens` / `cache_read_tokens` / `cacheTokens` / `inputTokensDetails[].cached_tokens`（`:313-323`） | `cache_read_input_tokens` | `cache_read_tokens` | 多级回退链 |
| `cache_write_tokens` | `cache_creation_input_tokens` / `cache_creation_tokens` / `cache_write_tokens` / `cachedWriteTokens`（`:325-330`） | `cache_creation_input_tokens` | `cache_write_tokens`（Cursor 拼写） | 同上 |
| `input_tokens` | `input_tokens` / `inputTokens` / `prompt_tokens`（`:331-333`）；缺省时 `= uncached + cache_read + cache_write`（`:338-339`） | `input_tokens` | `input_tokens` | 不变式回填 |
| `uncached_input_tokens` | `uncached_input_tokens` / `cachedMissTokens`；缺省 `= max(0, input - read - write)`（`:335-342`） | —（推导） | — | 推导键 |
| `total_tokens` | `total_tokens` / `totalTokens`；缺省 `= input + output`（`:344-350`） | —（推导） | `total_tokens` | IDE `Tokens` 值优先 |
| `credit` | CodeBuddy 专属（`rawUsage.credit`，CLI 侧 `.codebuddy/hooks/stop_token_collect.py:281-296`） | 无 | 无 | `as_float` |

## 映射 2：会话记录 → token.json 请求条目（12 键）

| 出向键 | IDE 源（`scan_ide` `.codebuddy/hooks/stop_token_collect.py:236-278`） | CLI 源（`scan_cli` `:319-370`） | 转换器 |
|---|---|---|---|
| `request_id` | `requests[].id` | 助手消息 `id` | 直传 |
| `session_id` | 钩子 payload 或转录父目录名（`:400`） | `assistant.sessionId` | 直传 |
| `branch` | git 探测（`git_branch:237-255`） | 同左 | 环境注入 |
| `client` / `source` | 常量 `codebuddy` / `ide_index` | `codebuddy` / `cli_jsonl` | 分支标签 |
| `transcript_path` | `str(path)` | 同左 | 直传 |
| `started_at` | `requests[].startedAt` | `assistant.timestamp` | 直传 |
| `prompt` | `ide_prompt`（消息 refs 上溯 + `clean_prompt` 剥 `<user_query>`/`<system-reminder>`，`:168-179,227-233`） | `cli_user_message` 沿 `parentId` 上溯（`:299-316`） | 清洗器 |
| `model` | `extra.modelName/modelId`（`:211-224`） | `providerData.requestModelName/Id/model`（`:349-355`） | 回退链 |
| `usage` | `normalize_usage(requests[].usage)` | `normalize_usage(cli_usage(...))` | 映射 1 |

回写端对称转换：`token_report.py` 的 `rollup_turns`（`:195-230`）把 12 键条目按回合折叠（Cursor 单条、Codex 按 `root_turn_id`、CodeBuddy 同会话连续同 prompt 聚合 `_same_codebuddy_run:185-192`）→ `render`（`:278-365`）产出 13 列表格行。

## 映射 3：钩子 payload → 路由决策

| 入向 payload 字段 | 消费点（锚） | 出向效果 |
|---|---|---|
| `tool_name` | `tool_kind`（`.wally/scripts/sop_context.py:201-207`） | 归类 shell/edit/other；仅 edit 进入护栏 |
| `tool_input{file_path,filePath,path,command,patch,input}` | `check_tool:379-383` | 路径提取 + `*** Add/Update/Move File:` 补丁头正则 |
| `cwd` | 采集器 `main`（`.codebuddy/hooks/stop_token_collect.py:375-380`） | `find_repo` 起点 |
| `session_id` / `transcript_path` | `resolve_transcript:103-151` | 会话定位与信任根校验 |
| `prompt` | `accept_confirmation:348-352` | `CONFIRM SOP <hex12>` 逐字匹配 |
| `workspace_roots[]` | `.cursor/hooks/cursor_token_collect.py:127-140` | 多根工作区仓库候选 |

## 映射 4：文件路径 → 文档路由（fileToDocs 消费面）

`.wally/versions/3f84e7245abcc75d/core/knowledge.md:5` 定义 `fileToDocs` 为影响提示；`.wally/scripts/sop_context.py:19-21` 的三正则（BRANCH/RULES/PHASE）与 `.claude/hooks/_token_common.py:280`、`.codebuddy/scripts/token_report.py:100` 的 `Branch` 正则共享同一入向源文件（`00-overview.md` 表格），是「一格式多消费者」的映射样本（联动清单见 [模块依赖矩阵](../architecture/module-dep-matrix.md) 高扇入节）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `normalize_usage` 回退链增删 | 本页映射 1、[IDE 会话存储契约](downstream/ide-session-stores.md) 读侧表、[Token 存储与账本](../business/domain-models/token-store-and-ledgers.md) 不变式、四份拷贝 | 构造最简 payload 断言不变式 `input=uncached+read+write` |
| `rollup_turns` 分组键 | 本页映射 2、报告 13 列（`.codebuddy/scripts/token_report.py:346-352`）、`gates` 的回合口径 | 混合客户端 fixture 跑报告核对行数 |
| payload 字段扩展 | 映射 3、`check_tool` 提取键、[API 参考](../contracts/api-reference.md) | 最小 payload 走钩子 |

上游拓扑见 [集成总览](index.md)；三个下游系统的完整键表见各自契约页。
