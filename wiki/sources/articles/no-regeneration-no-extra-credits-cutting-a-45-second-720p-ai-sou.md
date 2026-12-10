---
type: Source
title: "不重抽、不加积分：把 45 秒 720P AI 原片拆成 2K 快打成片"
title_en: "No Regeneration, No Extra Credits: Cutting a 45-Second 720P AI Source into a 2K Fast-Fight Edit"
description: "用一次生成预算，通过超分放大、虚拟多机位裁切与节奏重编，把 AI 长视频变成 22.8 秒 2K 打戏。"
description_en: "Spend one generation budget, then use upscaling, virtual multi-camera cropping, and rhythm re-editing to turn an AI long video into a 22.8-second 2K fight edit."
resource: https://x.com/servasyy_ai/status/2130575399294026105
tags: [ai-video-editing, upscaling, virtual-multi-camera, speed-ramping, workflow]
sources:
  - id: servasyy-ai-45s-720p-2k-fight
    resource: https://x.com/servasyy_ai/status/2130575399294026105
    title: "No Regeneration, No Extra Credits: Cutting a 45-Second 720P AI Source into a 2K Fast-Fight Edit"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-10T09:55:51+08:00
---

# 不重抽、不加积分：把 45 秒 720P AI 原片拆成 2K 快打成片

*No Regeneration, No Extra Credits: Cutting a 45-Second 720P AI Source into a 2K Fast-Fight Edit*

帖文称，制作 AI 打戏视频常因长视频全程单机位大远景而缺乏打感，作者以一条 45 秒 720P《赛博悟空》原片为例，未重抽或追加生成积分，仅用 810 积分生成后，在 Colab A100 上用 FlashVSR+ 放大至 2560×1440，再通过 55 刀虚拟多机位裁切、速度重编与分层音效，压成 22.8 秒 2K 快打成片，并指出该法只能推近拉远，无法实现真双机位 180 度反打。[^servasyy-ai-45s-720p-2k-fight]

The post claims that AI fight videos often lack impact because generated long videos stick to a single wide shot. Using a 45-second 720P “Cyber Wukong” source as an example, the author says no regeneration or extra credits were needed; after generating once for 810 credits, they upscaled to 2560×1440 via FlashVSR+ on Colab A100, then applied 55 virtual multi-camera cuts, speed ramping, and layered sound effects to produce a 22.8-second 2K fast-fight edit, while noting the method only allows push-in/pull-out and cannot achieve true 180-degree reverse angles.[^servasyy-ai-45s-720p-2k-fight]

## 摘要 / Summary

- 基础素材：3 张设定图（0 积分），在 LibTV 调一次 HappyWan，直出 45 秒 720P 带原生配乐音效，共 810 积分。[^servasyy-ai-45s-720p-2k-fight]
- Base material: three setting images (0 credits), one HappyWan run on LibTV to directly output a 45-second 720P video with native music and sound effects, costing 810 credits total.[^servasyy-ai-45s-720p-2k-fight]
- 放大：45 秒原片在 Colab A100 上用 FlashVSR+ 放大到 2560×1440，耗时 39 分钟，消耗 7.59 个计算单元。[^servasyy-ai-45s-720p-2k-fight]
- Upscaling: the 45-second source was enlarged to 2560×1440 with FlashVSR+ on Colab A100, taking 39 minutes and consuming 7.59 compute units.[^servasyy-ai-45s-720p-2k-fight]
- 剪辑：不花额外生成积分，按动作坐标自切 55 刀“虚拟多机位”，全片压成 22.8 秒，叠 6 处 2 帧白闪、12 处重击震屏。[^servasyy-ai-45s-720p-2k-fight]
- Editing: with no extra generation credits, 55 “virtual multi-camera” cuts were made by action coordinates, compressing the piece to 22.8 seconds, with 6 two-frame white flashes and 12 heavy-impact screen shakes.[^servasyy-ai-45s-720p-2k-fight]
- 节奏与音频：全片 1.6 倍速，仅 7–11 秒与 14–16 秒两处降回 1.15–1.22 倍；原片配乐整段铺底，16 处重击切点叠原速音效。[^servasyy-ai-45s-720p-2k-fight]
- Pacing and audio: the whole piece runs at 1.6× speed, with only two segments (7–11s and 14–16s) slowed to 1.15–1.22×; the original music bed runs continuously, with original-speed sound effects layered at 16 impact cut points.[^servasyy-ai-45s-720p-2k-fight]
- 边界：单条原片虚拟多机位只能推近拉远，做不到真双机位 180 度反打；但改快慢只需改一行配置，本机 50 秒即可重出 2K 成片。[^servasyy-ai-45s-720p-2k-fight]
- Limitation: virtual multi-camera from a single source can only push in or pull out, not achieve true 180-degree two-camera reverse angles; however, changing speed requires only one config line, and a local machine can re-export a 2K cut in 50 seconds.[^servasyy-ai-45s-720p-2k-fight]

## 相关 / Related

- 原文：[链接](https://x.com/servasyy_ai/status/2130575399294026105)。 / Original: [link](https://x.com/servasyy_ai/status/2130575399294026105).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [AI 辅助剪藏与媒体笔记 / AI-assisted clipping and media notes](../../topics/ai-assisted-clipping-and-notes.md)
- Topic: [开源工具装进 AI 助手做自然语言剪辑 / Open-source tools in AI assistants for natural-language editing](../../topics/open-source-in-ai-assistant-editing.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)

[^servasyy-ai-45s-720p-2k-fight]: No Regeneration, No Extra Credits: Cutting a 45-Second 720P AI Source into a 2K Fast-Fight Edit
