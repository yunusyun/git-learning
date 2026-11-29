---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [AGENTS.md, .wally/scripts/sop_context.py, .wally/scripts/create_task.py, .claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codebuddy/scripts/token_report.py, .wally/install-state.json, .wally/profiles/project.md, .claude/settings.json, readme.md]
symbols: [content layer, SOP engine layer, distribution layer, layering red lines, hook assembly, cross-cutting mechanisms]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md, business/index.md, operations/boundary.md]
---

# 系统架构：分层红线、启动装配与跨切面机制

三层结构：内容层（Git 学习文档，仓库的「产品」）、SOP 引擎层（`.wally/` 脚本 + 不可变规则版本）、分发层（8 客户端接线）。层数虽少但红线严格。

## 分层与红线

| 层 | 内容 | 红线（违反即架构破坏） |
|---|---|---|
| L1 内容层 | 根 `git-*.md`、`img/lfs.png`、`readme.md:1-3` | 教学文档不被任何代码执行；破坏性命令只作内容存在（授权边界 `AGENTS.md:52-56`） |
| L2 SOP 引擎层 | `.wally/scripts/`（2 脚本）、`.wally/versions/<rev>/`（不可变规则）、`.wally/config.json`、`.wally/install-state.json` | 规则版本不可变（`.wally/scripts/sop_context.py:131`）；任务工件只经工厂创建（`.wally/scripts/create_task.py:148-159` 原子装配）；`_token_common.py` stdlib-only（`.claude/hooks/_token_common.py:14-15`） |
| L3 分发层 | `.claude/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/`、`.agent/`、`.github/`、`.agents/` | 规范源唯一：skills 实体在 `.agents/skills/`，其余全链接（`AGENTS.md:24`）；钩子永不阻塞会话（死线 2.5s，`.claude/hooks/_token_common.py:81`） |

跨层约束：`.wally/local/`（确认账）与 `token.json` 永不入库（`.gitignore:3,7`）；仓库零网络、零第三方依赖（对账见 [边界快照](../operations/boundary.md)）。

## 启动装配调用树（一次 UserPromptSubmit 事件的完整装配）

```text
IDE 宿主提交用户消息
  -> settings 内联定位器（.codebuddy/settings.json:21）定位 wally_repo_root
  -> python3 .wally/scripts/sop_context.py --repo <root> --hook --client <c> --event UserPromptSubmit
     -> main() (.wally/scripts/sop_context.py:394)
        -> route() :87  分支→任务→规则版本→阶段
        -> accept_confirmation :348  尝试消化 CONFIRM SOP 回复
        -> [PreToolUse 事件时] check_tool :369  编辑护栏
        -> context_text(compact) :176  生成启动纲要
        -> stdout hookSpecificOutput JSON :461
  -> 同时(另一事件): Stop -> stop_token_collect.py -> sync_task_store -> token.json
```

## 跨切面机制

- **请求分类切面**：`.wally/core/scope.md:1-5` 的三分法（开发/咨询/文档）在根指令（`AGENTS.md:7-12`）与钩子输出（`.wally/scripts/sop_context.py:436-439` 前置 scope 全文）双点生效。
- **不可变版本切面**：revision `3f84e7245abcc75d`（`.wally/install-state.json:4`）锁定 core 与 plans-template；历史任务回退 `.wally/compat/v1` 快照（`.wally/scripts/sop_context.py:116-129`）。
- **原子性切面**：任务目录 staging+rename（`.wally/scripts/create_task.py:148-159`）、全部 JSON 账本 tmp+replace（`.claude/hooks/_token_common.py:444-449`、`.wally/scripts/sop_context.py:311-322`）。
- **非阻塞切面**：SIGALRM 死线 + 非阻塞 stdin + 限时 flock + git 限时（`.claude/hooks/_token_common.py:81-84,112-140,153-193,397-441`）；钩子兜底 `{}` 退出 0（`.wally/scripts/sop_context.py:466-473`）。
- **诚实性切面**：SKIPPED≠PASSED（`.wally/versions/3f84e7245abcc75d/core/gates.md:31`）；未采集≠零用量（`.codebuddy/scripts/token_report.py:398`）；确认≠通过（`.wally/scripts/sop_context.py:365`）。

## 组件与集成落点

```mermaid
graph TB
    L3["L3 分发层: settings + skills链接 + rules副本"]
    L2a["L2a 路由/确认引擎 sop_context.py"]
    L2b["L2b 任务工厂 create_task.py"]
    L2c["L2c 采集管线 collectors + _token_common"]
    L1["L1 内容层 git-*.md 教学文档"]
    ST[".wally/plans 任务工件 + 账本"]
    L3 --> L2a
    L3 --> L2c
    L2a --> L2b
    L2a --> ST
    L2b --> ST
    L2c --> ST
    L1 -.->|"行为语义被引擎复用"| L2a
```

组件深潜见 [架构索引](../architecture/index.md)；上下游双边拓扑见 [集成总览](../integrations/index.md)；业务闭环见 [业务流程总表](../business/index.md)；完整调用链见 [调用链全景](callchain-panorama.md)。
