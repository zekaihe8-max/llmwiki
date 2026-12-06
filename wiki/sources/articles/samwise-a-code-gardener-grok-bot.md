---
type: Source
title: "samwise：代码园丁式 Grok Bot"
title_en: "samwise: A Code Gardener Grok Bot"
description: "帖文称 samwise 是面向代码库清理与重构的 Grok Bot，通过内置 Skill 与 pstack 让代理工作更确定、可验证且省 token。"
description_en: "The post says samwise is a Grok Bot for codebase cleanup and refactoring, using built-in Skills and pstack to make agent work more deterministic, verifiable, and token-efficient."
resource: https://x.com/xiaomovps/status/2129386293419495907
tags: [agents, coding-agents, grok-bot, code-cleanup, token-efficiency, skills, pstack]
sources:
  - id: xiaomovps-samwise-code-gardening
    resource: https://x.com/xiaomovps/status/2129386293419495907
    title: "samwise: A Code Gardener Grok Bot"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:16:50+08:00
---

# samwise：代码园丁式 Grok Bot

*samwise: A Code Gardener Grok Bot*

帖文称，土豆姐分享了一个名为 samwise 的 Grok Bot，用来定期清理代码库中的无用代码和多余解释，并把清理动作固化为规则。推文描述该 Bot 通过 pstack 与两个内置 Skill，让仓库对 Agent 更确定、更可验证、更省 token；帖文也提醒先用非核心仓库试验。[^xiaomovps-samwise-code-gardening]

The post says that a Grok Bot named samwise was shared to regularly remove dead code and unnecessary explanations, turn cleanup into fixed rules, and make repositories more deterministic, verifiable, and token-efficient for agents via pstack and two built-in Skills; it advises testing on non-core repositories first.[^xiaomovps-samwise-code-gardening]

## 摘要 / Summary

- 帖文称 samwise 是专门删无用代码、做重构的 Grok Bot，底层搭配 pstack 使用。[^xiaomovps-samwise-code-gardening]
- The post says samwise is a Grok Bot dedicated to deleting useless code and refactoring, used with pstack under the hood.[^xiaomovps-samwise-code-gardening]
- 帖文称它会盯着新进来的 PR，也可按要求扫整个代码库，清掉多余代码和无意义解释。[^xiaomovps-samwise-code-gardening]
- The post says it watches newly incoming PRs and can scan the whole codebase on request to remove redundant code and meaningless explanations.[^xiaomovps-samwise-code-gardening]
- 帖文称每拔掉一根“杂草”都会转成一条固定规则，让同一个坑以后更难长出来。[^xiaomovps-samwise-code-gardening]
- The post says every removed “weed” is turned into a fixed rule, making it harder for the same issue to reappear.[^xiaomovps-samwise-code-gardening]
- 帖文称两个内置 Skill 分别是 samwise-getting-started 与 samwise-gardening，后者必须等仓库主人同意后才执行清理。[^xiaomovps-samwise-code-gardening]
- The post says the two built-in Skills are samwise-getting-started and samwise-gardening, and the latter must wait for the repository owner’s approval before running cleanup.[^xiaomovps-samwise-code-gardening]
- 帖文提醒网页端链接会直接拉起 Grok Bot 桌面客户端，建议先用非核心仓库试水。[^xiaomovps-samwise-code-gardening]
- The post warns that opening the link on the web launches the Grok Bot desktop client and suggests trying it on non-core repositories first.[^xiaomovps-samwise-code-gardening]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129386293419495907)。 / Original: [link](https://x.com/xiaomovps/status/2129386293419495907).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [约束重构 PR 的确定性自动合入 / Deterministic automerge for constrained refactor PRs](../../topics/deterministic-refactor-automerge.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)

[^xiaomovps-samwise-code-gardening]: samwise: A Code Gardener Grok Bot
