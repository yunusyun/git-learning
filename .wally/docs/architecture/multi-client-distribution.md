---
kind: component
scope: multi-client-distribution
status: draft
origin: generated
source_paths: [AGENTS.md, .claude/settings.json, .codebuddy/settings.json, .codex/hooks.json, .cursor/hooks.json, .cursor/rules/wally-sop.mdc, .github/copilot-instructions.md, .wally/install-state.json, .wally/profiles/project.md]
symbols: [skills symlink farm, wally_repo_root locator, sop_context hook wiring, install-state clients]
upstream: [overview/system-architecture.md, architecture/index.md]
downstream: [architecture/sop-context-routing.md, architecture/token-collection-pipeline.md, contracts/configuration.md]
---

# 多客户端分发包（rules + skills 符号链接农场 + hooks 接线）

分发包组件：把同一份 SOP 入口与采集器以最小重复分发到 8 家 AI 客户端。设计原则是「规范源唯一、客户端目录只放链接与接线」——`AGENTS.md:24` 明示 Skills 规范源在 `.agents/skills/`，各 IDE `skills/` 目录只挂符号链接；`CLAUDE.md`、`CODEBUDDY.md` 是指向 `AGENTS.md` 的根级符号链接（`git ls-files` 可见三者同级）。

## 分发拓扑

| 客户端目录 | 规则/入口文件 | Skills 链接 | 钩子接线 |
|---|---|---|---|
| `.claude/` | 复用根 `CLAUDE.md -> AGENTS.md` | `clarify`、`sop-aware-code-review`、`wally-open-cli` → `.agents/skills/*` | `.claude/settings.json`：Stop 采 Token（`claude_token_collect.py`）、UserPromptSubmit + PreToolUse 接 `sop_context.py --client claude` |
| `.codebuddy/` | 复用根 `CODEBUDDY.md -> AGENTS.md` | 同上三链接 | `.codebuddy/settings.json`：Stop（`stop_token_collect.py`，marker `# wally_sop:stop`）、UserPromptSubmit + PreToolUse `--client codebuddy` |
| `.codex/` | — | — | `.codex/hooks.json`：7 类事件——UserPromptSubmit×2（采集 + 上下文）、SubagentStart/Stop、Stop、Interrupt、SessionEnd（全走 `codex_token_collect.py`）、PreToolUse（`--client codex`） |
| `.cursor/` | `.cursor/rules/wally-sop.mdc:1-10`（alwaysApply，指回 AGENTS.md） | 同上三链接 | `.cursor/hooks.json`：beforeSubmitPrompt×2、afterAgentResponse、stop（`cursor_token_collect.py`）、sessionStart、preToolUse（`failClosed: false`） |
| `.windsurf/` `.agent/` | `.windsurf/rules/wally-sop.md`、`.agent/rules/wally-sop.md`（内容同 `.wally/versions/3f84e7245abcc75d/core/workflow.md:3-9` 导出段） | 同上三链接 | 无钩子（纯规则分发） |
| `.github/` | `.github/copilot-instructions.md`（`wally-init:entry` 区块，与 `AGENTS.md:7-56` 同源） | 同上三链接 | 无钩子 |

`.wally/install-state.json:16-25` 的 `clients` 清单（codex/cursor/codebuddy/claude/windsurf/copilot/antigravity）即本表的外延；`.wally/install-state.json:53`（`translation_sources` 空）保证 create_task 可用。`.wally/profiles/project.md:7` 把 `.wally/rules`、`.cursor/rules`、`.windsurf/rules`、`.agent/rules`、`.github/copilot-instructions.md`、`AGENTS.md` 一并列为项目规则来源，冲突时按更严格者执行（`.wally/rules/README.md:9`）。

## 钩子命令的仓库根定位器

所有 `sop_context.py` 接线共用同一段内联定位器（`.codebuddy/settings.json:21`、`.codex/hooks.json:9`、`.cursor/hooks.json:11`、`.claude/settings.json:16` 等处逐字出现）：

```text
wally_repo_root = "$(python3 -c 'from pathlib import Path; p=Path.cwd().resolve();
  cands=list(dict.fromkeys([p, *p.parents, *sorted(c for c in p.iterdir() if c.is_dir())]));
  print(next(str(d) for d in cands if (d/.wally/scripts/sop_context.py).is_file()))')" || exit 0
```

候选序 = 当前目录 → 全部父目录 → 当前目录的子目录（覆盖 Agent 工作目录深于仓库根或旁挂多仓的情形），首个含 `.wally/scripts/sop_context.py` 者胜出；定位失败 `exit 0` 静默放行，钩子永不阻断会话。Token 采集钩子则各用 `git rev-parse --show-toplevel`（`.codex/hooks.json:7`）或宿主注入的 `$CODEBUDDY_PROJECT_DIR`/`$CURSOR_PROJECT_DIR`/`$CLAUDE_PROJECT_DIR` 变量（`.codebuddy/settings.json:4`、`.cursor/hooks.json:5`）。超时预算：采集钩子 3s、上下文钩子 5s（各 settings 的 `timeout` 字段），与 [Token 采集管线](token-collection-pipeline.md) 的死线纪律匹配。

## 客户端输出协议差异

`sop_context.py --hook` 的 `--client` 参数决定 stdout JSON 形态（`.wally/scripts/sop_context.py:446-460`）：

| 客户端 | PreToolUse 拦截形态 | 其余事件形态 |
|---|---|---|
| cursor | `{"permission": "allow"}` 或 `{"permission":"deny","user_message":...,"agent_message":...}`（`.cursor/hooks.json:40-43` 的 `beforesubmitprompt` 另回 `{"continue": true, "user_message": receipt}`） | `additionalContext` |
| codex/claude | `hookSpecificOutput.permissionDecision: "deny" + permissionDecisionReason` | `hookSpecificOutput.additionalContext` |

`.cursor/hooks.json:43` 的 `failClosed: false` 与 `.wally/scripts/sop_context.py:466-473` 的兜底 `{}` 共同保证：工作流脚本故障不等于禁用工具（组件页 [SOP 路由引擎](sop-context-routing.md) 的编辑护栏细则）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| `AGENTS.md` 的 entry 区块（`:7-56`） | `.github/copilot-instructions.md` 同名区块、`.cursor/rules/wally-sop.mdc:7-10`、`.windsurf/rules/wally-sop.md`、`.agent/rules/wally-sop.md`、`.wally/install-state.json:47-51`（`managed_files`）哈希 | diff 四处 entry 文本一致 |
| 新增/改名 `.agents/skills/<skill>` | 全部 8 个客户端 `skills/` 符号链接、`AGENTS.md:24` 技能清单句 | `ls -l` 检查链接目标存在且非悬空 |
| 钩子命令行（event 名 / `--client` 值） | 对应 settings/hooks JSON 与 `.wally/scripts/sop_context.py:399` 的 `--client` choices | 触发一次 PreToolUse，观察 stdout JSON 的客户端形态 |
| 定位器 python 内联脚本 | 各 settings 内的 6 份拷贝 | 在仓库子目录启动会话验证仍能定位仓库根 |

分发层只做接线不承载逻辑；逻辑本体见 [SOP 路由引擎](sop-context-routing.md) 与 [Token 采集管线](token-collection-pipeline.md)，配置字段全集见 [配置字典](../contracts/configuration.md)，整体分层见 [系统架构](../overview/system-architecture.md)。
