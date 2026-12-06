---
type: Source
title: "他把 Greg Isenberg 的 Agent 七步指南整理得很清楚"
title_en: "Greg Isenberg's Agent seven-step guide clearly organized"
description: "帖文整理了 Greg Isenberg 从零开始使用 AI Agent 的七步指南，涵盖简报、记忆、Skills、评测、品味、并行与日程接入。"
description_en: "The post organizes Greg Isenberg's seven-step guide to using AI agents from scratch, covering briefs, memory, Skills, evals, taste, parallel execution, and tool/schedule integration."
resource: https://x.com/shao__meng/status/2129469645279338584
tags: [agents, ai-agents, workflow, productivity]
sources:
  - id: shao-meng-agent-seven-steps
    resource: https://x.com/shao__meng/status/2129469645279338584
    title: "Greg Isenberg's Agent seven-step guide clearly organized"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:15:10+08:00
---

# 他把 Greg Isenberg 的 Agent 七步指南整理得很清楚

*Greg Isenberg's Agent seven-step guide clearly organized*

「帖文称」Greg Isenberg 发布从零开始的七步 Agent 使用指南，认为模型本身差异不大，真正拉开差距的是模型周围的工作系统。前五步对应简报、记忆、Skills、评测和品味；后两步是并行运行以及接工具、放进日程。指南适用于本地工具（如 Claude Code、Codex）和云端工具（如 Grok Bot），并建议把记忆、Skills 和评测另存纯文本以便换工具。[^shao-meng-agent-seven-steps]

The post says Greg Isenberg released a seven-step guide to using AI agents from scratch, arguing that models are largely similar and the real differentiator is the work system around the model. The first five steps cover briefs, memory, Skills, evals, and taste; the last two cover parallel execution and connecting tools to a schedule. It applies to local tools such as Claude Code and Codex and cloud tools such as Grok Bot, and recommends saving memory, Skills, and evals as plain text for portability.[^shao-meng-agent-seven-steps]

## 摘要 / Summary

- 前五步分别是写简报、建立记忆、自己写 Skill、用评测检验、写下品味并主动出手。[^shao-meng-agent-seven-steps]
- The first five steps are writing a brief, building memory, authoring a Skill, validating with evals, and defining taste while taking initiative.[^shao-meng-agent-seven-steps]
- 记忆建议用纯文本文件夹，核心文件为 AGENTS.md（Claude Code 用 CLAUDE.md），会话长后新开并留 handoff.md。[^shao-meng-agent-seven-steps]
- Memory is recommended as a plain-text folder centered on AGENTS.md (CLAUDE.md for Claude Code); start a new session with a handoff.md when conversations get long.[^shao-meng-agent-seven-steps]
- Skill 写成一页 SKILL.md，顶部 description 决定是否被调用，新开空白会话仅凭该 Skill 即可检验是否写完。[^shao-meng-agent-seven-steps]
- A Skill is written as a one-page SKILL.md whose top description determines invocation; it is complete only if a blank session using solely that Skill can finish the task.[^shao-meng-agent-seven-steps]
- 评测准备约 20 个真实案例，至少三分之一要难，另留 5 个不看的调参案例，通过率到 95% 即可停。[^shao-meng-agent-seven-steps]
- Evals prepare about 20 real cases, at least one-third difficult, with 5 held-out tuning cases; stop when pass rate reaches 95%.[^shao-meng-agent-seven-steps]
- 第七步一次接一个工具，先从只读邮箱和日历开始，早间简报和晚间复盘只起草不发送，先经批准后再考虑自动运行。[^shao-meng-agent-seven-steps]
- Step seven connects one tool at a time, starting with read-only email and calendar; morning briefings and evening reviews only draft, not send, and require approval before autonomous operation.[^shao-meng-agent-seven-steps]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2129469645279338584)。 / Original: [link](https://x.com/shao__meng/status/2129469645279338584).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [智能体自动模式 / Agent auto mode](../../topics/agent-auto-mode.md)
- Topic: [Agent 进收件箱 / Agents in the inbox](../../topics/agent-in-inbox.md)

[^shao-meng-agent-seven-steps]: Greg Isenberg's Agent seven-step guide clearly organized
