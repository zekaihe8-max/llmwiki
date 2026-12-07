---
type: Source
title: "AGY CLI 的 1M 上下文与权限状态栏配置"
title_en: "AGY CLI 1M Context and Permission/Status-Line Configuration"
description: "帖文称 AGY CLI 比 Antigravity App 默认上下文更大，并可配置权限与状态栏。"
description_en: "The post claims AGY CLI has a larger default context than Antigravity App and can be customized with permission and status-line settings."
resource: https://x.com/xiaomovps/status/2129550170119377026
tags: [antigravity, cli, context, permissions, statusline]
sources:
  - id: antigravity-cli-context-permissions
    resource: https://x.com/xiaomovps/status/2129550170119377026
    title: "AGY CLI 1M Context and Permission/Status-Line Configuration"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T08:27:17+08:00
---

# AGY CLI 的 1M 上下文与权限状态栏配置

*AGY CLI 1M Context and Permission/Status-Line Configuration*

小墨同学在帖文称，Antigravity App 默认上下文大小为 512K，而 AGY CLI 默认可给到 1M 上下文；他认为 AGY CLI 在长仓库任务与自定义工作流上更顺手。[^antigravity-cli-context-permissions]

In the post, @xiaomovps says Antigravity App defaults to a 512K context while AGY CLI defaults to 1M, and he finds AGY CLI handier for long repository tasks and custom workflows.[^antigravity-cli-context-permissions]

## 摘要 / Summary

- 帖文称 AGY App 默认上下文大小为 512K，而 AGY CLI 的模型默认上下文大小为 1M。[^antigravity-cli-context-permissions]
- The post says AGY App defaults to a 512K context, while AGY CLI defaults to a 1M model context.[^antigravity-cli-context-permissions]
- 权限控制可在 CLI 中通过 /permissions，或在 ~/.gemini/antigravity-cli/settings.json 的 permissions 中配置。[^antigravity-cli-context-permissions]
- Permission control can be configured via /permissions in the CLI or in the permissions section of ~/.gemini/antigravity-cli/settings.json.[^antigravity-cli-context-permissions]
- 常用的只读命令如 git status、ls、cat、diff 可放入 allow 白名单，而 git push 或修改 .env 等高危操作可留给 ask 和 deny。[^antigravity-cli-context-permissions]
- Read-only commands such as git status, ls, cat, and diff can be placed in the allow list, while high-risk actions such as git push or modifying .env can be assigned to ask and deny.[^antigravity-cli-context-permissions]
- 官方 settings.json 支持挂 statusLine 脚本，每次状态变动 CLI 会把实时 JSON 传给脚本，并支持多行和彩色进度条。[^antigravity-cli-context-permissions]
- The official settings.json supports a statusLine script; on each state change the CLI feeds real-time JSON to the script and supports multiple lines and colored progress bars.[^antigravity-cli-context-permissions]
- 状态栏可展示当前模型、思考档位、上下文进度条、5 小时和每周剩余额度重置倒计时、Git 分支、未提交改动、子代理数量和沙盒开关。[^antigravity-cli-context-permissions]
- The status line can show the current model, thinking level, context progress bar, reset countdowns for 5-hour and weekly quota, Git branch, uncommitted changes, subagent count, and sandbox toggle.[^antigravity-cli-context-permissions]
- 帖文称 App 适合看图、划词改局部或图省事，想拉满 1M 上下文和深度折腾工作流则建议配置 AGY CLI。[^antigravity-cli-context-permissions]
- The post says the App is suitable for viewing images, editing selected fragments, or convenience, while AGY CLI is recommended for maximizing the 1M context and deeply customizing workflows.[^antigravity-cli-context-permissions]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129550170119377026)。 / Original: [link](https://x.com/xiaomovps/status/2129550170119377026).
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [编程 Agent 体验与额度 / Coding agent UX vs quota](../../topics/coding-agent-ux-vs-quota.md)
- Topic: [UX、DX 与 AX / UX, DX, and AX](../../topics/ux-dx-and-ax.md)

[^antigravity-cli-context-permissions]: AGY CLI 1M Context and Permission/Status-Line Configuration
