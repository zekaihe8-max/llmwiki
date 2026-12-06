---
type: Source
title: "AI 原生开发里，编码已经不是最贵的那一段"
title_en: "In AI-native development, coding is no longer the most expensive stage"
description: "AI 编程降低构建成本后，计划、设计、测试等阶段成为瓶颈，人类角色转向定方向、验收与把关。"
description_en: "After AI programming lowers build costs, planning, design, and testing become bottlenecks, and human roles shift to setting direction, acceptance, and gatekeeping."
resource: https://x.com/dotey/status/2129327785533444505
tags: [ai-native, sdlc, anthropic, software-engineering]
sources:
  - id: dotey-ai-native-sdlc
    resource: https://x.com/dotey/status/2129327785533444505
    title: "In AI-native development, coding is no longer the most expensive stage"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T19:57:42+08:00
---

# AI 原生开发里，编码已经不是最贵的那一段

*In AI-native development, coding is no longer the most expensive stage*

「帖文称」在 AI 原生开发中，随着 AI 编程能力突飞猛进，构建（编码）成本大幅降低、时间急剧缩短，但计划、设计、测试等阶段未大幅缩短，反而成为瓶颈；Anthropic 的做法是把整个软件生命周期串成一个能自动运转的环，人类主要负责定方向、验收、对敏感操作把关以及盯环运转。[^dotey-ai-native-sdlc]

The post claims that in AI-native development, as AI programming advances rapidly, build/coding costs drop sharply and time shrinks, while planning, design, and testing do not shorten much and become bottlenecks; Anthropic reportedly chains the full software lifecycle into an automatically running loop, with humans mainly responsible for setting direction, acceptance, gating sensitive operations, and monitoring the loop.[^dotey-ai-native-sdlc]

## 摘要 / Summary

- 帖文推荐两篇 Anthropic 相关阅读：《The AI-native SDLC playbook》与《How Anthropic secures its AI-native software development lifecycle》。[^dotey-ai-native-sdlc]
- The post recommends two Anthropic-related readings: "The AI-native SDLC playbook" and "How Anthropic secures its AI-native software development lifecycle".[^dotey-ai-native-sdlc]
- 以前构建（编码）是耗时最多、成本最高的阶段；AI 编程能力提升后，构建成本和时间大幅降低，而计划、设计、测试等阶段时间未大幅缩短。[^dotey-ai-native-sdlc]
- Previously, building/coding was the most time-consuming and costly stage; after AI programming advanced, build cost and time dropped sharply, while planning, design, and testing times did not shorten significantly.[^dotey-ai-native-sdlc]
- 其他阶段因此成为瓶颈，需要相应作出改变。[^dotey-ai-native-sdlc]
- Other stages have thus become bottlenecks requiring corresponding changes.[^dotey-ai-native-sdlc]
- Anthropic 将整个周期接成一个环，每个阶段通过文档和共享代码库传递给下一阶段，使环能自动运转。[^dotey-ai-native-sdlc]
- Anthropic connects the entire cycle into a loop, passing work between stages via documents and a shared codebase so the loop can run automatically.[^dotey-ai-native-sdlc]
- 一些规则放在 Skill 里让 AI 遵守，关键阶段设置 Hooks 由脚本强制验证，确保 AI 严格遵守文档约束。[^dotey-ai-native-sdlc]
- Some rules are placed in Skills for the AI to follow, and Hooks at key stages trigger scripts to force verification, ensuring the AI strictly follows document constraints.[^dotey-ai-native-sdlc]
- 人的作用变为定方向、验收、对敏感或重要操作（如生产环境部署）把关，以及盯着环是否正常转动并排障调整。[^dotey-ai-native-sdlc]
- Human roles become defining direction, acceptance, gatekeeping sensitive or important operations such as production deployment, and monitoring whether the loop runs properly, troubleshooting and adjusting as needed.[^dotey-ai-native-sdlc]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2129327785533444505)。 / Original: [link](https://x.com/dotey/status/2129327785533444505).
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [AI 原生公司 / AI-native companies](../../topics/ai-native-companies.md)

[^dotey-ai-native-sdlc]: In AI-native development, coding is no longer the most expensive stage
