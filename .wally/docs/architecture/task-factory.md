---
kind: component
scope: task-factory
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/install-state.json, .wally/config.json, .wally/profiles/project.md, .wally/versions/3f84e7245abcc75d/plans-template/00-overview.md, .wally/versions/3f84e7245abcc75d/commit.md]
symbols: [create, execution_config, method_configured, templates, install-state.json, execution.json]
upstream: [overview/callchain-panorama.md, architecture/index.md]
downstream: [business/wf-sop-task-lifecycle.md, business/domain-models/sop-task-artifacts.md, contracts/configuration.md]
---

# 任务工厂（create_task.py + plans-template）

工厂组件：从不可变模板 + 项目执行配置装配出一个新的六阶段 SOP 任务目录。脚本自身零 Git 操作（`.wally/scripts/create_task.py:113` 错误文案与 `.wally/core/entry.md:10` 均明示 "The script performs no Git operations"），建目录走「临时目录 + 原子 rename」两段式（`:148-159`），避免半成品任务目录暴露给并发的路由扫描。

## 前置校验链（失败即拒绝建任务）

```text
python3 .wally/scripts/create_task.py YYYY-MM-DD_title --branch <branch> [--repo-root .]
  -> .wally/scripts/create_task.py:69 create(root, name, branch)
     ├─ [guard] name 全匹配 \d{4}-\d{2}-\d{2}_[\w.-]+ 且不以 . 结尾 :71-73
     │    └─ [fail] ValueError "task name must be YYYY-MM-DD_title without path separators"
     ├─ [guard] branch 非空、无 |`\n\r、且不在 main/master/HEAD :74-75
     ├─ [guard] .wally/install-state.json schema==2 且 steps==6 :83-87
     │    ├─ [translation_sources 非空] 拒绝：先完成项目翻译 :84-85
     │    └─ [revision 非 16 位 hex] ValueError "invalid SOP revision" :89-90
     ├─ [guard] 绑定规则四件套 workflow/gates/interaction/clarify 必须存在 :92-94
     ├─ [guard] 同名任务已存在 :96-97；同分支已被其他任务占用 :98-104
     ├─ [guard] .wally/profiles/project.md 必须可读 :108-109
     └─ execution_config(root) :26-53 校验 .wally/config.json schema==1
          ├─ [readiness==ready 但无 command/guide] ValueError :51-52
          └─ [字段类型异常] ValueError "invalid execution method/phase" :45-50
```

`inside()`（`:77-81`）复用 `is_relative_to`（`:11-17`，兼容 Python 3.6 的 containment 写法）拦截所有路径逃逸；模板渲染时 `{{STEPS}}` 与 `{{RULE_ROOT}}` 占位替换（`:64-65`），模板标题占位符（`[YYYY-MM-DD] <任务标题>` 的英文原文形态）与分支名注入 00-overview（`:111-113`，中英文标题占位各一套）。

## Deploy/IT 阶段的执行状态预判

任务创建时即把 `.wally/config.json` 的执行方法快照进任务目录 `execution.json`（`:114-115`），并对 04/05 两阶段预写「执行状态」注解（`:117-146`）：

| `execution.json` 状态组合 | 生成标记 | overview 落盘效果 |
|---|---|---|
| `readiness: pending` | `BLOCKED`（`:120-127`） | 注明缺口 gaps，要求向用户索取信息，绝不自动跳过 |
| command/guide 至少一项非空 | `PENDING` | 到阶段时执行客户方法 |
| 双空且非 pending | `SKIPPED`（`:137-143`） | 勾选 `- [x] 04. Deploy [SKIPPED: not configured]`，时间行记决策时刻 0s，注释 "decision time, not execution" |

该预判与 `.wally/profiles/project.md:20-21`（执行适配器）、`.wally/versions/3f84e7245abcc75d/commit.md:1-7`（提交规则）共同构成「跳过 ≠ 通过」语义链：SKIPPED 行在 06 Review 必须如实披露。

## 产物结构

任务目录由 `.wally/versions/3f84e7245abcc75d/plans-template/` 全量复制（`templates()` `:56-66`，steps 固定 6，`:57-58` 硬校验 "new task templates must retain all six phases"）：

```text
.wally/plans/<YYYY-MM-DD_title>/
  00-overview.md   # Meta 表 :5-21 / Progress :23-30 / Current phase :32-36 / Time log :38-46 / TOKEN_USAGE 标记 :49-53
  01-clarify.md ... 06-review-commit.md   # 六阶段工件
  execution.json    # .wally/config.json 的 deploy/it 快照
```

语言字段 `.wally/install-state.json:26`（本仓库为 `"en"`）决定 04/05 注解的中英文措辞分支（`.wally/scripts/create_task.py:123-128`）。字段级契约详见 [SOP 任务工件模型](../business/domain-models/sop-task-artifacts.md)。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 必须联动 | 必跑验证 |
|---|---|---|
| plans-template 任意文件 | `.wally/install-state.json:27-52 managed_files` 指纹、[任务工厂→路由] 下游 `.wally/scripts/sop_context.py:22-23 FILENAMES` | 新建临时任务后跑 `python3 .wally/scripts/sop_context.py` 确认 route 命中 |
| `execution_config` 校验规则 | `.wally/config.json`（当前 readiness pending + 4 条 gaps）、[配置字典](../contracts/configuration.md) | 构造非法 config.json 断言 ValueError 文案 |
| 任务命名正则 `:71` | `.wally/core/entry.md:10` 的 `YYYY-MM-DD_title` 文案、`.wally/versions/3f84e7245abcc75d/core/workflow.md:15` | 传非法名跑 main 应 `[ERROR]` 退出 1 |
| `managed_files` 哈希 | wally-init 升级流程（仓库外），本仓只读 | `sha256sum` 抽查两三个管理文件与 install-state 记录一致 |

入口命令契约与参数表见 [API 参考](../contracts/api-reference.md)；装配后的六阶段流转见 [SOP 任务生命周期](../business/wf-sop-task-lifecycle.md)；全景调用链见 [调用链全景](../overview/callchain-panorama.md)。
