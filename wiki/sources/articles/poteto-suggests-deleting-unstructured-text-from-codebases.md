---
type: Source
title: "他转了 poteto 的建议：删掉代码库里的非结构化文本"
title_en: "Poteto suggests deleting unstructured text from codebases"
description: "poteto 认为代码库中的非结构化文本是负债，应让代码本身表达意图，而非依赖文档和注释。"
description_en: "Poteto argues unstructured text in codebases is a liability and that code should express intent without relying on docs and comments."
resource: https://x.com/op7418/status/2128661464835854829
tags: [agents, codebase, unstructured-text, ai-coding]
sources:
  - id: poteto-delete-unstructured-codebase-text
    resource: https://x.com/op7418/status/2128661464835854829
    title: "Poteto suggests deleting unstructured text from codebases"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:01:14+08:00
---

# 他转了 poteto 的建议：删掉代码库里的非结构化文本

*Poteto suggests deleting unstructured text from codebases*

歸藏（@op7418）转发 poteto 的帖文称，代码库中的非结构化文本是负债，随着模型能力增强，代码解释文档和注释越来越不必要；代码可通过自动化测试检查，而文档和非结构化文本无法检查，其中的幻觉可能误导后续 Agent。[^poteto-delete-unstructured-codebase-text]

Reposting poteto, @op7418 says unstructured text in a codebase is a liability; as models grow stronger, code explanation docs and comments are increasingly unnecessary because code can be verified by automated tests, whereas unstructured text cannot be checked and its hallucinations may mislead downstream agents.[^poteto-delete-unstructured-codebase-text]

## 摘要 / Summary

- poteto 原文称，代码库中绝大多数非结构化文本都是负债。[^poteto-delete-unstructured-codebase-text]
- poteto's original post says most if not all unstructured text in a codebase is a liability.[^poteto-delete-unstructured-codebase-text]
- poteto 建议自律团队应运行 evals，可能会惊讶于文本会损害模型性能。[^poteto-delete-unstructured-codebase-text]
- poteto suggests disciplined teams run evals, as text may surprisingly hurt model performance.[^poteto-delete-unstructured-codebase-text]
- poteto 主张应让代码本身表达明显意图，无需文本。[^poteto-delete-unstructured-codebase-text]
- poteto argues it is better to make intent obvious in code so no text is needed.[^poteto-delete-unstructured-codebase-text]
- @op7418 表示以前也讨论过此问题，但模型能力增强后确实不需要代码解释文档和注释。[^poteto-delete-unstructured-codebase-text]
- @op7418 says he previously discussed this, but with stronger models, code explanation docs and comments are indeed no longer needed.[^poteto-delete-unstructured-codebase-text]
- @op7418 提到他此前清理了用于记录架构的文档。[^poteto-delete-unstructured-codebase-text]
- @op7418 mentions he previously cleaned up documentation used to record architecture.[^poteto-delete-unstructured-codebase-text]
- @op7418 指出代码可通过自动化测试和检查规避幻觉，但文档和非结构化代码无法检查，幻觉可能错误引导后续 agent。[^poteto-delete-unstructured-codebase-text]
- @op7418 notes code can avoid hallucinations via automated tests and checks, but docs and unstructured code cannot be checked, and hallucinations may mislead subsequent agents.[^poteto-delete-unstructured-codebase-text]

## 相关 / Related

- 原文：[链接](https://x.com/op7418/status/2128661464835854829)。 / Original: [link](https://x.com/op7418/status/2128661464835854829).
- Topic: [代码重于规格 / Code over the spec](../../topics/code-over-spec.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [项目指令与 Token 效率 / Project instructions and token efficiency](../../topics/agents-md-token-efficiency.md)

[^poteto-delete-unstructured-codebase-text]: Poteto suggests deleting unstructured text from codebases
