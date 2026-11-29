---
kind: downstream-contract
scope: git-cli
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .claude/hooks/_token_common.py, .codebuddy/scripts/token_report.py, git-basic.md]
symbols: [git branch --show-current, git symbolic-ref, git -C, subprocess.run, subprocess.check_output]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [architecture/sop-context-routing.md, architecture/token-collection-pipeline.md, business/wf-branch-collaboration.md]
---

# 下游契约：Git CLI（子进程调用）

本仓对 Git 的代码级调用共三处，全部走 `subprocess` 显式 argv（无 shell 拼接，符合安全基线）；学习文档 `git-*.md` 中的海量 git 命令属于教学内容而非代码调用，教学层的远程交互黑盒另见 [远程 Git 托管平台](remote-git-hosting.md)。

## 调用方 × 请求 × 返回解包全量表

| 调用方（源码锚） | 请求 argv（字典级展开） | 返回解包 | 失败语义 |
|---|---|---|---|
| `.wally/scripts/sop_context.py:90-92`（`route` 内） | `["git", "-C", <root>, "branch", "--show-current"]`，`timeout=3`，`universal_newlines=True` | `stdout.strip()` 为分支名；`returncode==0` 才采用 | 空分支 → `ValueError "Cannot route SOP without an actual Git branch"`（`:95`）；整体进 `error` 提示（`:410-411`），钩子模式降级为 scope 文案 |
| `.claude/hooks/_token_common.py:238-255`（`git_branch`，四客户端共用） | 依次尝试 `["git","symbolic-ref","--short","--quiet","HEAD"]` → 兜底 `["git","branch","--show-current"]`；`cwd=<repo>`、`stderr=DEVNULL`、`timeout=1`（常量 `GIT_TIMEOUT_SEC=1.0`，`:83`） | `out.decode("utf-8", errors="replace").strip()`，非空即返回 | 全部失败返回 `""` → 上游 `token_work_disabled("")` 判否、`find_task_dir` 返回 None，采集静默跳过 |
| `.codebuddy/scripts/token_report.py:66-78`（`git_branch`，报告器独立拷贝） | `["git", "branch", "--show-current"]`，`cwd=<repo>`、`stderr=DEVNULL`、`timeout=3` | 同上 decode + strip | 异常吞掉返回 `""` → `find_overview` 找不到任务 → stderr `[ERROR] Cannot find 00-overview.md for branch` 退出 1（`:452-455`） |

三处均为只读探测（不含任何写操作 / `--force` / ref 变更），所以无需重试与幂等设计；超时值按宿主预算分级（路由 3s / 钩子 1s / 报告 3s），与 [Token 采集管线](../../architecture/token-collection-pipeline.md) 的时限表对齐。

## 环境契约与防御性约束

- **cwd 与 `-C` 的二选一**：路由器用 `-C <root>` 显式指定仓库（`.wally/scripts/sop_context.py:91`），钩子与报告器用 `cwd=<repo>`（`.claude/hooks/_token_common.py:246`）——语义等价，但修改任一处时必须保持仓库定向不依赖进程当前目录。
- **stderr 静默**：钩子场景 `stderr=DEVNULL`（`:248`）防止 git 诊断污染钩子 stdout 的 JSON 协议（stdout 已被 `print(json.dumps(...))` 占用，见 `.wally/scripts/sop_context.py:461`）。
- **输出解码**：`errors="replace"`（`.claude/hooks/_token_common.py:250`）保证非常规字节不炸钩子；分支名随后参与 `.wally/plans/*/00-overview.md` 的 `BRANCH` 正则精确匹配（`.wally/scripts/sop_context.py:19,102-104`）。
- **无 PATH 假设之外的调用**：仓库内未发现 `sh -c`、字符串拼接 argv 或 `shell=True`；`create_task.py` 注释亦声明零 Git 操作（`.wally/scripts/create_task.py:113`）。

## 教学层 Git 命令与代码调用的边界

`git-basic.md:75-81` 等教学命令（branch/merge/checkout）与 `git-basic.md:24-31` 的 `reset --hard/reflog` 均为文档内容，本仓代码不会执行它们；唯一交集是教学文档描述的行为语义被 [SOP 路由引擎](../../architecture/sop-context-routing.md) 依赖的「分支 ↔ 任务绑定」机制复用（多人协作场景见 [分支协作流](../../business/wf-branch-collaboration.md)）。Agent 在被要求执行教学命令前须走用户授权流程（`AGENTS.md:52-56` 的 Commit/Push 授权边界）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| 分支探测命令更换（如改用 ` symbolic-ref` 单一命令） | 三处调用点 + `git_branch` 的双命令回退链 `.claude/hooks/_token_common.py:238-241` + 报告器拷贝 `.codebuddy/scripts/token_report.py:66-69` | 裸仓库 / detached HEAD 下跑三个入口确认兜底语义 |
| 超时常量调整 | `.claude/hooks/_token_common.py:83 GIT_TIMEOUT_SEC`、钩子 settings `timeout: 3`、[配置字典](../../contracts/configuration.md) | 人为挂起 git（wrapper 脚本）验证放弃路径 |
| stdout/stderr 通道语义 | 钩子 JSON 输出协议（`.wally/scripts/sop_context.py:461`） | 触发一次 PreToolUse 确认输出可被 `json.loads` 解析 |

上游入向 payload 到本契约的映射关系见 [拓扑与映射](../topology-and-mapping.md)；调用总览见 [集成总览](../index.md)。
