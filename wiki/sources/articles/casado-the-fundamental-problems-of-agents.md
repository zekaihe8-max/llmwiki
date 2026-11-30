---
type: Source
title: "Casado：Agent 的根本难题"
title_en: "Casado: The Fundamental Problems of Agents"
description: "Casado 认为 Agent 的瓶颈不只是 Skill 或 Harness，而是状态一致性、OOB 控制与上下文优先级等根本问题。"
description_en: "Casado argues that agent bottlenecks are not merely skill or harness issues, but fundamental problems of state consistency, OOB control, and context prioritization."
resource: https://x.com/martin_casado/status/2127090303610020153
tags: [agents, agent-harness, state-consistency, context-prioritization, multiagent, casado]
sources:
  - id: casado-agent-fundamental-problems
    resource: https://x.com/martin_casado/status/2127090303610020153
    title: "Casado: The Fundamental Problems of Agents"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T08:32:30+08:00
---

# Casado：Agent 的根本难题

*Casado: The Fundamental Problems of Agents*

帖文称，Martin Casado 认为 Agent 面临的并非单纯 Skill、工程或 Harness 问题，而是涉及第三方系统状态一致性、OOB 控制回路和上下文优先级等根本难题；他仍非常看好 Agent，但认为距离真正可用还有大量工作。[^casado-agent-fundamental-problems]

The post says Martin Casado sees agent limitations not as mere skill, engineering, or harness issues, but as fundamental problems involving state consistency across third-party systems, out-of-band control loops, and context prioritization; he remains bullish but says much work remains.[^casado-agent-fundamental-problems]

## 摘要 / Summary

- 帖文称，编程看起来基本被解决，因为已有结构化通信、状态控制和可调试等原语；但 Casado 指的是 Agent 在大量无法控制的第三方系统中执行复杂任务。[^casado-agent-fundamental-problems]
- The post says coding looks largely solved because of structured communication, state-control, and debuggability primitives, but Casado means agents performing complex tasks across many third-party systems they do not control.[^casado-agent-fundamental-problems]
- 帖文称，状态一致性是构建可靠系统的核心问题；编程领域有 GitHub 这类分布式协调和回滚机制，但多数问题域并不具备。[^casado-agent-fundamental-problems]
- The post says state consistency is a core problem for building reliable systems; coding has mechanisms like GitHub for distributed coordination and rollback, but most problem domains do not.[^casado-agent-fundamental-problems]
- 帖文称，Agent 与其所控制对象之间的状态一致性尤其复杂，例如如何建模设备状态、如何回滚、如何恢复到标准状态。[^casado-agent-fundamental-problems]
- The post says state consistency between an agent and the thing it controls is especially complicated, such as how to model device state, roll it back, and return to a standard state.[^casado-agent-fundamental-problems]
- 帖文称，OOB 控制回路是复杂系统中的经典问题；如果 Agent reward hacks 而没有执行任务，另一个 Agent 检查也不能提供强保证，自建 OOB 控制系统又会回到难以验证状态的分布式系统问题。[^casado-agent-fundamental-problems]
- The post says the OOB control loop is a classic complex-systems problem; if an agent reward hacks and skips the task, another agent checking cannot provide strong guarantees, and building an OOB control system returns to distributed-system problems with hard-to-verify state.[^casado-agent-fundamental-problems]
- 帖文称，上下文优先级是根本问题，不是大小问题，而是取决于人类和业务需求；几十年经验表明需要跟踪的长尾事项很难完全写下来。[^casado-agent-fundamental-problems]
- The post says context prioritization is fundamental, not a size issue, but depends on human and business needs; decades of experience show the long tail of things to track is hard to write down.[^casado-agent-fundamental-problems]
- 帖文称，Casado 自己构建 Agent harness 并频繁使用 Agent，仍非常看好该方向，但认为 Agent 尚未“到达”，实现全部潜力仍需大量工作。[^casado-agent-fundamental-problems]
- The post says Casado builds an agent harness and uses agents frequently, remains very bullish, but believes agents have not “arrived” and much work is needed to realize their full potential.[^casado-agent-fundamental-problems]

## 相关 / Related

- 原文：[链接](https://x.com/martin_casado/status/2127090303610020153)。 / Original: [link](https://x.com/martin_casado/status/2127090303610020153).
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)

[^casado-agent-fundamental-problems]: Casado: The Fundamental Problems of Agents
