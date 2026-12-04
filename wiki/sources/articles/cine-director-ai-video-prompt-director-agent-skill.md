---
type: Source
title: "Cine Director：AI 视频提示词导演 Skill"
title_en: "Cine Director: AI Video Prompt Director Agent Skill"
description: "一套可安装到 Claude Code/Codex 的 Agent Skill，自动生成电影级 AI 视频提示词与角色卡"
description_en: "An installable Agent Skill for Claude Code/Codex that automatically generates cinematic AI video prompts and character sheets"
resource: https://github.com/wquguru/cine-director
tags: [agents, video-generation, prompt-engineering, agent-skill]
sources:
  - id: cine-director
    resource: https://github.com/wquguru/cine-director
    title: "Cine Director: AI Video Prompt Director Agent Skill"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:06:36+08:00
---

# Cine Director：AI 视频提示词导演 Skill

*Cine Director: AI Video Prompt Director Agent Skill*

「Cine Director」是 wquguru 在 GitHub 上的仓库，提供可装入 Claude Code / Codex / Antigravity 的 cine-director Agent Skill，主打“一句想法，直接出片”，自动生成定妆照、三格角色卡和电影级视频提示词，默认适配 MAGI-2、Seedance 2.5、MiniMax-h3 等模型。[^cine-director]

Cine Director is a GitHub repository by wquguru offering an installable cine-director Agent Skill for Claude Code, Codex, and Antigravity. It turns a single idea into production-ready AI video prompts, headshots, and three-panel character sheets, with default support for MAGI-2, Seedance 2.5, MiniMax-h3, and related video models.[^cine-director]

## 摘要 / Summary

- 仓库包含 25 套原始提示词与 11 个拍摄场景模板（A–K），涵盖一镜到底、分镜叙事、参考视频复刻、UGC 口播、卡点变装等。[^cine-director]
- The repository archives 25 original prompts and 11 shooting-scene templates (A–K), covering one-take continuity, storyboard narrative, reference-video replication, UGC vlogging, beat-sync outfit changes, and more.[^cine-director]
- 默认工作流采用“资产先行”：先用 GPT Image 出定妆照，再生成 18% 灰底三格角色卡，最后基于角色卡输出视频提示词，以锁死脸和衣服。[^cine-director]
- The default workflow is “assets first”: generate a headshot with GPT Image, then an 18% gray three-panel character sheet, and finally video prompts based on the sheet to lock face and clothing.[^cine-director]
- 技能内置六条导演铁律与 12 组防翻车词库，并提供“翻车急救”调试器，可对已生成提示词做最小化外科手术式改写。[^cine-director]
- The skill embeds six director’s iron rules and 12 anti-failure negative-word groups, plus a “prompt debugger” for minimally editing already-generated prompts.[^cine-director]
- 可直接安装到 Claude Code、Codex 或 Antigravity，仓库通过 AGENTS.md 与 skills/cine-director/SKILL.md 定义 5 步路由、分叉提问与自检工作流。[^cine-director]
- It can be installed directly into Claude Code, Codex, or Antigravity; the repo defines a 5-step routing, branching Q&A, and self-check workflow via AGENTS.md and skills/cine-director/SKILL.md.[^cine-director]
- 视频模型默认主力为 MAGI-2，静帧与角色卡默认使用 GPT Image，跑量可用 MiniMax-h3，高难度物理或多语种口型可切 Seedance 2.5。[^cine-director]
- The default video model is MAGI-2, headshots and character sheets default to GPT Image, MiniMax-h3 is available for volume runs, and Seedance 2.5 is recommended for complex physics or multi-language lip-sync.[^cine-director]

## 相关 / Related

- 原文：[链接](https://github.com/wquguru/cine-director)。 / Original: [link](https://github.com/wquguru/cine-director).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)

[^cine-director]: Cine Director: AI Video Prompt Director Agent Skill
