---
type: Source
title: "Lauren 的六套 Coding Agent 方法论"
title_en: "Lauren's Six Coding Agent Methods"
description: "小墨整理 Lauren 关于并发、验证、提示词、Lint、子 Agent 和上下文管理的六套 AI 编程方法。"
description_en: "A digest of Lauren's six methods for running coding agents, from empirical verification to context management."
resource: https://x.com/xiaomovps/status/2129090073253826888
tags: [coding-agent, agent-verification, context-engineering, code-over-spec]
sources:
  - id: 254fc7beec7def79
    resource: https://x.com/xiaomovps/status/2129090073253826888
    title: "Lauren's Six Coding Agent Methods"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T19:58:33+08:00
---

# Lauren 的六套 Coding Agent 方法论

*Lauren's Six Coding Agent Methods*

帖文称，Grok Bot 团队的 Lauren 擅长管理 Coding Agent 并让 AI 写出靠谱的生产代码；作者整理其在 X 上的演讲、长文和 pstack 技能库，归纳出六套方法，核心是用规则、验证和证据约束 AI 编程。[^254fc7beec7def79]

The post says Lauren from the Grok Bot team is skilled at managing coding agents and producing reliable production code; it summarizes six methods from her talks, posts, and pstack skills around rules, verification, and evidence-driven AI coding.[^254fc7beec7def79]

## 摘要 / Summary

- 先跑稳单 Agent 链路再谈并发：作者称 Lauren 拆解的 2500 个 PR 中，新功能不到 20%，多数是修 Bug、性能优化和清理代码。[^254fc7beec7def79]
- Stabilize one agent pipeline before parallelizing: the author says Lauren's 2,500 PRs were mostly bug fixes, performance work, and cleanup rather than new features.[^254fc7beec7def79]
- 验证优先于代码评审：帖文称应要求 Agent 复现问题、修改后跑真实应用并提交截图或脚本证据，并发和状态机问题可用 TLA+ 或 Lean 4 找反例。[^254fc7beec7def79]
- Verification outranks code review: the post says agents should reproduce issues, run the real app after fixes, and provide screenshots or scripts, using TLA+ or Lean 4 for concurrency and state-machine counterexamples.[^254fc7beec7def79]
- 提示词加入实证和极端目标：帖文称极端目标可迫使模型重构而非打补丁，be empirical 或 prove empirically 可减少模型凭感觉声称已修复。[^254fc7beec7def79]
- Prompts should demand empirical proof and ambitious goals: the post says extreme goals push restructuring over patches, while empirical phrasing reduces unsupported fix claims.[^254fc7beec7def79]
- 把纠错固化到工程结构：帖文建议优先改架构和类型，其次用自定义 Lint 与 CI 拦截，最后才把提醒写入 AGENTS.md 或 Skill。[^254fc7beec7def79]
- Turn corrections into engineering structure: the post recommends fixing architecture and types first, then custom lints and CI, and only then AGENTS.md or skills.[^254fc7beec7def79]
- 用子 Agent 清理注释后门：帖文称 Lauren 的 Comment Sicko（/no-comments）子 Agent 会在提 PR 前清除借口注释和 lint-disable，迫使模型修复根因。[^254fc7beec7def79]
- Use a subagent to close comment loopholes: the post says Lauren's Comment Sicko (/no-comments) subagent removes excuse comments and lint-disables before PRs, forcing root-cause fixes.[^254fc7beec7def79]
- 保护主上下文并交叉评审：帖文建议长日志和脏活交给子 Agent，动手前让 AI 复述目标，失败两次再换模型，关键代码让多模型互相挑刺。[^254fc7beec7def79]
- Protect the main context and cross-review: the post says delegate noisy work to subagents, align by restating goals, switch models after two failures, and use multi-model review for critical code.[^254fc7beec7def79]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129090073253826888)。 / Original: [link](https://x.com/xiaomovps/status/2129090073253826888).
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [代码重于规格 / Code over the spec](../../topics/code-over-spec.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [LLM 形式化验证 / LLM formal verification](../../topics/llm-formal-verification.md)

[^254fc7beec7def79]: Lauren's Six Coding Agent Methods
