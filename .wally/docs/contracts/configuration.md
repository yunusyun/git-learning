---
kind: config-dict
scope: environment-and-config
status: draft
origin: generated
source_paths: [.claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .codex/hooks/codex_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codebuddy/scripts/token_report.py, .wally/config.json, .wally/install-state.json, .claude/settings.json, .codebuddy/settings.json, .codex/hooks.json, .cursor/hooks.json, .gitignore, git-basic.md]
symbols: [WALLY_TOKEN_CLAIMS, CODEBUDDY_EXTENSION_DATA, CODEBUDDY_PROJECT_DIR, CLAUDE_PROJECT_DIR, CURSOR_PROJECT_DIR, CLAUDE_CONFIG_DIR, WALLY_CODEX_STATE_DIR, CODEX_HOME, readiness, gaps, timeout]
upstream: [contracts/api-reference.md, architecture/multi-client-distribution.md]
downstream: [operations/deployment-and-runtime.md, business/domain-models/token-store-and-ledgers.md, integrations/downstream/ide-session-stores.md]
---

# 配置字典：环境变量 × 配置文件 × 优先级

## 环境变量全量表（100% 覆盖源码 `os.environ` 读取点）

| 变量 | 读取点（源码锚） | 语义与默认值 |
|---|---|---|
| `WALLY_TOKEN_CLAIMS` | `.claude/hooks/_token_common.py:551-553`（四客户端共用） | 认领账本路径覆盖；默认 `~/.wally/wally-init/token_claims.json`（`:68`） |
| `CODEBUDDY_EXTENSION_DATA` | `.codebuddy/hooks/stop_token_collect.py:79-81` | CodeBuddy IDE 数据根追加；默认三平台路径 `IDE_DATA_ROOTS`（`:58-62`：macOS `Library/Application Support/...`、Linux `.config/...`、Windows `AppData/Roaming/...`） |
| `CODEBUDDY_PROJECT_DIR` | `.codebuddy/scripts/token_report.py:439`、`.codebuddy/hooks/stop_token_collect.py:377` | 仓库定位第 1 优先级；缺省依次落到 `CLAUDE_PROJECT_DIR` → `os.getcwd()` |
| `CLAUDE_PROJECT_DIR` | `.codebuddy/scripts/token_report.py:440`、`.codebuddy/hooks/stop_token_collect.py:378`、`.cursor/hooks/cursor_token_collect.py:132-133` | 仓库定位第 2 优先级（cursor 采集器的多根候选之一） |
| `CURSOR_PROJECT_DIR` | `.codebuddy/scripts/token_report.py:441` | 仓库定位第 3 优先级；另由 `.cursor/hooks.json:5` 直接展开进钩子命令 |
| `CLAUDE_CONFIG_DIR` | `.claude/hooks/claude_token_collect.py:42` | Claude 会话转录信任根覆盖；默认 `~/.claude/projects`（`:33-41`） |
| `WALLY_CODEX_STATE_DIR` | `.codex/hooks/codex_token_collect.py:42` | Codex 状态目录覆盖（仓库外运行时索引） |
| `CODEX_HOME` | `.codex/hooks/codex_token_collect.py:299` | Codex 主目录；默认 `~/.codex` |

无任何密钥类环境变量；仓库定位链的兜底永远是 `os.getcwd()` 向上找 `.wally`（`find_repo`，`.claude/hooks/_token_common.py:210-220`）。

## 配置文件与字段字典

