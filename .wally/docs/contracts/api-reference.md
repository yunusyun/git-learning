---
kind: api-contract
scope: inbound-entrypoints
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/scripts/create_task.py, .codebuddy/scripts/token_report.py, .codebuddy/hooks/stop_token_collect.py, .claude/settings.json, .codebuddy/settings.json, .codex/hooks.json, .cursor/hooks.json]
symbols: [sop_context.py CLI, --hook payload, hookSpecificOutput, create_task.py CLI, token_report.py CLI, CONFIRM SOP, stdin JSON]
upstream: [INDEX.md, business/index.md, overview/callchain-panorama.md]
downstream: [architecture/sop-context-routing.md, business/wf-sop-task-lifecycle.md, contracts/error-codes.md, contracts/configuration.md]
---

# 入向接口全参考（CLI 入口 + 钩子事件）

本仓无 HTTP/RPC/MCP 服务面；入向接口 = 2 个人工/Agent CLI 入口 + 1 个报告 CLI + 4 家客户端的钩子事件面。全部入口逐一登记如下，无「其余类似」省略。

## CLI 入口 1：SOP 路由与检查点

`python3 .wally/scripts/sop_context.py`（参数表见 `.wally/scripts/sop_context.py:394-401`）：

| 参数 | 取值 / 默认 | 语义 |
|---|---|---|
| `--repo` | 路径，默认 `.` | 仓库根（内部 `resolve()`） |
| `--hook` | flag | 切换钩子模式：stdin 读 JSON、stdout 输出协议 JSON |
| `--checkpoint` | `implement\|deploy\|it` | 检查点核验；有缺口打印 `CONFIRM SOP <token>` 并退出 3（`:416-419`） |
| `--client` | `codex\|codebuddy\|cursor\|claude`，默认 `codex` | 钩子输出的 JSON 形态选择（`:446-460`） |
| `--event` | 事件名，默认 `PreToolUse`（大小写不敏感处理 `:423-424`） | 事件分支路由 |

CLI 退出码：`0` 正常（含「checkpoint ready」）；`1` 路由失败（`:413-415`）；`3` 等待用户确认（`:419`）；钩子兜底恒 0（`:466-473`）。

## CLI 入口 2：任务工厂

`python3 .wally/scripts/create_task.py <name> --branch <branch> [--repo-root .]`（`.wally/scripts/create_task.py:164-173`）：位置参数 `name` 必须形如 `YYYY-MM-DD_title`（`:71-73`），`--branch` 必填且非 main/master/HEAD（`:74-75`）。成功打印 `Created <task> (SOP 2.0 / <revision>)`（`:160`）；失败 `[ERROR] <msg>` 退出 1（`:172-173`）。

## CLI 入口 3：Token 报告

`python3 .codebuddy/scripts/token_report.py [repo] [--branch <b>] [--overview <path>]`（`.codebuddy/scripts/token_report.py:430-435`；`.claude/scripts/` 与 `.codex/scripts/` 为同源入口）。仓库定位链：位置参数 → `CODEBUDDY_PROJECT_DIR` → `CLAUDE_PROJECT_DIR` → `CURSOR_PROJECT_DIR` → `os.getcwd()`（`:437-443`）。输出：`[OK]`（含回合数/请求数/观测 token 数/credit）退出 0；`[SKIP]`（main/release 分支）退出 0；`[ERROR]`（找不到 `.wally` 或 overview）退出 1（`:446-455`）。

## 钩子事件面（stdin JSON → stdout JSON）

入向 payload 字段（`check_tool` 消费 `:369-391`；采集器消费另见各 main）：`tool_name`、`tool_input{file_path|filePath|path, command|patch|input}`、`cwd`、`session_id`、`transcript_path`、`prompt`（UserPromptSubmit 确认接收用，`accept_confirmation:348-352` 匹配 `CONFIRM SOP <hex12>`）。

| 客户端配置（锚） | 事件 → 处理器 | 出向 stdout 契约 |
|---|---|---|
| `.codebuddy/settings.json:3-13` | Stop → `stop_token_collect.py` | 采集器无 stdout 契约，全部静默（退出 0） |
| `.codebuddy/settings.json:14-38` | UserPromptSubmit、PreToolUse → `sop_context.py --hook --client codebuddy` | `{"hookSpecificOutput":{"hookEventName":...,"permissionDecision":"deny","permissionDecisionReason":...}}` 或 `additionalContext`（`.wally/scripts/sop_context.py:455-460`） |
| `.claude/settings.json:3-38` | Stop → `claude_token_collect.py`；UserPromptSubmit、PreToolUse → `--client claude` | 同上 codex 形态 |
| `.codex/hooks.json` | UserPromptSubmit×2、SubagentStart/Stop、Stop、Interrupt、SessionEnd → `codex_token_collect.py --repo <root>`；PreToolUse → `--client codex` | 同上；采集器支持 `--refresh-task <task>` 子调用（`.codebuddy/scripts/token_report.py:402-414` 触发） |
| `.cursor/hooks.json` | beforeSubmitPrompt×2、afterAgentResponse、stop → `cursor_token_collect.py`；sessionStart、preToolUse → `--client cursor`（`failClosed: false`） | cursor 形态：`{"permission":"allow"}` / `{"permission":"deny","user_message":...,"agent_message":...}`；beforeSubmitPrompt 回 `{"continue":true,"user_message":receipt}`（`.wally/scripts/sop_context.py:446-453`） |

钩子模式的事件分支（`.wally/scripts/sop_context.py:422-443`）：PreToolUse 走 `check_tool` 编辑护栏；UserPromptSubmit/beforeSubmitPrompt 先做确认接收（`:426-428`）；其余事件输出 `context_text(compact=True)` 启动纲要 + `.wally/core/scope.md` 全文前缀。

## 入向调用规约

- 采集钩子有 3s 宿主超时，上下文钩子 5s（各 settings `timeout` 字段）；调用方不得依赖钩子写 stdout 之外的可观测副作用（日志走 `/tmp/wally_debug/`）。
- `CONFIRM SOP` 令牌为 12 位十六进制（`.wally/scripts/sop_context.py:352-354`），逐字匹配、大小写不敏感、拒绝陈旧令牌（`:366`）。
- 全部入口零网络调用、零密钥输入；破坏性 Git 操作不在任何入向接口面内（授权边界见 `AGENTS.md:52-56`）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 新增 CLI 参数 | `main` argparse（`.wally/scripts/sop_context.py:394-401` / `.wally/scripts/create_task.py:164-169` / `.codebuddy/scripts/token_report.py:430-435`）、[错误码](error-codes.md)、[多客户端分发](../architecture/multi-client-distribution.md) 接线 | `--help` 快照比对 |
| 钩子事件增删 | 对应 settings/hooks JSON、`.wally/scripts/sop_context.py:422-443` 事件分支、[错误码](error-codes.md) | 触发新事件观察协议形态 |
| stdin payload 字段扩展 | `check_tool:379-383` 路径提取键、采集器 payload 读取点 | 构造最小 payload 走钩子 |

实现逻辑见 [SOP 路由引擎](../architecture/sop-context-routing.md)；由这些入口驱动的流程见 [WF-1](../business/wf-sop-task-lifecycle.md)；配置来源见 [配置字典](configuration.md)。
