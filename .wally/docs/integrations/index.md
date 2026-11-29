---
kind: panorama
scope: integrations-overview
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .claude/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codebuddy/scripts/token_report.py, .codebuddy/settings.json, .codex/hooks.json, .cursor/hooks.json, .claude/settings.json, git-basic.md]
symbols: [upstream clients, downstream targets, git subprocess, IDE transcripts, file ledgers, remote hosting]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/git-cli.md, integrations/downstream/ide-session-stores.md, integrations/downstream/remote-git-hosting.md]
---

# 集成总览：双向「上游有谁 ↔ 下游调谁」拓扑

## 上游入向（谁调用本仓）

| 上游 | 入向形态（接线锚） | 本仓受理点 |
|---|---|---|
| IDE 宿主（CodeBuddy/Claude/Cursor/Codex） | 钩子事件 stdin JSON（`payload{tool_name, tool_input, cwd, session_id, transcript_path, prompt}`） | `sop_context.py --hook`（`check_tool:369-391`）、四采集器 `main` |
| Agent / 人工 CLI | `python3` 命令行 argv | `.wally/scripts/sop_context.py:394`、`.wally/scripts/create_task.py:164`、`.codebuddy/scripts/token_report.py:430` |
| 用户（聊天通道） | 逐字 `CONFIRM SOP <hex12>` 回复 | `accept_confirmation:348-366`（经 UserPromptSubmit 钩子捕获） |
| SOP 六阶段流程 | 阶段工件读写约定 | [WF-1](../business/wf-sop-task-lifecycle.md) |

## 下游出向（本仓调谁）

| 下游系统 | 出向形态 | 独立契约页 | 字典 Key 展开 |
|---|---|---|---|
| Git CLI | subprocess argv ×3 处（只读探测） | [git-cli.md](downstream/git-cli.md) | 是（argv/解包/失败语义全表） |
| IDE 会话存储 + 文件系统账本 | 只读转录 + 写 token.json/claims/确认账/调试日志 | [ide-session-stores.md](downstream/ide-session-stores.md) | 是（写入 12 键 + 读侧黑盒字段面） |
| 远程 Git 托管平台 | 教学文档层命令/错误字面量（零代码调用，外部黑盒） | [remote-git-hosting.md](downstream/remote-git-hosting.md) | 是（命令参数面 + 错误回显） |

无 HTTP/gRPC/MQ 下游（全仓零网络 import）；所有「传输底座」即 subprocess 与文件系统，业务封装层（`.claude/hooks/_token_common.py:294-666` 的归一化/合并/仲裁）已完成字典级展开，无三明治夹心盲区。

## 双边拓扑

```mermaid
graph LR
    U1["IDE 宿主 (4家)"] -->|"stdin JSON 事件"| S1
    U2["Agent CLI"] -->|"argv"| S1
    S1["sop_context.py"] -->|"subprocess"| G["git CLI"]
    U1 -->|"Stop 事件"| S2["collectors x4"]
    S2 -->|"共享底座"| S3["_token_common.py"]
    S3 -->|"读转录"| T["IDE 会话存储"]
    S3 -->|"写台账/账本"| F["token.json + claims + 确认账"]
    S4["token_report.py"] -->|"汇总回写"| F
    S2 -.->|"教学文档层"| R["远程托管平台"]
```

入向 payload 到出向字典的逐字段映射（含 `normalize_usage` 折叠表与正则族）见 [拓扑与映射](topology-and-mapping.md)；出向字典键全集见三个下游契约页。组件视角的管线机制见 [Token 采集管线](../architecture/token-collection-pipeline.md)。

## 维护与扩展规约

- 新增下游系统时：先建 `integrations/downstream/<target>.md`（模板要素：上游调用方表 + 完整请求/返回字典 Key 表），再把边补进本页「下游出向」表与拓扑图，最后在 `.wiki-meta.json` 的 `moduleTree` 登记依赖边。
- 新增客户端时：接线配置入 [多客户端分发](../architecture/multi-client-distribution.md)，采集差异并入 [Token 采集管线](../architecture/token-collection-pipeline.md) 差异表，本页上游表同步加行。
- 字段拼写变更（如 IDE usage 键更名）：仅改 [拓扑与映射](topology-and-mapping.md) 的 `normalize_usage` 折叠表与对应下游契约页的读侧表，两处必须同一次提交内联动。
