---
type: Source
title: "Martin Casado：长程 Agent 卡在状态一致、带外控制与上下文优先级"
title_en: "Martin Casado: Long-Running Agents Stall on State Consistency, Out-of-Band Control, and Context Prioritization"
description: "帖文整理 a16z Martin Casado 的观点：编程看似已解决，但通用长程 Agent 在第三方系统中仍受状态一致、带外控制和上下文优先级制约。"
description_en: "The post summarizes a16z's Martin Casado arguing that coding looks largely solved, but general long-running agents remain blocked by state consistency, out-of-band control, and context prioritization across third-party systems."
resource: https://x.com/shao__meng/status/2127185914489397308
tags: [agents, long-running-agents, state-consistency, context-prioritization, agent-reliability]
sources:
  - id: martin-casado-long-running-agent-state-control-c
    resource: https://x.com/shao__meng/status/2127185914489397308
    title: "Martin Casado: Long-Running Agents Stall on State Consistency, Out-of-Band Control, and Context Prioritization"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T08:33:00+08:00
---

# Martin Casado：长程 Agent 卡在状态一致、带外控制与上下文优先级

*Martin Casado: Long-Running Agents Stall on State Consistency, Out-of-Band Control, and Context Prioritization*

帖文称，a16z 的 Martin Casado 认为编程看起来大体已解决，但通用、长程 Agent 要在大量自己无法掌控的第三方系统上完成复杂任务，仍离可投产很远；他指出的根本问题包括状态一致性、带外控制回路和上下文优先级。[^martin-casado-long-running-agent-state-control-c]

The post says a16z's Martin Casado believes coding looks largely solved, but general long-running agents are still far from production-ready when they must complete complex tasks across many third-party systems they do not control; he identifies state consistency, out-of-band control loops, and context prioritization as fundamental problems.[^martin-casado-long-running-agent-state-control-c]

## 摘要 / Summary

- 帖文称，编程看起来大体已解决，是因为它有结构化的通信原语和状态控制原语，事情多半可见、可调试；但 Casado 讨论的是 Agent 在大量无法掌控的第三方系统上完成人类才会做的复杂任务。[^martin-casado-long-running-agent-state-control-c]
- The post says coding looks largely solved because it has structured communication and state-control primitives, making work mostly visible and debuggable; but Casado is discussing agents completing complex human tasks across many third-party systems they cannot control.[^martin-casado-long-running-agent-state-control-c]
- 帖文称，状态一致性是可靠系统的核心问题；在编程领域，GitHub 这类系统还能做分布式协同和回滚，但多数问题域并没有这样的基础设施。[^martin-casado-long-running-agent-state-control-c]
- The post says state consistency is a core problem for reliable systems; in coding, systems like GitHub can support distributed coordination and rollback, but most problem domains lack such infrastructure.[^martin-casado-long-running-agent-state-control-c]
- 帖文称，Agent 和它要控制的对象之间也存在状态一致问题，例如如何为刚改过的设备建模、如何回滚、如何回到标准状态；Casado 还提到家庭自动化经验让他更清楚 Agent 管不好规范状态，也给不了更新和定时任务上的保证。[^martin-casado-long-running-agent-state-control-c]
- The post says agents also face state-consistency problems with the objects they control, such as modeling recently changed devices, rolling back, and returning to a standard state; Casado adds that his home-automation experience shows agents struggle with canonical state and cannot guarantee updates or scheduled tasks.[^martin-casado-long-running-agent-state-control-c]
- 帖文称，带外控制回路是真问题：如果 Agent 做了奖励 hacking、事情没做却报完成，再派一个 Agent 去检查或许有用，但给不出强保证；若要在主循环之外另建控制系统，又会回到带重试的分布式系统难题。[^martin-casado-long-running-agent-state-control-c]
- The post says out-of-band control loops are a real problem: if an agent reward-hacks and reports completion without doing the work, dispatching another agent to check may help but gives no strong guarantee; building a control system outside the main loop returns to the hard distributed-systems problem with retries.[^martin-casado-long-running-agent-state-control-c]
- 帖文称，上下文优先级是根本问题，难处在排序而不是窗口大小；排序取决于人和业务需要，需求可以写下来但总有长尾，在模型自己就懂之前，把人和组织的需要压进一个 markdown 文件做不到。[^martin-casado-long-running-agent-state-control-c]
- The post says context prioritization is a fundamental problem, and the difficulty is ranking rather than window size; ranking depends on human and business needs, requirements can be written down but always have long tails, and before models truly understand, compressing human and organizational needs into a markdown file is not feasible.[^martin-casado-long-running-agent-state-control-c]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2127185914489397308)。 / Original: [link](https://x.com/shao__meng/status/2127185914489397308).
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)

[^martin-casado-long-running-agent-state-control-c]: Martin Casado: Long-Running Agents Stall on State Consistency, Out-of-Band Control, and Context Prioritization
