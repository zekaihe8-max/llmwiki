---
type: Source
title: "pstack：独立镜像的 Agent Skills 技能包"
title_en: "pstack: a standalone mirror of Agent Skills"
description: "pstack 是 Cursor 插件 pstack 的独立镜像，用一组可跨 Agent 安装的 Agent Skills 推动严谨工程实践。"
description_en: "pstack is a standalone mirror of the Cursor pstack plugin, offering Agent Skills that promote rigorous engineering across agents."
resource: https://github.com/backnotprop/pstack
tags: [agents, skills, agent-skills, engineering, cursor, codex]
sources:
  - id: pstack-standalone-mirror
    resource: https://github.com/backnotprop/pstack
    title: "pstack: a standalone mirror of Agent Skills"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T19:58:54+08:00
---

# pstack：独立镜像的 Agent Skills 技能包

*pstack: a standalone mirror of Agent Skills*

项目称，pstack 是 cursor/plugins/pstack 的独立镜像，保留给希望不依赖 Cursor 也能使用这些技能的用户，并由 Plannotator 赞助。它以 `skills/<name>/SKILL.md` 形式提供一组 Agent Skills，可通过 skills CLI 安装到 Claude Code、Codex、Pi、Cursor、OpenCode 等环境；其中 /poteto-mode 作为主入口，按任务选择 playbook 并调用其他技能。[^pstack-standalone-mirror]

The project states that pstack is a standalone mirror of cursor/plugins/pstack for users who want the skills without Cursor, sponsored by Plannotator. It provides Agent Skills as `skills/<name>/SKILL.md` files, installable via the skills CLI into Claude Code, Codex, Pi, Cursor, OpenCode, and other agents; /poteto-mode acts as the main entry point, selecting playbooks and invoking other skills as needed.[^pstack-standalone-mirror]

## 摘要 / Summary

- pstack 被描述为 cursor/plugins/pstack 的镜像，用于独立场景使用，且不需要 Cursor。[^pstack-standalone-mirror]
- pstack is described as a mirror of cursor/plugins/pstack for standalone use without requiring Cursor.[^pstack-standalone-mirror]
- 技能以普通 Agent Skills 目录形式提供，安装命令为 npx skills add backnotprop/pstack。[^pstack-standalone-mirror]
- The skills are provided as plain Agent Skills folders and can be installed with npx skills add backnotprop/pstack.[^pstack-standalone-mirror]
- /poteto-mode 包含二十二的 playbook，并会根据任务匹配 playbook、生成待办并路由到其他技能。[^pstack-standalone-mirror]
- /poteto-mode includes twenty-two playbooks and matches the task to a playbook, creates a todo list, and routes to other skills as needed.[^pstack-standalone-mirror]
- 镜像把许多 Cursor 专属技能改写给通用 harness，并为 Codex 添加 agents/openai.yaml 以保持默认启动提示中不加载相关技能。[^pstack-standalone-mirror]
- The mirror rewrites many Cursor-specific skills for general harnesses and adds agents/openai.yaml for Codex to keep marked skills out of startup prompts.[^pstack-standalone-mirror]
- 镜像还合入了社区修复：no-comments 对无法核验的外部规则注释保留并标记复核，watch-pr 不让 fork 的 PR 进入 watched stack。[^pstack-standalone-mirror]
- The mirror also includes community fixes: no-comments keeps and marks comments about unverifiable outside rules, and watch-pr prevents fork PRs from joining a watched stack.[^pstack-standalone-mirror]

## 相关 / Related

- 原文：[链接](https://github.com/backnotprop/pstack)。 / Original: [link](https://github.com/backnotprop/pstack).
- Topic: [Agent Skills 开放标准 / Agent Skills open standard](../../topics/agent-skills-open-standard.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)

[^pstack-standalone-mirror]: pstack: a standalone mirror of Agent Skills
