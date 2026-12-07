---
type: Source
title: "让 Claude 把 Skill 中的固定步骤改写成脚本"
title_en: "Turn Fixed Skill Steps into Scripts"
description: "帖文建议审查 Claude 的 Skill 与指令文件，把固定步骤移入脚本，以减少 token 和耗时。"
description_en: "The post advises reviewing Claude's skills and instruction files so fixed steps are moved into scripts to save tokens and time."
resource: https://x.com/Voxyz_ai/status/2129335014748004379
tags: [agents, skills, token-efficiency, claude, codex]
sources:
  - id: claude-skill-fixed-steps-to-scripts
    resource: https://x.com/Voxyz_ai/status/2129335014748004379
    title: "Turn Fixed Skill Steps into Scripts"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T08:26:46+08:00
---

# 让 Claude 把 Skill 中的固定步骤改写成脚本

*Turn Fixed Skill Steps into Scripts*

帖文称 Claude 在为自己编写 Skill 时表现很差，常把固定步骤写成段落，导致每次使用都像让前沿模型在脑内运行脚本，浪费 token 和时间。作者建议把相应提示粘贴到 Claude Code 或 Codex 中，让它审查 SKILL.md 等指令文件，把固定程序改写成脚本。[^claude-skill-fixed-steps-to-scripts]

The post claims Claude is unusually bad at writing skills for itself and often turns fixed steps into paragraphs, making each use feel like running a script in its head while wasting tokens and time. It suggests pasting a prompt into Claude Code or Codex to review SKILL.md and related instruction files and move fixed procedures into scripts.[^claude-skill-fixed-steps-to-scripts]

## 摘要 / Summary

- 帖文称 Claude 在编写自身 Skill 时容易把固定步骤写成段落。[^claude-skill-fixed-steps-to-scripts]
- The post claims Claude tends to write fixed steps as paragraphs when authoring skills for itself.[^claude-skill-fixed-steps-to-scripts]
- 作者认为这会让用户像是在付费让前沿模型在脑内执行脚本，增加 token 与时间成本。[^claude-skill-fixed-steps-to-scripts]
- The author argues this makes users pay for a frontier model to run a script in its head, increasing token and time costs.[^claude-skill-fixed-steps-to-scripts]
- 建议把一段审查指令粘贴到 Claude Code 或 Codex，以检查 SKILL.md 及支持文件。[^claude-skill-fixed-steps-to-scripts]
- The post suggests pasting an instruction into Claude Code or Codex to review SKILL.md and supporting files.[^claude-skill-fixed-steps-to-scripts]
- 该指令要求 AI 提示不写详细固定步骤，而写目标、完成标准、约束和判断标准。[^claude-skill-fixed-steps-to-scripts]
- The instruction says AI guidance should not spell out detailed fixed steps, but state the goal, definition of done, constraints, and judgment criteria.[^claude-skill-fixed-steps-to-scripts]
- 固定程序应被删除或移入脚本，以更少 token 和更短耗时得到同样结果。[^claude-skill-fixed-steps-to-scripts]
- Fixed procedures should be deleted or moved into scripts to produce the same results with fewer tokens and less time.[^claude-skill-fixed-steps-to-scripts]

## 相关 / Related

- 原文：[链接](https://x.com/Voxyz_ai/status/2129335014748004379)。 / Original: [link](https://x.com/Voxyz_ai/status/2129335014748004379).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [项目指令与 Token 效率 / Project instructions and token efficiency](../../topics/agents-md-token-efficiency.md)

[^claude-skill-fixed-steps-to-scripts]: Turn Fixed Skill Steps into Scripts
