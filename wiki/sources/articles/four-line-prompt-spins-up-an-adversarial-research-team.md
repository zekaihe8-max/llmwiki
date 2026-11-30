---
type: Source
title: "四行提示启动对抗式研究团队"
title_en: "Four-Line Prompt Spins Up an Adversarial Research Team"
description: "帖文称四行提示可让 Claude Code 启动一个基于外部证据、对抗评审和指标实验的研究团队。"
description_en: "A post claims four lines can make Claude Code spin up a research team driven by external evidence, adversarial review, and measured experiments."
resource: https://x.com/Voxyz_ai/status/2127115383467352102
tags: [agents, prompt-engineering, adversarial-review, research-automation, claude-code]
sources:
  - id: four-line-adversarial-research-prompt
    resource: https://x.com/Voxyz_ai/status/2127115383467352102
    title: "Four-Line Prompt Spins Up an Adversarial Research Team"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T08:35:36+08:00
---

# 四行提示启动对抗式研究团队

*Four-Line Prompt Spins Up an Adversarial Research Team*

帖文称，将四行提示粘贴到 Claude Code 后，会启动一个满配研究团队：先跨论文、失败案例、技术博客和 GitHub 仓库做大量检索并要求逐条引用，再由多个同模型子代理互相攻击，只保留至少两票通过的想法，并用小实验和自动研究循环验证指标。[^four-line-adversarial-research-prompt]

The post claims that pasting four lines into Claude Code spins up a maxed-out research team that searches broadly, cites sources, debates ideas adversarially, runs small experiments, and keeps only changes with improving metrics.[^four-line-adversarial-research-prompt]

## 摘要 / Summary

- 提示要求 Opus 5.5 high 做大量网络搜索，覆盖论文、失败案例、技术博客和 GitHub 仓库，并为每个主张引用来源。[^four-line-adversarial-research-prompt]
- The prompt asks Opus 5.5 high to perform extensive web searches across papers, failures, tech blogs, and GitHub repositories, citing a source for every claim.[^four-line-adversarial-research-prompt]
- 提示要求生成 4 个同模型子代理作为博士级辩手，每个想法由其他 3 个击倒，至少 2 个签字才保留，再由 Gemini 4 Neon high 给第二意见。[^four-line-adversarial-research-prompt]
- It spawns four sub-agents using the same model as PhD-level debaters; each idea must survive attacks from the other three and receive at least two sign-offs before Gemini 4 Neon high gives a second opinion.[^four-line-adversarial-research-prompt]
- 提示要求先测量当前基线，对幸存假设做小实验并测量成本，再逐个移除核心变更重测以证明其必要性。[^four-line-adversarial-research-prompt]
- It requires measuring the current baseline first, testing surviving hypotheses with small experiments, measuring cost, and removing each core change one at a time to prove it is necessary.[^four-line-adversarial-research-prompt]
- 选定路径后运行 autoresearch 循环，只有核心指标上升且其他指标不下降才保留变更，否则回滚，并输出前后数字与变更内容。[^four-line-adversarial-research-prompt]
- After a path is chosen, an autoresearch loop keeps a change only if the core metric rises and nothing else drops; otherwise it rolls back and ends with before/after numbers and what changed.[^four-line-adversarial-research-prompt]

## 相关 / Related

- 原文：[链接](https://x.com/Voxyz_ai/status/2127115383467352102)。 / Original: [link](https://x.com/Voxyz_ai/status/2127115383467352102).
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)

[^four-line-adversarial-research-prompt]: Four-Line Prompt Spins Up an Adversarial Research Team
