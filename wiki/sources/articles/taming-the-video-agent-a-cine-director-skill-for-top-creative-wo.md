---
type: Source
title: "驯服视频 Agent：顶级创意工作者的 SKILL"
title_en: "Taming the Video Agent: A cine-director SKILL for Top Creative Work"
description: "作者把创意视频生成方法论打包成 cine-director SKILL，装进编程 Agent 后一句话直出提示词并出图出片。"
description_en: "The author packages a creative-video methodology into a cine-director SKILL that, once installed in a coding agent, turns a single sentence into prompts and generated images and video."
resource: https://x.com/wquguru/status/2128741321909154030
tags: [ai-video, agent-skill, prompt-engineering, ai-agents, ai-image-generation]
sources:
  - id: wquguru-cine-director-video-agent-skill
    resource: https://x.com/wquguru/status/2128741321909154030
    title: "Taming the Video Agent: A cine-director SKILL for Top Creative Work"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:04:43+08:00
---

# 驯服视频 Agent：顶级创意工作者的 SKILL

*Taming the Video Agent: A cine-director SKILL for Top Creative Work*

帖文称，作者 @wquguru 花了数天时间、投入上百美元算力做实验，把创意视频生成方法论打包成名为 cine-director 的 SKILL，装进 Claude Code、Codex 或 Antigravity 后，说一句话就能直出提示词并出图出片。文章围绕「表演因果」、参考图必须过关、审美基准和视频提示词结构展开，并把 SKILL 开源在 github.com/wquguru/cine-director，同时推荐用 OpenDesign Go 的 MAGI-2 API 生成图片与视频。[^wquguru-cine-director-video-agent-skill]

According to the post, @wquguru spent several days and over a hundred dollars of compute experimenting, then packaged a creative-video methodology into a SKILL called cine-director that, once installed in Claude Code, Codex, or Antigravity, turns a single sentence into prompts and generates images and video. The article centers on 'performance causality', passing reference images, aesthetic baselines and video-prompt structure, open-sources the SKILL at github.com/wquguru/cine-director, and recommends OpenDesign Go's MAGI-2 API for image and video generation.[^wquguru-cine-director-video-agent-skill]

## 摘要 / Summary

- 参考图链路固定为定妆照 → 同脸换装 → 三格角色卡，三步图片全过关才准进入视频阶段。[^wquguru-cine-director-video-agent-skill]
- The reference-image pipeline is fixed as beauty shot → same-face outfit swap → three-panel character card, and all three images must pass before entering the video stage.[^wquguru-cine-director-video-agent-skill]
- 文章指出爆款分镜讲究「表演因果」，角色的表情变化必须由墙体移动、身体接触和落水结果等外部事件依次触发，不能无缘无故自己演起来。[^wquguru-cine-director-video-agent-skill]
- The article notes viral storyboards rely on 'performance causality'—a character's expression changes must be triggered in sequence by external events like moving walls, body contact and falling into water, rather than being played out for no reason.[^wquguru-cine-director-video-agent-skill]
- 作者用同一套提示词对 gpt-image-2.6 与 nano-banana-2 做同题对比，认为 gpt-image-2.6 更亮更锐、衣料细节更扎实，于是把默认生图底座切换到 GPT Image。[^wquguru-cine-director-video-agent-skill]
- The author compared gpt-image-2.6 and nano-banana-2 with the same prompts, judged gpt-image-2.6 brighter, sharper and more solid on fabric detail, and switched the default image base to GPT Image.[^wquguru-cine-director-video-agent-skill]
- 帖文称 MAGI-2 单段 5 秒约 0.25 美元，支持 4 到 5 秒、最高 1080p，高峰期可能排队或偶发失败；同一段 5 秒变装提示词下，作者认为 MAGI-2 比 MiniMax H3 更遵循提示词，能保住全身构图和道具位置。[^wquguru-cine-director-video-agent-skill]
- The post says MAGI-2 costs about $0.25 per 5-second clip, supports 4–5 seconds and up to 1080p, and may queue or fail intermittently at peak; given the same 5-second outfit-swap prompt, the author found MAGI-2 more obedient than MiniMax H3, preserving full-body composition and prop placement.[^wquguru-cine-director-video-agent-skill]
- cine-director 生成提示词前最多问 3 个问题（有无参考图、一镜到底还是多镜分镜、台词谁写），其余按默认标准补齐，可写出 9 类常见视频的提示词。[^wquguru-cine-director-video-agent-skill]
- Before generating prompts, cine-director asks at most 3 questions (reference image?, one-take or multi-shot?, who writes the lines?) and fills the rest with defaults, producing prompts for 9 common video types.[^wquguru-cine-director-video-agent-skill]
- 长片靠尾帧接力完成：第一段验收通过后抽最后 1 帧当下一段的起始参考，多段可接成 20 秒以上的长片。[^wquguru-cine-director-video-agent-skill]
- Long videos are built by tail-frame chaining: once the first clip passes review, the last frame is extracted as the next clip's starting reference, and multiple clips can be joined into 20-plus-second videos.[^wquguru-cine-director-video-agent-skill]

## 相关 / Related

- 原文：[链接](https://x.com/wquguru/status/2128741321909154030)。 / Original: [link](https://x.com/wquguru/status/2128741321909154030).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [生图姿势参考库与质量边界 / Pose reference libraries and quality boundaries](../../topics/image-generation-pose-reference-libraries.md)
- Topic: [开源工具装进 AI 助手做自然语言剪辑 / Open-source tools in AI assistants for natural-language editing](../../topics/open-source-in-ai-assistant-editing.md)

[^wquguru-cine-director-video-agent-skill]: Taming the Video Agent: A cine-director SKILL for Top Creative Work
