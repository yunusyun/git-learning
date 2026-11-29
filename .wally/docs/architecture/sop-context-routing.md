---
kind: component
scope: sop-context-routing
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/core/entry.md, .wally/core/scope.md, AGENTS.md, .wally/versions/3f84e7245abcc75d/core/workflow.md]
symbols: [route, context_text, checkpoint_issue, confirmation_state, require_confirmation, accept_confirmation, check_tool, plain_document, main]
upstream: [overview/callchain-panorama.md, architecture/index.md]
downstream: [business/wf-sop-task-lifecycle.md, contracts/error-codes.md, operations/runbook-and-observability.md]
---

# SOP 任务路由与确认引擎（sop_context.py）

核心引擎组件：把「当前 Git 分支」解析为「绑定的 SOP 任务 + 规则版本 + 当前阶段」，并对 Implement/Deploy/IT 三处检查点执行证据核验与人工确认闸门。入口只有两个：CLI 模式（Agent 主动运行）与 `--hook` 模式（IDE 钩子 stdin JSON 调用）。仓库根指令 `.wally/core/entry.md:3-12` 与 `AGENTS.md:14-24` 把本脚本定义为开发任务的第一跳。

## 路由主链路（符号级条件调用树）

```text
python3 .wally/scripts/sop_context.py [--repo .] [--checkpoint implement|deploy|it]
  -> .wally/scripts/sop_context.py:394 main()
     ├─ [hook?] :405-407 json.load(sys.stdin) payload  [fail: ValueError -> error 分支 :410-411]
     ├─ .wally/scripts/sop_context.py:87 route(root)
     │    ├─ read .wally/core/entry.md :88  [fail: ValueError "Missing SOP file"]
     │    ├─ [subprocess] git -C <root> branch --show-current :90-92 (timeout=3s)
     │    │    └─ [空分支] ValueError "Cannot route SOP without an actual Git branch" :95
     │    ├─ glob .wally/plans/*/00-overview.md :98-104 按 BRANCH 正则 :19 精确匹配
     │    │    ├─ [0 命中] ValueError "No SOP task for branch ..." :108-114（提示先问用户是否开分支）
     │    │    └─ [>1 命中] ValueError "Multiple SOP tasks match branch ..." :106-107
     │    ├─ RULES 正则 :20 提取 core 路径 -> :131 fullmatch 校验 16 位 revision
     │    │    └─ [无 RULES] 旧版任务：读 .wally/compat/v1 快照 :116-129，phase="legacy"
     │    ├─ PHASE 正则 :21 + current_section :48-52 + phase_link :55-59
     │    │    └─ [阶段号与链接不符] ValueError :140-142 "phase number and file link disagree"
     │    ├─ [role==03] 装载 .wally/rules/ 或 task/_rules/ 全部规则 :152-165
     │    └─ [role==01] 追加 core/clarify.md :170-171
     └─ [CLI 无 --checkpoint] print(context_text(result)) :420 -> 0
        [有 --checkpoint] :416-419 require_confirmation(checkpoint_issue(...))
          ├─ 无缺口 -> "SOP checkpoint ready ..." 退出 0
          └─ 有缺口 -> 打印 "CONFIRM SOP <token>" 提示，退出码 3
```

本仓库当前快照下 `.wally/plans/` 目录不存在，路由必然落入 `No SOP task for branch` 分支（`.wally/scripts/sop_context.py:108-114`），钩子模式下被降级为信息性提示（`:440-441` "No development task is bound"）。

## 检查点证据核验与确认状态机

`checkpoint_issue`（`.wally/scripts/sop_context.py:260-290`）是唯一裁决函数，只认两类工作流例外，不是通用命令白名单（`:261-262` 注释明示）：

| 检查点 | 判定来源 | 缺口条件 | 指纹 |
|---|---|---|---|
| `implement` | 00-overview 复选框 `^- \[x\] 01./02.`（`:268-274`）+ 逐字比较 `01-clarify.md`/`02-plan.md` 与 plans-template 模板（`:271-274`） | Clarify/Plan 未勾选或仍是空模板 | `sha256(json([scope,evidence]))`（`:287-288`） |
| `deploy`/`it` | 任务 `execution.json` 的 `method_configured`（`:276-284`，引自 `.wally/scripts/create_task.py:20-23`） | `readiness: pending` 或 command/guide 双空 | 同上 |

