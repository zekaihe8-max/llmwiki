---
type: Source
title: "常驻智能体多数时间其实在休眠：Claude 和 Grok Bot 团队两场分享讲清何时唤醒、记住什么、何时开口"
title_en: "Always-on Agents Mostly Sleep: Claude and Grok Bot Teams Explain When to Wake, What to Remember, When to Speak"
description: "帖文对比 Anthropic William Hu 与 Grok Bot 团队 Lee Robinson 两场关于常驻智能体的分享，梳理唤醒、记忆、权限与回复的五大原语及落地差异。"
description_en: "The post compares Anthropic's William Hu and Grok Bot's Lee Robinson on always-on agents, outlining five primitives for wake-up, memory, permissions, and replies."
resource: https://x.com/shao__meng/status/2127302265241489430
tags: [agents, always-on, agent-harness, memory, computer-use]
sources:
  - id: shao-meng-always-on-agents-claude-grok
    resource: https://x.com/shao__meng/status/2127302265241489430
    title: "Always-on Agents Mostly Sleep: Claude and Grok Bot Teams Explain When to Wake, What to Remember, When to Speak"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:09:41+08:00
---

# 常驻智能体多数时间其实在休眠：Claude 和 Grok Bot 团队两场分享讲清何时唤醒、记住什么、何时开口

*Always-on Agents Mostly Sleep: Claude and Grok Bot Teams Explain When to Wake, What to Remember, When to Speak*

帖文称，Anthropic 的 William Hu 在「Building always-on agents」中指出常驻智能体多数时间休眠、被事件叫醒、每一轮称为一次运行；Grok Bot 团队的 Lee Robinson 在斯坦福 CS146S 讲座中表达相同观点，并说明 Grok Bot 如何在服务器上按需拉起 Firecracker 云电脑、用 Temporal 持久化工作流从中断处续跑。两侧都围绕事件收件箱、计时器、记忆、权限、发件箱等原语讨论何时唤醒、记住什么、何时开口，并提到 Opus 5.5 在长程编程基准上的费用比 Opus 5 低 78%。[^shao-meng-always-on-agents-claude-grok]

The post says Anthropic's William Hu, in "Building always-on agents," states that always-on agents mostly sleep, are woken by events, and each round is a run; Grok Bot's Lee Robinson expresses the same view in a Stanford CS146S lecture and explains how Grok Bot launches Firecracker cloud VMs on demand and resumes from interruptions via Temporal persistent workflows. Both sides discuss event inbox, timer, memory, permissions, and outbox primitives around when to wake, what to remember, and when to speak, and note Opus 5.5 costs 78% less than Opus 5 per solved task on a long-horizon coding benchmark.[^shao-meng-always-on-agents-claude-grok]

## 摘要 / Summary

- 常驻智能体多数时间处于休眠，由事件叫醒，每一轮称为一次运行，Anthropic 的 William Hu 与 Grok Bot 团队的 Lee Robinson 表达了相同观点。[^shao-meng-always-on-agents-claude-grok]
- Always-on agents mostly sleep, are woken by events, and each round is a run; Anthropic's William Hu and Grok Bot's Lee Robinson express the same view.[^shao-meng-always-on-agents-claude-grok]
- Opus 5.5 在长程编程基准上每解出一项任务的费用比 Opus 5 低 78%，一般工作负载大约低 40%。[^shao-meng-always-on-agents-claude-grok]
- Opus 5.5 costs 78% less per solved task on a long-horizon coding benchmark than Opus 5, and about 40% less for general workloads.[^shao-meng-always-on-agents-claude-grok]
- William Hu 提出五个原语：事件收件箱、计时器、记忆、权限、发件箱，形成事件进收件箱、运行读写记忆、发件箱回复用户的循环。[^shao-meng-always-on-agents-claude-grok]
- William Hu proposes five primitives—event inbox, timer, memory, permissions, outbox—forming a loop where events enter the inbox, runs read/write memory, and the outbox replies to users.[^shao-meng-always-on-agents-claude-grok]
- Grok Bot 用 Firecracker 微虚机作云电脑，空闲 2 分钟后停下，会话日志与记忆写入数据库，并用 Temporal 持久化工作流从中断处续跑。[^shao-meng-always-on-agents-claude-grok]
- Grok Bot uses Firecracker microVMs as cloud computers, stopping after 2 minutes idle, writing session logs and memory to a database, and resuming from interruptions via Temporal persistent workflows.[^shao-meng-always-on-agents-claude-grok]
- 两侧都建议对话超过 10 万 token、用户离开后，在缓存仍温热的 10 到 60 分钟窗口完成压缩，且所有压缩都是有损的。[^shao-meng-always-on-agents-claude-grok]
- Both sides suggest compressing conversations over 100k tokens after the user leaves, within a 10–60 minute warm-cache window; all compression is lossy.[^shao-meng-always-on-agents-claude-grok]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2127302265241489430)。 / Original: [link](https://x.com/shao__meng/status/2127302265241489430).
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)
- Topic: [Agent 进收件箱 / Agents in the inbox](../../topics/agent-in-inbox.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [智能体自动模式 / Agent auto mode](../../topics/agent-auto-mode.md)

[^shao-meng-always-on-agents-claude-grok]: Always-on Agents Mostly Sleep: Claude and Grok Bot Teams Explain When to Wake, What to Remember, When to Speak
