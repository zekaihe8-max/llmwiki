---
type: Source
title: "Dan Fein 的 Van Dyck 循环：让 Claude Projects 学会品味"
title_en: "Dan Fein's Van Dyck Loop for Teaching Claude Projects Taste"
description: "帖文称，Anthropic 的 Dan Fein 用宽批注、重复反馈归纳、盲测和 Skill 化，让 Claude Projects 逐步学会用户品味。"
description_en: "The post says Anthropic's Dan Fein uses broad notes, repeated-feedback distillation, blind tests, and Skills to help Claude Projects learn a user's taste."
resource: https://x.com/shao__meng/status/2128393948716757441
tags: [claude-projects, van-dyck-loop, skills, memory, taste-learning, prompting]
sources:
  - id: claude-projects-van-dyck-taste-loop
    resource: https://x.com/shao__meng/status/2128393948716757441
    title: "Dan Fein's Van Dyck Loop for Teaching Claude Projects Taste"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T20:08:46+08:00
---

# Dan Fein 的 Van Dyck 循环：让 Claude Projects 学会品味

*Dan Fein's Van Dyck Loop for Teaching Claude Projects Taste*

帖文称，Anthropic 团队负责 Claude 发布的 Dan Fein 分享了一套「Van Dyck 循环」：把反复出现的修改意见写宽、积累在 Claude Projects 的历史对话中，再用一条提示词把跨任务重复反馈归纳成可验证的原则，最终写成 Skill 并配合 Memory 使用。[^claude-projects-van-dyck-taste-loop]

The post says Dan Fein, who leads Claude releases at Anthropic, shared a “Van Dyck loop”: broad feedback accumulates in Claude Projects history, and one prompt distills repeated cross-task notes into testable principles that become Skills backed by Memory.[^claude-projects-van-dyck-taste-loop]

## 摘要 / Summary

- 帖文称，他先在已有的 Claude Projects 里工作，由主对话协调可并行的线程，并保留旧线程和反馈，让 Claude 看见从初稿到定稿的全部修改意见。[^claude-projects-van-dyck-taste-loop]
- The post says he works inside existing Claude Projects, where a main conversation coordinates parallel threads and older threads and feedback remain visible so Claude can see all edits from draft to final.[^claude-projects-van-dyck-taste-loop]
- 帖文称，他会把批注写宽，例如把「这个单元格的内边距不对」改成「请把所有单元格的内边距都修一下」，让 Claude 一并修正同类问题。[^claude-projects-van-dyck-taste-loop]
- The post says he writes broader notes, for example changing “this cell's padding is wrong” to “fix the padding on all cells,” so Claude corrects the same class of issues together.[^claude-projects-van-dyck-taste-loop]
- 帖文称，反复出现的修改意见会被提示词归纳成原则，并写明适用的工作类型和依据；如果某条其实是固定规则，就直接写入 Memory。[^claude-projects-van-dyck-taste-loop]
- The post says repeated feedback is distilled by a prompt into principles with applicable work type and rationale; if a note is actually a fixed rule, it is written directly into Memory.[^claude-projects-van-dyck-taste-loop]
- 帖文称，原则获批后要做盲测：Claude 用旧需求分别生成带原则和不带原则的稿子，在不知道哪版用了原则的情况下对照已认可范例打分。[^claude-projects-van-dyck-taste-loop]
- The post says approved principles undergo a blind test: Claude generates drafts with and without the principle from old requests, then scores them against approved examples without knowing which used it.[^claude-projects-van-dyck-taste-loop]
- 帖文称，通过盲测后，原则会写入对应类型的 Skill，并在 Memory 留一行指针；已定稿也可存进该 Skill 作为对照样例。[^claude-projects-van-dyck-taste-loop]
- The post says that after passing the blind test, the principle is written into a Skill of the relevant type, with a pointer line in Memory; finalized drafts may also be stored in the Skill as comparison examples.[^claude-projects-van-dyck-taste-loop]
- 帖文称，他用两个指标跟踪进展：一轮作品要改几轮才签字，以及每轮要改多少处。[^claude-projects-van-dyck-taste-loop]
- The post says he tracks progress with two metrics: rounds to approval for a piece of work, and nits per round.[^claude-projects-van-dyck-taste-loop]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2128393948716757441)。 / Original: [link](https://x.com/shao__meng/status/2128393948716757441).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [校准对 AI 的过度与不足引导 / Calibrating over- and under-guidance of AI](../../topics/calibrating-ai-guidance.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)

[^claude-projects-van-dyck-taste-loop]: Dan Fein's Van Dyck Loop for Teaching Claude Projects Taste
