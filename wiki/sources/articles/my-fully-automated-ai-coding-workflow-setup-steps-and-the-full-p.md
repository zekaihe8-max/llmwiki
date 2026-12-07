---
type: Source
title: "Vox 的全自动 AI 编码工作流：Paseo 多智能体设置步骤与完整提示词"
title_en: "My Fully Automated AI Coding Workflow: Setup Steps and the Full Prompt (Paseo Multi-Agent)"
description: "帖文介绍如何用 Paseo 多智能体协调器自动拆任务、派发编码与评审，并在上线前保留人工确认。"
description_en: "The post describes an automated Paseo multi-agent coding workflow that splits tasks, dispatches coding and review roles, and keeps human approval before production."
resource: https://x.com/Voxyz_ai/status/2129561525043990607
tags: [ai-coding, paseo, multi-agent, workflow, code-review]
sources:
  - id: 2943f1a060a815f2
    resource: https://x.com/Voxyz_ai/status/2129561525043990607
    title: "My Fully Automated AI Coding Workflow: Setup Steps and the Full Prompt (Paseo Multi-Agent)"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T08:26:14+08:00
---

# Vox 的全自动 AI 编码工作流：Paseo 多智能体设置步骤与完整提示词

*My Fully Automated AI Coding Workflow: Setup Steps and the Full Prompt (Paseo Multi-Agent)*

帖文称，作者在测试 Herdr、Orca、T3 Code 和 Paseo 后回到 Paseo，并认为 Opus 5.5 xhigh 最适合做协调器。整个流程可概括为三步：先定稿 PLAN.md 并锁定验收标准，再配置 Paseo 的工具、密钥与插件，最后把完整提示词交给协调器；协调器随后拆分任务、启动 Agent、运行评审与检查，并在需要时自动合并。[^2943f1a060a815f2]

The post says the author tested Herdr, Orca, T3 Code, and Paseo before returning to Paseo, with Opus 5.5 xhigh as the coordinator. The workflow has three steps: finalize PLAN.md with locked acceptance criteria, set up Paseo tools, secrets, and plugins, and send one prompt to the coordinator, which then splits tasks, starts agents, runs reviews and checks, and merges on its own.[^2943f1a060a815f2]

## 摘要 / Summary

- 作者先用 Claude Opus 5.5 high 编写需求与实现计划，再让 gpt-6.2-astra 找漏洞和矛盾，修订后的内容作为项目根目录的 PLAN.md，所有下游 Agent 严格照此执行。[^2943f1a060a815f2]
- The author first has Claude Opus 5.5 (high) write requirements and an implementation plan, then uses gpt-6.2-astra to find holes and contradictions; the revised file becomes PLAN.md in the project root and all downstream agents follow it strictly.[^2943f1a060a815f2]
- 角色分工包括协调器 Opus 5.5 xhigh、前端、后端 gpt-6.2-sol、只读评审、Astra、预合并测试 Gate，以及用 Gemini 4 做截图、UI 文案和选项的第二意见。[^2943f1a060a815f2]
- The roles include an Opus 5.5 xhigh coordinator, frontend, backend gpt-6.2-sol, read-only reviewer, Astra, a pre-merge test Gate, and Gemini 4 as a second opinion for screenshots, UI copy, and options.[^2943f1a060a815f2]
- 评审发现会按发生频率和严重程度各打 1 到 10 分，乘积低于 15 只记为 issue 而不改代码；涉及金钱、隐私或登录且严重度 8 以上的问题仍要修复。[^2943f1a060a815f2]
- Review findings are scored from 1 to 10 for frequency and severity; anything below a product of 15 is filed as an issue and the code stays unchanged, while issues touching money, privacy, or sign-in with severity 8 or more still get fixed.[^2943f1a060a815f2]
- 执行编码的 Agent 各自使用 worktree 并行工作，并在完成时把 READY 写到交接文件最后一行，因为 Paseo 的完成通知可能延迟或丢失。[^2943f1a060a815f2]
- Code-changing agents run in parallel using separate worktrees and write READY on the last line of a hand-over file when done, because Paseo completion notifications can be delayed or lost.[^2943f1a060a815f2]
- 即使 Gate 测试通过，推送到生产、修改线上数据库或涉及金钱的操作也必须先询问作者。[^2943f1a060a815f2]
- Even when the Gate passes, pushing to production, changing the live database, or anything involving money must first be confirmed with the author.[^2943f1a060a815f2]
- 作者启用 Paseo 的 Progress 与 File preview 插件，并可通过手机 Relay 连接主机查看进度、回答 Agent 的问题。[^2943f1a060a815f2]
- The author enables Paseo's Progress and File preview plugins and can connect from a phone via Relay to check progress and answer agents' questions.[^2943f1a060a815f2]

## 相关 / Related

- 原文：[链接](https://x.com/Voxyz_ai/status/2129561525043990607)。 / Original: [link](https://x.com/Voxyz_ai/status/2129561525043990607).
- Topic: [个人 Agent 当包工头调度编程 Agent / Personal agent as foreman over coding agents](../../topics/personal-agent-foreman-over-coding-agents.md)
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)

[^2943f1a060a815f2]: My Fully Automated AI Coding Workflow: Setup Steps and the Full Prompt (Paseo Multi-Agent)
