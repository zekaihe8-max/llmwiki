---
type: Source
title: "宝玉：AI 代码审查应拆分为设计审查与运行验证"
title_en: "Bao Yu: AI Code Review Should Split into Design Review and Runtime Verification"
description: "宝玉主张不再让 AI 仅静态“看”代码，而是在实现前审查设计、完成后通过实际运行验证代码。"
description_en: "Bao Yu argues AI should not merely statically “look” at code; instead, review design before implementation and verify results by actually running the code after completion."
resource: https://x.com/dotey/status/2128204210994925990
tags: [ai-code-review, design-review, computer-use, agents]
sources:
  - id: bao-yu-ai-code-review-design-verification
    resource: https://x.com/dotey/status/2128204210994925990
    title: "Bao Yu: AI Code Review Should Split into Design Review and Runtime Verification"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T08:30:18+08:00
---

# 宝玉：AI 代码审查应拆分为设计审查与运行验证

*Bao Yu: AI Code Review Should Split into Design Review and Runtime Verification*

「帖文称」宝玉不再使用 AI 仅静态“看”代码进行审查，因为这类工具只能提出鸡毛蒜皮的小问题并浪费 Token；他主张将代码审查拆分为实现前的设计审查与完成后的运行验证，仅在涉及安全、成本等重要场景时才进行更细致的代码审查。[^bao-yu-ai-code-review-design-verification]

The post says Bao Yu no longer uses AI to merely statically “look” at code for review, because such tools only raise trivial issues and waste tokens; he proposes splitting code review into pre-implementation design review and post-completion runtime verification, reserving detailed code review for security, cost, and other critical scenarios.[^bao-yu-ai-code-review-design-verification]

## 摘要 / Summary

- 宝玉不再用 AI 审查代码，只“看”代码没意义，很多问题只有运行时才能发现。[^bao-yu-ai-code-review-design-verification]
- Bao Yu no longer uses AI to review code by just “looking” at it, because many problems can only be discovered at runtime.[^bao-yu-ai-code-review-design-verification]
- GitHub Copilot 这类不带运行环境的工具只能提出鸡毛蒜皮的小问题，浪费 Token 和来回拉扯时间。[^bao-yu-ai-code-review-design-verification]
- Tools like GitHub Copilot without a runtime environment can only raise trivial issues, wasting tokens and time on back-and-forth.[^bao-yu-ai-code-review-design-verification]
- 实现复杂功能前，他让 Agent 先写设计文档，自己或另一模型审查设计大方向。[^bao-yu-ai-code-review-design-verification]
- Before implementing complex features, he has an Agent write a design document, which he or another model reviews for the overall direction.[^bao-yu-ai-code-review-design-verification]
- 功能完成后，他新开会话发送功能说明和设计文档，让 Agent 在本机用 Computer Use/Browser Use 实际运行并提供截图或报告作为证据。[^bao-yu-ai-code-review-design-verification]
- After completion, he starts a new session with the feature spec and design doc, asking the Agent to actually run the code locally via Computer Use/Browser Use and provide screenshots or reports as evidence.[^bao-yu-ai-code-review-design-verification]
- 如果发现问题，可选让 Agent 直接修复；涉及安全、成本时仍需额外认真审查代码。[^bao-yu-ai-code-review-design-verification]
- If problems are found, the Agent may optionally fix them directly; for security and cost-related matters, careful code review is still required.[^bao-yu-ai-code-review-design-verification]
- 帖文还提到，AI 审查建议看似有理有据，但照着 vibe 做极大概率得到臃肿无用的实现，AI 不总知道如何取舍。[^bao-yu-ai-code-review-design-verification]
- The post also notes that AI review suggestions seem reasonable, but following them by “vibe” likely yields bloated, useless implementations, and AI does not always know how to make trade-offs.[^bao-yu-ai-code-review-design-verification]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2128204210994925990)。 / Original: [link](https://x.com/dotey/status/2128204210994925990).
- Topic: [发散任务先人审设计 / Human design gate for divergent tasks](../../topics/divergent-tasks-human-design-gate.md)
- Topic: [Computer Use / Computer Use](../../topics/computer-use.md)
- Topic: [项目指令与 Token 效率 / Project instructions and token efficiency](../../topics/agents-md-token-efficiency.md)
- Topic: [Vibe Coding 的记忆悖论 / Vibe-coding memory paradox](../../topics/vibe-coding-memory-paradox.md)

[^bao-yu-ai-code-review-design-verification]: Bao Yu: AI Code Review Should Split into Design Review and Runtime Verification
