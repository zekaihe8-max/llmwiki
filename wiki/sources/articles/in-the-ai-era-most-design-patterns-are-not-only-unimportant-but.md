---
type: Source
title: "AI 时代，大部分设计模式不仅不重要，甚至可能是有害的"
title_en: "In the AI Era, Most Design Patterns Are Not Only Unimportant but Potentially Harmful"
description: "AI 时代下，设计模式价值下降，应避免过早抽象，关注模块边界、数据结构与测试闭环，让 AI 按需重构。"
description_en: "In the AI era, the value of design patterns has declined; avoid premature abstraction, focus on module boundaries, data structures, and test loops, and let AI refactor on demand."
resource: https://x.com/dotey/status/2130010175675179317
tags: [design-patterns, ai-era, software-engineering, agents]
sources:
  - id: design-patterns-ai-era
    resource: https://x.com/dotey/status/2130010175675179317
    title: "In the AI Era, Most Design Patterns Are Not Only Unimportant but Potentially Harmful"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-08T08:38:16+08:00
---

# AI 时代，大部分设计模式不仅不重要，甚至可能是有害的

*In the AI Era, Most Design Patterns Are Not Only Unimportant but Potentially Harmful*

「帖文称」在 AI 时代，大部分设计模式不仅不重要，甚至可能是有害的；把大系统拆成职责独立的模块能帮 AI 减负，模块内部套太多设计模式会给 AI 添乱。真正重要的是软件工程和系统架构，即数据结构定义、模块边界划分和自动化测试闭环。[^design-patterns-ai-era]

The post claims that in the AI era most design patterns are not only unimportant but potentially harmful; splitting large systems into responsibility-independent modules helps AI reduce burden, while stuffing too many design patterns inside modules confuses AI. What truly matters is software engineering and system architecture: defining data structures, drawing module boundaries, and establishing automated test loops.[^design-patterns-ai-era]

## 摘要 / Summary

- 设计模式是前人从已有系统中归纳的代码组织套路，应先有场景再有模式，而非拿着模式找地方套。[^design-patterns-ai-era]
- Design patterns are code-organizing routines abstracted from existing systems; scenarios should precede patterns rather than patterns being forced onto scenarios.[^design-patterns-ai-era]
- Peter Norvig 1996 年分析发现，23 个经典模式中有 16 个在 Lisp、Dylan 等动态语言里要么不需要，要么简单得多。[^design-patterns-ai-era]
- Peter Norvig's 1996 analysis found that 16 of the 23 classic patterns are either unnecessary or much simpler in dynamic languages such as Lisp and Dylan.[^design-patterns-ai-era]
- AI 已学过所有模式，开发者讲清场景即可，代码改动成本大幅下降，变化来了再重构也来得及。[^design-patterns-ai-era]
- AI has learned all patterns; developers only need to describe the scenario, code-change costs have dropped sharply, and refactoring can wait until change actually arrives.[^design-patterns-ai-era]
- 提早套模式会把逻辑散布在十几个文件，智能体需层层跳转才能拼出完整流程，改动更容易漏掉某处。[^design-patterns-ai-era]
- Prematurely applying patterns scatters logic across many files, forcing agents to jump through layers to reconstruct the full flow and making changes more likely to miss something.[^design-patterns-ai-era]
- 应把精力放在定边界、理数据和搭验证闭环上，模块内部先用简单直接的代码跑起来，真有瓶颈时再让 AI 按需重构。[^design-patterns-ai-era]
- Effort should go into defining boundaries, organizing data, and building verification loops; run simple, direct code inside modules first, and let AI refactor on demand only when real bottlenecks appear.[^design-patterns-ai-era]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2130010175675179317)。 / Original: [link](https://x.com/dotey/status/2130010175675179317).
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [AI 代码与屎山上线双标 / AI code vs messy-code shipping double standard](../../topics/ai-code-vs-messy-code-double-standard.md)
- Topic: [代码重于规格 / Code over the spec](../../topics/code-over-spec.md)
- Topic: [项目指令与 Token 效率 / Project instructions and token efficiency](../../topics/agents-md-token-efficiency.md)

[^design-patterns-ai-era]: In the AI Era, Most Design Patterns Are Not Only Unimportant but Potentially Harmful
