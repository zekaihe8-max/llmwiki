---
type: Source
title: "多 Agent 编排器四层楼：模型如何呼叫队友与传话"
title_en: "Four-Story Multi-Agent Orchestrator: How Models Call Teammates and Pass Messages"
description: "宝玉转发 Erwin 对 T3 Code 和 Orca 的拆解，用四层楼比喻多 Agent 编排器的设计取舍。"
description_en: "Bao Yu forwards Erwin's teardown of T3 Code and Orca, using a four-story building metaphor for multi-agent orchestrator design trade-offs."
resource: https://x.com/dotey/status/2127694846206861746
tags: [agents, multi-agent, orchestration, design]
sources:
  - id: c5ff60df35b08ec7
    resource: https://x.com/dotey/status/2127694846206861746
    title: "Four-Story Multi-Agent Orchestrator: How Models Call Teammates and Pass Messages"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:03:22+08:00
---

# 多 Agent 编排器四层楼：模型如何呼叫队友与传话

*Four-Story Multi-Agent Orchestrator: How Models Call Teammates and Pass Messages*

「帖文称」宝玉引用 Erwin 对 T3 Code 和 Orca 两个开源编排工具的拆解，把多 Agent 编排器比作四层楼：模型如何知道能叫队友、队友之间如何传话、程序崩了怎么办、换模型会不会失忆，强调每一层只有取舍没有标准答案。[^c5ff60df35b08ec7]

The post says Bao Yu cites Erwin's teardown of open-source orchestration tools T3 Code and Orca, likening a multi-agent orchestrator to a four-story building: how models know they can call teammates, how teammates pass messages, what to do when the program crashes, and whether switching models causes amnesia, stressing that every layer involves trade-offs rather than standard answers.[^c5ff60df35b08ec7]

## 摘要 / Summary

- 帖文提到 Erwin 最近拆解了 T3 Code 和 Orca 两个开源编排工具。[^c5ff60df35b08ec7]
- The post mentions Erwin recently dissected two open-source orchestration tools, T3 Code and Orca.[^c5ff60df35b08ec7]
- 四层楼分别是：模型怎么知道能叫队友、队友之间怎么传话、程序崩了怎么办、换模型会不会失忆。[^c5ff60df35b08ec7]
- The four stories are: how models know they can call teammates, how teammates pass messages, what to do when the program crashes, and whether switching models causes amnesia.[^c5ff60df35b08ec7]
- 第一层涉及 MCP 还是命令行加 Skill；第二层涉及调函数还是信箱。[^c5ff60df35b08ec7]
- The first layer involves MCP or command line plus Skill; the second involves function calls or mailbox.[^c5ff60df35b08ec7]
- 第三层提到事务性发件箱和派单号；第四层提到总账加书签，只补缺的几轮。[^c5ff60df35b08ec7]
- The third layer mentions transactional outbox and dispatch numbers; the fourth mentions ledger plus bookmarks, only补缺 missing rounds.[^c5ff60df35b08ec7]
- 资料来源标注为 Erwin 的《How to Build a Multi-Agent Orchestrator from Scratch》。[^c5ff60df35b08ec7]
- The source is cited as Erwin's "How to Build a Multi-Agent Orchestrator from Scratch".[^c5ff60df35b08ec7]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2127694846206861746)。 / Original: [link](https://x.com/dotey/status/2127694846206861746).
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)

[^c5ff60df35b08ec7]: Four-Story Multi-Agent Orchestrator: How Models Call Teammates and Pass Messages