确认状态机（存储于 `.wally/local/sop-confirmations.json`，路径封闭校验 `:71-77 inside()` 防目录逃逸）：

```mermaid
stateDiagram-v2
    s0: 无 issue / 证据齐全
    s1: pending 待确认
    s2: approved 已确认
    s3: 拒绝或令牌过期
    s0 --> s1: require_confirmation 写入 token
    s1 --> s2: 用户逐字回复 CONFIRM SOP token
    s1 --> s3: 令牌过期或 scope 变化
    s2 --> s0: 同指纹重跑 checkpoint
```

`accept_confirmation`（`:348-366`）只信任 UserPromptSubmit 钩子捕获的逐字 `CONFIRM SOP <hex12>`；确认仅允许带缺口继续（`:365` "not a passed gate"），绝不自动补全前置证据。

## 编辑护栏（check_tool）与被动文档豁免

`--hook --event PreToolUse` 时 `check_tool`（`.wally/scripts/sop_context.py:369-391`）拦截 `tool_kind` 为 `edit` 的调用：目标路径若全部落在任务目录内，或全部是 `plain_document`（`:210-256`）认可的被动文档，则放行（`:384-387`）。`plain_document` 的白名单：仓库根 `README/CHANGELOG/LICENSE` 类、`docs/` 与 `.wally/docs/` 下的非可执行 md/rst/txt；显式排除 `.git`、各 agent 目录及 `.wally` 非 docs 子树（`:220-239`），并对符号链接父目录、可执行位、NUL 字节、UTF-8 合法性逐一排查（`:242-254`）。Shell/通用工具不做解析（`:369-371` 注释：advisory）。钩子进程自身崩溃时兜底输出 `{}` 且退出 0（`:466-473`），保证工作流失败不会演化为全面禁用工具。

## 输出契约（hook 与 CLI 两形态）

- CLI：`context_text`（`:176-198`）把 route 装载的 documents 逐段拼接为 `--- <path> ---` 分隔文本；compact 模式仅保留路由与进度（`:181-194`）。
- Hook：按 client 差异化 JSON（`:446-460`）——cursor 用 `permission: deny/allow` + `user_message`；codex/claude 用 `permissionDecision` + `permissionDecisionReason`；其余事件输出 `additionalContext`。UserPromptSubmit 阶段还前置 `.wally/core/scope.md` 全文做请求分类（`:435-442`）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `BRANCH`/`RULES`/`PHASE` 正则（`:19-21`） | `.wally/versions/*/plans-template/00-overview.md:5-36` 表格格式、`.claude/hooks/_token_common.py:280` 与 `.codebuddy/scripts/token_report.py:100` 的同名分支正则 | `python3 .wally/scripts/sop_context.py`（无任务时应打印 No SOP task 警告而非崩溃） |
| `FILENAMES` 阶段映射（`:22-23`） | plans-template 文件名、`.wally/versions/3f84e7245abcc75d/core/workflow.md:30-39` 阶段依赖表 | 对已有任务目录跑 route 校验 phase 与文件链接一致 |
| 确认状态 JSON 结构（`:293-308`） | `.wally/local/sop-confirmations.json` 消费方仅本脚本；`.wally/versions/3f84e7245abcc75d/core/workflow.md:45` 确认协议文案 | 构造 pending 后逐字回复确认串走完状态机 |
| 各客户端 settings/hooks JSON 命令行 | [多客户端分发](multi-client-distribution.md) 的 6 份配置 | 触发 UserPromptSubmit/PreToolUse 事件观察 stdout JSON |

调用全景见 [调用链全景](../overview/callchain-panorama.md)；由本引擎驱动的业务闭环见 [SOP 任务生命周期](../business/wf-sop-task-lifecycle.md)；全部错误消息字典见 [错误码](../contracts/error-codes.md)。
