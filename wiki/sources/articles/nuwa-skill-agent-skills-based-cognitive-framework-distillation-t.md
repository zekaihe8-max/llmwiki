---
type: Source
title: "女娲.skill：基于 Agent Skills 协议的人物思维蒸馏工具"
title_en: "Nuwa Skill: Agent Skills-based cognitive framework distillation tool"
description: "女娲.skill 是一个基于 Agent Skills 协议的开源项目，可从公开信息中提取名人的认知框架并生成可在多个 AI Agent 运行时中运行的技能。"
description_en: "Nuwa Skill is an open-source project based on the Agent Skills protocol that extracts cognitive frameworks from public figures and generates skills runnable across multiple AI Agent runtimes."
resource: https://github.com/alchaincyf/nuwa-skill
tags: [agent-skills, ai-agent, cognitive-distillation, open-source, github]
sources:
  - id: nuwa-skill
    resource: https://github.com/alchaincyf/nuwa-skill
    title: "Nuwa Skill: Agent Skills-based cognitive framework distillation tool"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-08T20:07:06+08:00
---

# 女娲.skill：基于 Agent Skills 协议的人物思维蒸馏工具

*Nuwa Skill: Agent Skills-based cognitive framework distillation tool*

帖文称，「女娲」帮你蒸馏任何人的思维方式，让乔布斯、马斯克、芒格、费曼等名人给你打工；基于开放的 Agent Skills 协议，可在 Claude Code、Codex、Cursor 等 50+ 兼容 runtime 中运行。用户只需输入一个名字，女娲即自动完成调研、提炼、验证全流程，输出包含表达DNA、心智模型、决策启发式等五层内容的 SKILL.md。[^nuwa-skill]

The post states that "Nuwa" helps distill anyone's thinking style so that figures like Jobs, Musk, Munger, and Feynman can work for you; based on the open Agent Skills protocol, it runs in 50+ compatible runtimes such as Claude Code, Codex, and Cursor. Users only need to input a name, and Nuwa automatically completes the full process of research, extraction, and verification, outputting a SKILL.md containing five layers including expression DNA, mental models, and decision heuristics.[^nuwa-skill]

## 摘要 / Summary

- 仓库已蒸馏 14 位人物 + 1 个主题（X导师），全部基于 Agent Skills 协议，可独立安装使用。[^nuwa-skill]
- The repository has distilled 14 people plus 1 topic (X Mentor), all based on the Agent Skills protocol and independently installable.[^nuwa-skill]
- 女娲提取五层内容：怎么说话、怎么想、怎么判断、什么不做、知道局限。[^nuwa-skill]
- Nuwa extracts five layers: how to speak, how to think, how to judge, what not to do, and knowing limits.[^nuwa-skill]
- 每个 Skill 自带七条运行纪律，并通过独立双agent盲测验证，结果写入 FIDELITY.md。[^nuwa-skill]
- Each Skill comes with seven operating disciplines and is verified via independent dual-agent blind testing, with results written to FIDELITY.md.[^nuwa-skill]
- 支持一行命令安装（npx skills add alchaincyf/nuwa-skill）或手动克隆到对应 runtime 的 skills 目录。[^nuwa-skill]
- Supports one-line installation (npx skills add alchaincyf/nuwa-skill) or manual cloning into the corresponding runtime's skills directory.[^nuwa-skill]
- 作者为花叔 Huashu，项目采用 MIT 许可证。[^nuwa-skill]
- The author is Huashu, and the project is licensed under MIT.[^nuwa-skill]

## 相关 / Related

- 原文：[链接](https://github.com/alchaincyf/nuwa-skill)。 / Original: [link](https://github.com/alchaincyf/nuwa-skill).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Agent Skills 开放标准 / Agent Skills open standard](../../topics/agent-skills-open-standard.md)
- Topic: [智能体自动模式 / Agent auto mode](../../topics/agent-auto-mode.md)

[^nuwa-skill]: Nuwa Skill: Agent Skills-based cognitive framework distillation tool