| 文件 | 关键字段（锚） | 语义 |
|---|---|---|
| `.wally/config.json` | `deploy{command,guide,verify,rollback}`、`it{command,guide,success_criteria}`、`readiness: "pending"`、`gaps[]`（`:1-21`） | 客户执行方法；当前 4 条 gaps 均为「未找到部署/IT 命令与目标环境」——所以新任务的 04/05 自动 SKIPPED |
| `.wally/install-state.json` | `revision`、`schema:2`、`steps:6`、`docs[]`、`clients[]`、`language: "en"`（`:1-26`）、`managed_files`（27-52）、`translation_sources`（`:53`） | 安装状态与完整性指纹；`commit: "no"`（`:25`）表示初始化不提交 |
| `.claude/settings.json` / `.codebuddy/settings.json` | hooks 三事件接线 + `timeout`（claude 3/5/5s；codebuddy Stop 带 `marker: "# wally_sop:stop"`） | 钩子注册表 |
| `.codex/hooks.json` | 7 事件接线，采集钩子 `timeout: 3`、上下文钩子 `timeout: 5` | Codex 注册表 |
| `.cursor/hooks.json` | 6 事件 + `version: 1` + `preToolUse.failClosed: false` | Cursor 注册表 |
| `.gitignore` | `!/.wally/`（`:2` 白名单整体纳管）、`/.wally/local/`（`:3`）、`/.wally/plans/**/token.json`（`:7`）及 tmp（`:8-9`）、备份模式（`:10-12`） | 发布边界：确认账/台账永不入库 |
| `git config --global user.name/user.email` | `git-basic.md:3-4` | 教学层身份配置（非本仓运行时依赖） |

## 优先级与覆盖链

- **仓库根定位**（钩子/报告器统一）：显式参数/事件变量（`CODEBUDDY_PROJECT_DIR` > `CLAUDE_PROJECT_DIR` > `CURSOR_PROJECT_DIR`）→ `getcwd()` 向上 `find_repo`；`sop_context` 接线另用内联 python 定位器（候选序 cwd → 父目录 → 子目录，见 [多客户端分发](../architecture/multi-client-distribution.md)）。
- **认领账本**：`WALLY_TOKEN_CLAIMS` 覆盖 `~/.wally/wally-init/token_claims.json`。
- **执行方法**：任务 `execution.json`（创建时快照）冻结 `.wally/config.json`；后续改 config 不影响已建任务（`.wally/scripts/create_task.py:114-115`）。
- **时长预算**：常量表不可环境覆盖——`HOOK_DEADLINE_SEC=2.5`、`STDIN_TIMEOUT_SEC=0.8`、`GIT_TIMEOUT_SEC=1.0`、`LOCK_WAIT_SEC=0.4`（`.claude/hooks/_token_common.py:81-84`）；修改即四份拷贝同步（Co-Change 见 [Token 采集管线](../architecture/token-collection-pipeline.md)）。

## 运行时策略开关

| 开关 | 位置 | 效果 |
|---|---|---|
| `token_work_disabled` 分支黑名单 | `.claude/hooks/_token_common.py:223-234` | `main`/`master`/`release`/`release/*` 上采集与报告双双停用（`.codebuddy/scripts/token_report.py:58-62` 同款） |
| `readiness` 三态 | `.wally/scripts/create_task.py:46-52` | `pending`→BLOCKED 索取 gaps；`ready` 必须有方法；空→legacy 语义（command/guide 任一非空即执行） |
| `sys.dont_write_bytecode = True` | `.codebuddy/hooks/stop_token_collect.py:41` 等采集器 | 防钩子运行在仓库内落 `__pycache__` |

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 新增环境变量读取点 | 本表、[IDE 会话存储契约](../integrations/downstream/ide-session-stores.md) 信任根节、四份拷贝 | `env -i` 最小环境跑钩子确认默认值 |
| `.wally/config.json` 填入真实部署命令 | `readiness` 迁移 `ready`、[WF-1](../business/wf-sop-task-lifecycle.md) 04/05 分支语义、`.wally/docs/devops/` 外部权威页 | `create_task` 重建任务核对预判注解 |
| 钩子 timeout 调整 | settings/hooks JSON、时限常量表、[API 参考](api-reference.md) 调用规约 | 人为阻塞验证放弃路径 |

字段实体的存储细节见 [Token 存储与账本](../business/domain-models/token-store-and-ledgers.md)；磁盘目录树见 [部署与运行时](../operations/deployment-and-runtime.md)。
