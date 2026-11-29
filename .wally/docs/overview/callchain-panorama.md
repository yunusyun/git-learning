---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/scripts/create_task.py, .claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codebuddy/scripts/token_report.py, .codebuddy/settings.json, .codex/hooks.json]
symbols: [route chain, collect chain, factory chain, report chain, timeouts, threads, subprocess]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/sop-context-routing.md, architecture/task-factory.md, architecture/token-collection-pipeline.md, integrations/topology-and-mapping.md]
---

# 调用链全景：主干符号调用树 × 并发/超时/子进程模型

四条主干链覆盖本仓全部执行路径（无其他入口，对账见 [API 参考](../contracts/api-reference.md)）。单线程 + 短命进程模型：无后台线程、无队列；唯一的并发形态是「多客户端钩子进程同时写共享账本」，以限时 flock 串行化（`.claude/hooks/_token_common.py:397-441`）。

## 链 A：SOP 路由（CLI/钩子）

```text
python3 .wally/scripts/sop_context.py [--hook|--checkpoint]  (.wally/scripts/sop_context.py:394 main)
  ├─ [hook] :405-407 stdin JSON（0.8s 非阻塞，读侧在采集链共用）
  ├─ :87 route(root)
  │   ├─ :90-92 [subprocess 3s] git branch --show-current
  │   ├─ :98-104 glob .wally/plans/*/00-overview.md × BRANCH 正则 :19
  │   ├─ :131 RULES 校验 → 读 core/workflow/gates/interaction/profile/phase 工件
  │   ├─ [role 03] :152-165 装载 .wally/rules/ 全树
  │   └─ [role 01] :170-171 追加 clarify.md
  ├─ [--checkpoint] :416-419 checkpoint_issue :260 → require_confirmation :325
  │   └─ 确认链: pending 写 .wally/local/sop-confirmations.json :311-322（原子）
  │              用户逐字 CONFIRM SOP → accept_confirmation :348-366（UserPromptSubmit 钩子）
  ├─ [hook PreToolUse] :428-429 check_tool :369 → plain_document :210 编辑护栏
  └─ :461 stdout JSON（客户端形态 :446-460）；兜底 :466-473
```

## 链 B：Token 采集（Stop/事件钩子）

```text
IDE 事件 → settings 接线（.codebuddy/settings.json:3-13 等）
  -> .codebuddy/hooks/stop_token_collect.py:373 main
     ├─ :426 install_deadline（SIGALRM 2.5s → os._exit(0)，_token_common.py:112-140）
     ├─ :374 read_payload（read_stdin_json :153-193，select 0.8s）
     ├─ :381 find_repo（cwd 向上找 .wally，_token_common.py:210-220）
     ├─ :386 git_branch（[subprocess 1s] symbolic-ref → branch，:237-255）
     ├─ :390 find_task_dir（plans glob × 分支正则 :280，mtime 最新优先，预算中断 :267-270）
     ├─ :395 resolve_transcript（信任根校验 :85-100；IDE index.json 或 CLI jsonl）
     ├─ :402-404 scan_ide :236 / scan_cli :319（normalize_usage :294 折叠字段）
     └─ :406 sync_task_store（_token_common.py:639-666）
          ├─ foreign_ids :613-636（兄弟台账 + claims 仲裁）
          ├─ merge_store :466-541（file_lock 0.4s → 去重合并 → write_json 原子替换 :444-449）
          └─ record_claims :571-603（claims 锁 → LRU 5000 裁剪）
```

四客户端差异（事件面与转录源）见 [Token 采集管线](../architecture/token-collection-pipeline.md) 第 3 节。

## 链 C：任务工厂（CLI 一次性）

```text
python3 .wally/scripts/create_task.py <name> --branch <b>  (.wally/scripts/create_task.py:164 main)
  -> :69 create()
     ├─ :71-75 name/branch 校验 → :83-104 install-state + 绑定冲突检查
     ├─ :56 templates()（plans-template 全量复制，steps==6 硬校验 :57-58）
     ├─ :114-115 execution.json 快照（execution_config :26-53 校验 .wally/config.json）
     ├─ :117-146 04/05 执行状态预判（BLOCKED/PENDING/SKIPPED 注解）
     └─ :148-159 TemporaryDirectory staging → rename 原子交付（零 Git 操作）
```

## 链 D：Token 报告（Commit 前一次性）

```text
python3 .codebuddy/scripts/token_report.py  (.codebuddy/scripts/token_report.py:430 main)
  ├─ :437-444 仓库定位（参数 → 3 环境变量 → getcwd → find_repo）
  ├─ :448 git_branch（[subprocess 3s]）→ :452 find_overview（分支正则 :100，mtime 最新）
  ├─ :458 refresh_codex（[subprocess 10s] .codex/hooks/codex_token_collect.py --refresh-task）
  ├─ :470 load_requests（token.json → started_at 排序 :109-121）
  ├─ :472 render（rollup_turns :195 回合折叠 → 13 列表 + render_health :368）
  └─ patch_overview :417-427（TOKEN_USAGE 标记间整体替换；标记唯一性校验 :423-426）
```

## 跨链共享节点与预算汇总

| 共享节点 | 链 | 超时/预算 |
|---|---|---|
| `git branch --show-current` | A(3s)、B(1s)、D(3s) | 三处独立实现（[Git CLI 契约](../integrations/downstream/git-cli.md) 全表） |
| `00-overview.md` 分支正则 | A(:19)、B(:280)、D(:100) | 高扇入契约（[模块依赖矩阵](../architecture/module-dep-matrix.md)） |
| `read_stdin_json` | A、B | 0.8s select |
| flock | B（store 0.4s / claims 0.4s） | 超时放弃 |
| `find_repo` | B、D | 无限上溯至根 |

子进程总数上限：单链 ≤2（route 的 git + 报告器的 refresh）；无子进程池、无守护进程。链间解耦介质全部为文件（token.json / 确认账 / overview），构成「事件驱动、最终一致」的运行时形态。

各链的组件级深潜：A → [SOP 路由引擎](../architecture/sop-context-routing.md)；C → [任务工厂](../architecture/task-factory.md)；B/D → [Token 采集管线](../architecture/token-collection-pipeline.md)；字段级映射 → [拓扑与映射](../integrations/topology-and-mapping.md)。
