---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [.wally/config.json, .wally/install-state.json, .claude/hooks/_token_common.py, .codebuddy/scripts/token_report.py, .wally/scripts/sop_context.py, .gitignore, .wally/docs/devops/env.md, .wally/docs/devops/test-env-deploy.md]
symbols: [.wally/plans, .wally/local, token_claims.json, /tmp/wally_debug, execution.json, readiness pending, atomic write, stdin/stdout JSON]
upstream: [INDEX.md, architecture/token-collection-pipeline.md]
downstream: [operations/runbook-and-observability.md, contracts/configuration.md, business/domain-models/token-store-and-ledgers.md]
---

# 部署形态与运行时目录树契约

**[本仓无可执行部署目标：`.wally/config.json:15-20` 的 4 条 gaps 明示「未找到部署命令与目标环境」，`readiness: pending`，新任务 04/05 自动 SKIPPED。]** 因此本页记录的是「安装即部署」的本地运行时形态：脚本就位 + 钩子接线即完成部署；SOP 部署规范的外部权威页为 `.wally/docs/devops/env.md` 与 `.wally/docs/devops/test-env-deploy.md`（codewiki 仅链接）。

## 构建产物与安装单元

| 产物 | 内容 | 安装动作 |
|---|---|---|
| 规则包 | `.wally/versions/3f84e7245abcc75d/`（core + plans-template + commit.md + review.md） | `.wally/install-state.json:4` revision 锁定；不可变，升级走新 revision 目录 |
| 分发接线 | 8 个客户端目录的 settings/hooks JSON + skills 符号链接 + rules 副本 | 由 wally-init 生成，指纹记于 `.wally/install-state.json:27-52`（`managed_files`） |
| 脚本 | `.wally/scripts/*.py`（2 个）+ 4 客户端 hooks/scripts | 无编译，直接 `python3` 执行 |

`.wally/install-state.json:25` 的 `"commit": "no"`：初始化器本身不提交，提交节奏归用户授权。

## 运行期磁盘目录树（读写矩阵）

```text
<repo>/
├── .wally/
│   ├── plans/<task>/            # 运行时创建（create_task.py:149-159 临时目录+rename）
│   │   ├── 00-overview.md       #   读写：Agent + token_report.py:417-427
│   │   ├── 01..06-*.md          #   读写：Agent
│   │   ├── execution.json       #   建时快照只读
│   │   └── token.json           #   写：采集器（merge_store:466-541）；.gitignore:7 排除
│   └── local/
│       └── sop-confirmations.json  # 读写：sop_context.py:311-322（原子写）；.gitignore:3 整目录排除
~/.wally/wally-init/
└── token_claims.json            # 写：record_claims:571-603；WALLY_TOKEN_CLAIMS 可重定向
/tmp/wally_debug/
├── stop_token_collect.log       # 追加：log:93-103
└── token-<sha256前16>.lock      # file_lock:404-406 临时锁
```

写入原子性统一为「同目录 tmp + `os.replace`」（`write_json` `.claude/hooks/_token_common.py:444-449`；确认账 `save_confirmation_state` `.wally/scripts/sop_context.py:311-322` 带 finally 清理）。清理责任：`/tmp/wally_debug` 属系统临时区；仓库内仅 `token.json` 随任务目录存续，永不入库。

## IPC 与网络边界

| 边界 | 形态 | 协议 |
|---|---|---|
| IDE 宿主 ↔ 钩子 | stdin JSON（0.8s 非阻塞读 `read_stdin_json:153-193`）→ stdout JSON | `hookSpecificOutput` / cursor 私有形态（`.wally/scripts/sop_context.py:446-460`）；采集钩子无 stdout 契约 |
| 钩子 ↔ git | subprocess argv（1s 超时） | stdout 单行分支名（`.claude/hooks/_token_common.py:237-255`） |
| 采集器 ↔ 转录 | 只读文件（外部黑盒目录） | JSONL / index.json / sqlite（见 [IDE 会话存储契约](../integrations/downstream/ide-session-stores.md)） |
| 网络 | **零**（无任何 socket/http import；全仓 `grep` 无网络调用） | — |

进程模型：每事件一个短命进程（≤2.5s 自杀死线 `install_deadline:112-140`）；并发写以限时 flock 串行化，锁超时即放弃（[Token 采集管线](../architecture/token-collection-pipeline.md) 时限表）。

## 运行时状态迁移

- **任务生命周期**：`plans/<task>/` 由 create 创建 → 六阶段推进（overview 为状态源）→ 提交后随分支保留；分支切换后目录仍在但路由失配。
- **认领账本跨分支**：`token_claims.json` 在仓库外，正是为了在分支切换隐藏任务目录后继续仲裁（`.claude/hooks/_token_common.py:65-68` 注释）。
- **确认状态**：pending → approved（用户逐字确认）→ 同指纹重放放行；scope 变化即失效（`.wally/scripts/sop_context.py:325-366`）。
- **升级**：新 revision 目录并存，旧任务永远读旧 core（`.wally/scripts/sop_context.py:131`、`.wally/scripts/create_task.py:91-94`）；`translation_sources` 非空时禁止建新任务（`.wally/scripts/create_task.py:84-85`）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 目录布局调整（plans/local/claims） | `find_task_dir:258-291`、`confirmation_state:293`、`claim_ledger_path:551`、`.gitignore` 排除面、[配置字典](../contracts/configuration.md) | 三状态文件读写冒烟 |
| `.wally/config.json` 配置真实部署 | `readiness` → `ready`、[WF-1](../business/wf-sop-task-lifecycle.md) 04/05 分支、`.wally/docs/devops/test-env-deploy.md` 权威页更新 | `create_task` 预判注解核对 |
| 钩子协议字段 | 客户端 settings、`.wally/scripts/sop_context.py:446-460` 输出构造、[API 参考](../contracts/api-reference.md) | 事件重放比对 JSON |

健康信号与故障定位见 [Runbook 与可观测性](runbook-and-observability.md)；实体字段字典见 [Token 存储与账本](../business/domain-models/token-store-and-ledgers.md)。
