---
type: Source
title: "AI 大型机时代终结：智能体转向横向规模化"
title_en: "The Mainframe Era of AI Is Ending"
description: "帖文称编码智能体正从一人一智能体的垂直模式，转向多智能体横向协作，需要全局状态、消息总线与治理。"
description_en: "The post argues that coding agents are moving from vertical, one-to-one human supervision toward horizontal multi-agent coordination that needs global state, messaging, and governance."
resource: https://x.com/rauchg/status/2127907745345229302
tags: [agents, coordination, multi-agent, governance]
sources:
  - id: a7d5333d3e44f08b
    resource: https://x.com/rauchg/status/2127907745345229302
    title: "The Mainframe Era of AI Is Ending"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T08:29:41+08:00
---

# AI 大型机时代终结：智能体转向横向规模化

*The Mainframe Era of AI Is Ending*

Guillermo Rauch 的帖文称，云计算曾推动系统从垂直的大型单体转向横向的商品化硬件与容错设计；如今智能体在组织中的运作也在发生同样变化：从工程师与智能体大致 1:1 的监督关系，转向多个智能体彼此协作、由人类参与治理的新阶段。[^a7d5333d3e44f08b]

Guillermo Rauch's post argues that cloud computing pushed systems from vertical, monolithic machines toward horizontal, fault-tolerant commodity hardware, and that agents inside organizations are undergoing a similar shift: from roughly one engineer per agent toward coordinated multi-agent work supervised by humans.[^a7d5333d3e44f08b]

## 摘要 / Summary

- 帖文称，早期编码智能体时代大致是工程师与智能体 1:1 映射，Jira、GitHub Issues、Linear 和 Slack 等既有组织原语已经够用。[^a7d5333d3e44f08b]
- The post says the first era of coding agents was roughly a 1:1 mapping between engineers and agents, where existing organizational primitives such as Jira, GitHub Issues, Linear, and Slack were sufficient.[^a7d5333d3e44f08b]
- 新阶段的核心是把智能体横向扩展，并让智能体之间协同；帖文强调需要“消息总线”或“全局状态”来避免重复劳动。[^a7d5333d3e44f08b]
- The new era is about scaling agents horizontally and coordinating agent-to-agent work; the post emphasizes the need for a message bus or global state to avoid duplicated effort.[^a7d5333d3e44f08b]
- 帖文提到，在 Vercel 内部转型时，工程师曾同时重复解决同一个问题三到四次，因为缺少协调基础设施。[^a7d5333d3e44f08b]
- The post mentions that during Vercel's internal transition, engineers solved the same problem three or four times at once because there was no coordination infrastructure.[^a7d5333d3e44f08b]
- Vercel Board 被描述为智能体工作的 Redux 或 etcd，提供全局视图，并且支持自带后端与存储。[^a7d5333d3e44f08b]
- Vercel Board is described as a Redux or etcd for agentic work, providing a global view while allowing teams to bring their own backend and storage.[^a7d5333d3e44f08b]
- 帖文称，智能体失败时另一个智能体可以接手工作，从而形成容错；大规模智能体协调既可能带来突破，也可能带来事故。[^a7d5333d3e44f08b]
- The post says that if one agent fails, another can pick up the work, creating fault tolerance, while large-scale agent coordination can bring both breakthroughs and incidents.[^a7d5333d3e44f08b]
- Rauch 主张，组织应拥有一个自己可控的看板层，以实现更受治理、更可扩展、更具成本效率的智能体系统。[^a7d5333d3e44f08b]
- Rauch argues that organizations should own a board layer they control to achieve a more governed, more scalable, and more cost-efficient agent system.[^a7d5333d3e44f08b]

## 相关 / Related

- 原文：[链接](https://x.com/rauchg/status/2127907745345229302)。 / Original: [link](https://x.com/rauchg/status/2127907745345229302).
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)

[^a7d5333d3e44f08b]: The Mainframe Era of AI Is Ending
