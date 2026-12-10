---
type: Source
title: "符号世界模型：AI 边干活边写脚本，替代 Skills 与笔记"
title_en: "Symbolic World Model: AI writes scripts while working, replacing Skills and notes"
description: "NeoCognition 提出 SWM，让 AI 在执行任务时自动生成脚本并持续学习，降低成本并提升会计等任务成功率。"
description_en: "NeoCognition proposes SWM, enabling AI to generate scripts while executing tasks and learn continuously, lowering costs and improving success rates in accounting and similar tasks."
resource: https://x.com/0xLogicrw/status/2130582677312897187
tags: [agents, symbolic-world-model, skills-automation, continuous-learning]
sources:
  - id: neo-cognition-swm-skills-to-scripts
    resource: https://x.com/0xLogicrw/status/2130582677312897187
    title: "Symbolic World Model: AI writes scripts while working, replacing Skills and notes"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-10T09:54:05+08:00
---

# 符号世界模型：AI 边干活边写脚本，替代 Skills 与笔记

*Symbolic World Model: AI writes scripts while working, replacing Skills and notes*

帖文称，AI 公司 NeoCognition 提出「符号世界模型（SWM）」，让大模型边干活边持续学习，自动把操作写成脚本并记下软件界面与公司规矩，无需重新训练；在模拟会计岗位测试中，小模型 DeepSeek V4.1 Flash 用上后成功率达 86%、每单 0.14 美元，几乎追平 Claude Opus 5.5。[^neo-cognition-swm-skills-to-scripts]

The post says AI company NeoCognition proposed the "Symbolic World Model (SWM)", enabling large models to learn continuously while working by automatically writing scripts and recording interfaces and rules without retraining; in a simulated accounting role test, the smaller model DeepSeek V4.1 Flash reached 86% success at $0.14 per task, nearly matching Claude Opus 5.5.[^neo-cognition-swm-skills-to-scripts]

## 摘要 / Summary

- NeoCognition 提出「符号世界模型（SWM）」，让大模型在执行任务时自动将操作写成脚本，无需重新训练即可持续学习。[^neo-cognition-swm-skills-to-scripts]
- NeoCognition proposed the "Symbolic World Model (SWM)", allowing large models to automatically write scripts while executing tasks and continuously learn without retraining.[^neo-cognition-swm-skills-to-scripts]
- 在模拟会计岗位测试中，搭载 SWM 的 DeepSeek V4.1 Flash 成功率达 86%，每单成本 0.14 美元，接近 Claude Opus 5.5 的 88% 成功率但成本仅约 1/90。[^neo-cognition-swm-skills-to-scripts]
- In a simulated accounting role test, DeepSeek V4.1 Flash with SWM achieved 86% success rate at $0.14 per task, approaching Claude Opus 5.5's 88% success rate at about 1/90 the cost.[^neo-cognition-swm-skills-to-scripts]
- Odoo 财务软件演示显示，AI 第 1 单摸索 74 步并漏签字，第 5 单已能 17 次全跑脚本并一次过审。[^neo-cognition-swm-skills-to-scripts]
- In an Odoo financial software demo, the AI took 74 steps and missed a signature on the first bill, but by the fifth bill it ran the script 17 times successfully and passed review on the first try.[^neo-cognition-swm-skills-to-scripts]
- 本地 Qwen 3.8 27B 仅靠记笔记在 100 张模拟账单中成功率为 0%，边做边攒 SWM 后升至 80%；微调与强化学习花费 6,820 美元后成功率仍在 11% 及以下。[^neo-cognition-swm-skills-to-scripts]
- Local Qwen 3.8 27B had 0% success on 100 simulated bills using only notes, rising to 80% after building SWM while working; fine-tuning and reinforcement learning cost $6,820 but still achieved 11% or lower success.[^neo-cognition-swm-skills-to-scripts]
- SWM 把脚本和规矩留在模型外部，团队可翻看查错，更换底层大模型后仍可直接沿用；NeoCognition 目前未开源该方案。[^neo-cognition-swm-skills-to-scripts]
- SWM keeps scripts and rules outside the model, allowing teams to inspect and debug them, and they remain usable after switching base models; NeoCognition has not open-sourced the solution.[^neo-cognition-swm-skills-to-scripts]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2130582677312897187)。 / Original: [link](https://x.com/0xLogicrw/status/2130582677312897187).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [代码重于规格 / Code over the spec](../../topics/code-over-spec.md)
- Topic: [项目指令与 Token 效率 / Project instructions and token efficiency](../../topics/agents-md-token-efficiency.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)

[^neo-cognition-swm-skills-to-scripts]: Symbolic World Model: AI writes scripts while working, replacing Skills and notes
