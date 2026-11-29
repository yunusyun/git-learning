---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/scripts/create_task.py, .codebuddy/scripts/token_report.py, .wally/rules/README.md, .wally/profiles/project.md, readme.md, .wally/docs/unittest/unittest.md, .wally/docs/integration_test/integration_test.md]
symbols: [python3, stdlib-only, create_task.py smoke, sop_context.py smoke, token_report.py smoke, no-test-suite]
upstream: [INDEX.md, business/wf-sop-task-lifecycle.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md, contracts/error-codes.md]
---

# 研发与测试：命令、冒烟验证与 Mock 隔离规范

本仓为文档 + stdlib Python 脚本仓库：无构建步骤、无第三方依赖（全部脚本仅标准库；`.claude/hooks/_token_common.py:14-15` 明示 stdlib-only 约束）、无 `pyproject.toml`/`Makefile`/CI 流水线（`git ls-files` 无此类文件）。

## 构建与运行命令（全量）

| 目的 | 命令 | 预期输出 |
|---|---|---|
| 系统要求 | `python3`（3.6+ 兼容写法遍布：`.wally/scripts/create_task.py:11-17` 注释） | — |
| SOP 路由冒烟 | `python3 .wally/scripts/sop_context.py` | 当前无任务：stderr `SOP context warning: No SOP task for branch chore/wally-init-20261129-c21344...`，退出 1 |
| 建任务冒烟 | `python3 .wally/scripts/create_task.py 2026-11-29_demo --branch feature/demo` | `Created .wally/plans/2026-11-29_demo (SOP 2.0 / 3f84e7245abcc75d)`；**验证后删除任务目录再跑路由**，避免污染分支绑定 |
| 检查点冒烟 | `python3 .wally/scripts/sop_context.py --checkpoint implement` | 无任务时同路由警告退出 1 |
| 钩子形态冒烟 | `echo '{"tool_name":"Edit","tool_input":{"file_path":"git-basic.md"}}' \| python3 .wally/scripts/sop_context.py --hook --client codebuddy --event PreToolUse` | stdout 单行 JSON（无任务时为 scope 上下文形态） |
| Token 报告冒烟 | `python3 .codebuddy/scripts/token_report.py` | 无任务：`[ERROR] Cannot find 00-overview.md for branch ...` 退出 1（采集未启用时即预期） |

## 「源码模块 → 必跑验证」映射

| 源码模块 | 必跑验证（修改后） | 说明 |
|---|---|---|
| `.wally/scripts/sop_context.py` | 上表路由 + 钩子形态两条冒烟；有任务时另跑 `--checkpoint implement` | 三正则与确认状态机是路由正确性核心 |
| `.wally/scripts/create_task.py` | 建任务冒烟 + 删目录复跑 | 校验链任何分支都可能拒绝建任务 |
| `*/hooks/_token_common.py`（四份拷贝） | 四目录 `diff` 为空 + 锁超时放弃路径 | 拷贝漂移是本仓最高风险缺陷 |
| `*/hooks/*_token_collect.py` | 静默退出 0 + `/tmp/wally_debug/stop_token_collect.log` 出现 skip/fatal 行 | 采集器永不阻塞会话 |
| `*/scripts/token_report.py` | `[ERROR]` 分支 + （有台账时）`[OK]` 回合数 | 标记替换唯一性 `patch_overview` |
| `git-*.md` 教学文档 | `grep -n` 锚点对账（对应 [WF-2..WF-6](../business/index.md)） | 文档内容变更需同步业务流页 |
| 根指令/规则文件（`AGENTS.md` 等 6 份） | 四处 entry 文本 `diff` 一致 | 见 [多客户端分发](../architecture/multi-client-distribution.md) |

## 测试现状与诚实边界

- **[仓库内未找到自动化测试套组]**：`git ls-files` 无 `tests/`、无 `test_*.py`、无 CI 定义。`.wally/profiles/project.md:13`（"Bind actual UT ... commands from repository configuration and CI; do not invent them"）禁止虚构测试命令，本页不发明测试。
- 质量门槛来源：`.wally/versions/3f84e7245abcc75d/core/gates.md:19-24`（Red→Green→Refactor 与增量覆盖率）——适用于未来引入可执行代码的 SOP 任务；纯文档任务不虚构 Red/Green（`.wally/versions/3f84e7245abcc75d/core/gates.md:23`）。
- 项目规则现状：`.wally/rules/README.md:6-9` 声明目录仅有说明文件，即「无额外项目规则」须如实记录。
- 外部权威页：单测规范见 `.wally/docs/unittest/unittest.md`、IT 规范见 `.wally/docs/integration_test/integration_test.md`（SOP 外部引用页，codewiki 不复制其正文）。

## Mock 与隔离规范（面向未来测试）

- 外部边界按 [集成总览](../integrations/index.md)：git 子进程（argv 可用假 git 包装脚本替换）、IDE 转录（fixture JSONL/index.json）、文件系统账本（临时目录 + `WALLY_TOKEN_CLAIMS` 重定向）。
- 钩子超时语义（SIGALRM 自杀）在测试中须以子进程包裹验证，不能进程内 mock 信号。
- 禁止 mock 被测行为本身：`normalize_usage` 不变式、`merge_store` 去重语义、`route` 正则匹配都必须用真实数据结构断言（纪律来源 `.wally/docs/unittest/unittest.md` 的 Mocks and fixtures 节）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 引入第三方依赖 | `AGENTS.md` 约束评估、`.wally/profiles/project.md:6` 版本策略、`.claude/hooks/_token_common.py:14-15` stdlib-only 前提（如影响钩子则禁止） | 全部冒烟重跑 |
| 新增可执行源码 | 本页映射表、[API 参考](../contracts/api-reference.md)、覆盖率门槛按 `.wally/versions/3f84e7245abcc75d/core/gates.md:22` 生效 | 对应单测 + 增量覆盖率 |
| 冒烟命令变更 | [Runbook](runbook-and-observability.md) 决策树、[错误码](../contracts/error-codes.md) | 逐条执行记录输出 |

运行期磁盘布局见 [部署与运行时](deployment-and-runtime.md)；仓库边界与黑盒清单见 [边界快照](boundary.md)。
