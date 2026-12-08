---
type: Source
title: "「100倍」Prompt拆解：用妄想目标让AI跳出架构框架"
title_en: "Deconstructing the \"100x\" Prompt: Using Outrageous Goals to Make AI Break Out of Architecture Frameworks"
description: "帖文拆解了一条通过设定100倍优化目标来迫使AI跳出现有架构、重新审视系统的Prompt，并介绍了Gemini探索、Claude验证、Codex实现的多模型工作流。"
description_en: "The post deconstructs a \"100x\" prompt that forces AI to break out of existing architecture by setting outrageous optimization goals, and introduces a multi-model workflow of Gemini exploration, Claude verification, and Codex implementation."
resource: https://x.com/Khazix0918/status/2130126462825243134
tags: [agents, prompt-engineering, multi-agent, ai-optimization]
sources:
  - id: 395e0a9c8bfdeb68
    resource: https://x.com/Khazix0918/status/2130126462825243134
    title: "Deconstructing the \"100x\" Prompt: Using Outrageous Goals to Make AI Break Out of Architecture Frameworks"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-08T19:44:53+08:00
---

# 「100倍」Prompt拆解：用妄想目标让AI跳出架构框架

*Deconstructing the "100x" Prompt: Using Outrageous Goals to Make AI Break Out of Architecture Frameworks*

帖文称，近期社区流行一条名为「100倍」的Prompt，核心是在不增加资源、不牺牲功能正确性与稳定性的前提下，要求系统某项能力提升100倍，从而迫使AI跳出现有架构和决策框架，从第一性原理重新审视问题。作者以排行榜缓存为例说明，10%的目标会沿现有方法优化，而100倍的目标会促使发现“预先计算并缓存”这类结构性盲点。作者实践中使用Gemini 4 Neon负责大胆探索、Claude负责独立验证、Codex负责工程实现，并配合/swarm多Agent并行，最终对AIHOT等项目合并了9个PR，但也提醒需警惕Gemini的幻觉，建议由Claude核查原始代码、数据与日志。[^395e0a9c8bfdeb68]

The post claims that a "100x" prompt is currently popular in the community: without adding resources or sacrificing functionality, correctness, and stability, ask the system to improve a capability by 100x, forcing AI to break out of existing architecture and decision frameworks and re-examine the problem from first principles. Using a leaderboard cache as an example, a 10% goal follows existing methods, while a 100x goal drives discovery of structural blind spots such as pre-computing and caching results. In practice, the author uses Gemini 4 Neon for bold exploration, Claude for independent verification, and Codex for engineering implementation, combined with /swarm multi-agent parallelism, ultimately merging 9 PRs for projects like AIHOT, while also warning about Gemini's hallucinations and recommending that Claude verify original code, data, and logs.[^395e0a9c8bfdeb68]

## 摘要 / Summary

- 帖文给出的万能模板为：“我希望在不增加资源、不牺牲任何功能、正确性、稳定性和可维护性的前提下，把这个系统的XX能力提升100倍。请从第一性原理出发，重新审视整个系统……”[^395e0a9c8bfdeb68]
- The post's universal template is: "I hope to improve the system's XX capability by 100x without increasing resources or sacrificing any functionality, correctness, stability, and maintainability. Please re-examine the entire system from first principles…"[^395e0a9c8bfdeb68]
- 作者将Gemini 4 Neon定位为探索角色，允许其提出匪夷所思方案；Claude负责独立验证并质疑方案；Codex负责工程实现。[^395e0a9c8bfdeb68]
- The author positions Gemini 4 Neon as the explorer, allowing it to propose outlandish solutions; Claude is responsible for independent verification and questioning; Codex handles engineering implementation.[^395e0a9c8bfdeb68]
- 作者使用/swarm多Agent并行功能，例如对AIHOT同时开启6路Agent探索不同优化方向。[^395e0a9c8bfdeb68]
- The author uses the /swarm multi-agent parallel feature, for example launching 6 agents simultaneously to explore different optimization directions for AIHOT.[^395e0a9c8bfdeb68]
- 作者提醒，Gemini的输出可能存在幻觉，验证时应让模型直接查看原始代码、数据和日志，而不仅阅读Gemini的报告。[^395e0a9c8bfdeb68]
- The author reminds that Gemini's output may contain hallucinations; during verification, models should directly inspect original code, data, and logs rather than only reading Gemini's report.[^395e0a9c8bfdeb68]
- 文中提到，100倍目标并不一定要真正实现100倍提升，其本质是让AI跳出框架，哪怕最终只优化5倍或10倍也可接受。[^395e0a9c8bfdeb68]
- The article notes that the 100x goal does not necessarily need to achieve a true 100x improvement; its essence is to make AI break out of the framework, and even a final 5x or 10x optimization is acceptable.[^395e0a9c8bfdeb68]

## 相关 / Related

- 原文：[链接](https://x.com/Khazix0918/status/2130126462825243134)。 / Original: [link](https://x.com/Khazix0918/status/2130126462825243134).
- Topic: [把目标抬到更野心直到摸清 AI 前沿 / Raise ambition until you find the AI frontier](../../topics/raise-ambition-until-ai-frontier.md)
- Topic: [个人 Agent 当包工头调度编程 Agent / Personal agent as foreman over coding agents](../../topics/personal-agent-foreman-over-coding-agents.md)
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)

[^395e0a9c8bfdeb68]: Deconstructing the "100x" Prompt: Using Outrageous Goals to Make AI Break Out of Architecture Frameworks
