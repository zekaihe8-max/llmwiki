---
type: Source
title: "Gorden 归纳：提示词工程的断舍离、硬约束与消融实验"
title_en: "Gorden's Summary: Prompt Engineering Decluttering, Hard Constraints, and Ablation Studies"
description: "Gorden 归纳土豆姐的提示词方法：用代码与硬约束替代自然语言文档，并通过消融实验验证保留价值。"
description_en: "Gorden summarizes Poteto's prompt method: replace natural-language docs with code and hard constraints, and validate retention via ablation studies."
resource: https://x.com/Gorden_Sun/status/2129859418980589924
tags: [agents, prompt-engineering, context-efficiency, code-over-spec]
sources:
  - id: gorden-sun-prompt-engineering-2027
    resource: https://x.com/Gorden_Sun/status/2129859418980589924
    title: "Gorden's Summary: Prompt Engineering Decluttering, Hard Constraints, and Ablation Studies"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T20:05:35+08:00
---

# Gorden 归纳：提示词工程的断舍离、硬约束与消融实验

*Gorden's Summary: Prompt Engineering Decluttering, Hard Constraints, and Ablation Studies*

帖文称，马上2027年了，提示词工程还能有此奇效；土豆姐的这段提示词可以大幅削减默认提示词占用的上下文，且任务质量不下降。核心内容包括：对所有给 AI 看的自然语言文档做断舍离，重复代码已实现的直接删，能用代码约束的改写成代码，仅留机器无法判断的人类经验或审美作为候选；把软约束转化为 Linter、类型系统、编译器检查、单元测试或 CI 规则后删除原文档；对无法删除的候选文档，通过对照消融实验科学评估，无显著提升就全删掉。[^gorden-sun-prompt-engineering-2027]

The post claims that as 2027 approaches, prompt engineering remains effective; Poteto's prompt can significantly reduce default prompt context usage without lowering task quality. Core content includes decluttering all natural-language docs shown to AI—deleting those duplicating implemented code, rewriting code-constrainable content as code, and keeping only human experience or aesthetics machines cannot judge as candidates; converting soft constraints into linters, type systems, compiler checks, unit tests, or CI rules and deleting the original docs; and using ablation studies to scientifically evaluate undeletable candidate docs, deleting all if there is no significant improvement.[^gorden-sun-prompt-engineering-2027]

## 摘要 / Summary

- 帖文提到土豆姐（@poteto）的提示词可以大幅削减默认提示词占用的上下文，且任务质量不下降。[^gorden-sun-prompt-engineering-2027]
- The post mentions Poteto's (@poteto) prompt can significantly reduce default prompt context usage without lowering task quality.[^gorden-sun-prompt-engineering-2027]
- 第一步是断舍离：列出所有给 AI 看的自然语言文档，重复代码已实现内容的直接删，能用代码约束的改写成代码，仅留机器无法判断的人类经验或审美作为候选。[^gorden-sun-prompt-engineering-2027]
- Step one is decluttering: list all natural-language docs shown to AI, delete those duplicating implemented code, rewrite code-constrainable content as code, and keep only human experience or aesthetics machines cannot judge as candidates.[^gorden-sun-prompt-engineering-2027]
- 第二步是硬约束替代软约束：将“请不要在 A 目录引入 B 模块”“变量必须用驼峰命名”等内容写入 Linter、类型系统、编译器检查、单元测试或 CI 规则，然后删除原文档。[^gorden-sun-prompt-engineering-2027]
- Step two replaces soft constraints with hard constraints: write rules such as “do not import module B in directory A” and “variables must use camelCase” into linters, type systems, compiler checks, unit tests, or CI rules, then delete the original docs.[^gorden-sun-prompt-engineering-2027]
- 第三步是用数据说话：对无法删除的候选文档设计对照消融实验，比较有无这些文档时 AI 写出的代码是否变好，无显著提升就全删掉。[^gorden-sun-prompt-engineering-2027]
- Step three uses data to speak: design ablation studies for undeletable candidate docs, comparing AI code quality with and without them, and delete all if there is no significant improvement.[^gorden-sun-prompt-engineering-2027]
- 帖文回复了 @poteto 12 月 3 日的推文，该推文建议审计仓库中非结构化的 Agent 面向文本（如 AGENTS.md、skills、Cursor 规则、架构/规格 Markdown），尽可能替换为可执行代码、类型、Lint 和测试，并经验性证明哪些文本有价值。[^gorden-sun-prompt-engineering-2027]
- The post replies to @poteto's December 3 tweet, which suggests auditing unstructured agent-facing text in a repo (e.g., AGENTS.md, skills, Cursor rules, architecture/spec Markdown), replacing as much as possible with executable code, types, lint, and tests, and empirically proving which text is valuable.[^gorden-sun-prompt-engineering-2027]

## 相关 / Related

- 原文：[链接](https://x.com/Gorden_Sun/status/2129859418980589924)。 / Original: [link](https://x.com/Gorden_Sun/status/2129859418980589924).
- Topic: [项目指令与 Token 效率 / Project instructions and token efficiency](../../topics/agents-md-token-efficiency.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [代码重于规格 / Code over the spec](../../topics/code-over-spec.md)

[^gorden-sun-prompt-engineering-2027]: Gorden's Summary: Prompt Engineering Decluttering, Hard Constraints, and Ablation Studies
