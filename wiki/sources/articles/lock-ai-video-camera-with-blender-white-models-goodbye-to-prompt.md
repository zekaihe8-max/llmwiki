---
type: Source
title: "用 Blender 白模锁死 AI 视频镜头，告别提示词抽盲盒"
title_en: "Lock AI Video Camera with Blender White Models, Goodbye to Prompt Blind Boxes"
description: "先用免费 Blender 跑灰方块白模锁定镜头运镜，再交给 AI 视频模型复刻，避免盲抽浪费积分。"
description_en: "Run free Blender gray-block white models to lock camera moves first, then hand off to AI video models to avoid wasteful blind generation."
resource: https://x.com/xiaomovps/status/2130473203365757112
tags: [ai-video, blender, white-model, camera-control, ai-agent, video-generation]
sources:
  - id: blender-white-model-ai-video-camera-lock
    resource: https://x.com/xiaomovps/status/2130473203365757112
    title: "Lock AI Video Camera with Blender White Models, Goodbye to Prompt Blind Boxes"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-10T09:41:25+08:00
---

# 用 Blender 白模锁死 AI 视频镜头，告别提示词抽盲盒

*Lock AI Video Camera with Blender White Models, Goodbye to Prompt Blind Boxes*

「帖文称」小墨同学在 X 上发布长文，主张先用免费 Blender 生成灰方块白模来锁定 AI 视频镜头运镜，再交给 AI 视频模型复刻，避免直接靠提示词“抽盲盒”浪费积分。文章以《环太平洋》安克雷奇雪滩片段为靶子，拆解镜头表、让本地 AI Agent 编写 Blender 脚本自动搭白模、用 480p 低清模型试错三轮，最后在 HappyWan、Seedance 2.5、海螺 H3 和 MAGI-2 四款模型中同条件对比，得出先跑稳低清再出高清的省钱策略。[^blender-white-model-ai-video-camera-lock]

The post by @xiaomovps on X argues for using free Blender to generate gray-block white models that lock AI video camera moves before handing off to video models, avoiding wasteful “blind box” prompting. Using the Anchorage beach segment of Pacific Rim as a target, it breaks down a shot list, has a local AI Agent write Blender scripts to build the white model, tests with 480p low-resolution models over three rounds, and compares HappyWan, Seedance 2.5, Hailuo H3, and MAGI-2 under the same conditions, concluding that locking the low-res version first saves money before rendering high definition.[^blender-white-model-ai-video-camera-lock]

## 摘要 / Summary

- 文章以《环太平洋》安克雷奇雪滩片段（29 秒到 44 秒）为拆镜靶子，复刻 15 秒镜头，机甲与人物均为原创设计，未将原片喂给 AI 模型。[^blender-white-model-ai-video-camera-lock]
- The post uses the Anchorage beach segment of Pacific Rim (29s–44s) as the shot breakdown target, remaking a 15-second shot with original mecha and character designs and without feeding the source video to the AI model.[^blender-white-model-ai-video-camera-lock]
- 作者先让本地 AI Agent 编写 Blender 脚本，自动搭建 15 秒灰方块白模并导出 16:9 MP4，仅保留运镜、位置和动作信息。[^blender-white-model-ai-video-camera-lock]
- The author first asks a local AI Agent to write Blender scripts that automatically build a 15-second gray-block white model and export a 16:9 MP4, keeping only camera movement, position, and motion information.[^blender-white-model-ai-video-camera-lock]
- 低清试错阶段使用 Seedance 2.0 Mini 480p，三轮调整后镜头路线、比例和倒地秒数与白模严丝合缝。[^blender-white-model-ai-video-camera-lock]
- In the low-resolution trial phase, Seedance 2.0 Mini 480p is used; after three rounds of adjustment, camera route, proportions, and landing timing align tightly with the white model.[^blender-white-model-ai-video-camera-lock]
- 四款模型同条件对比后，HappyWan 1080p 被认定为最终成片，海螺 H3 未按白模运镜，MAGI-2 因灾难压迫题材多次未过审。[^blender-white-model-ai-video-camera-lock]
- After same-condition comparison of four models, HappyWan 1080p is selected as the final cut; Hailuo H3 did not follow white-model camera moves, and MAGI-2 failed review multiple times due to disaster/oppression themes.[^blender-white-model-ai-video-camera-lock]
- 作者建议先用 480p 便宜模型跑稳镜头和形象，再花钱出高清，可省下至少一半冤枉钱。[^blender-white-model-ai-video-camera-lock]
- The author recommends first locking camera and look with cheap 480p models, then paying for high-definition output, saving at least half of wasted spend.[^blender-white-model-ai-video-camera-lock]
- 商业落地底线是只学运镜和节奏，不把原片当素材，角色和产品需原创或获客户授权，避免版权和审核红线。[^blender-white-model-ai-video-camera-lock]
- The commercial baseline is to only learn camera movement and rhythm, never use the source video as material, and keep characters and products original or client-authorized to avoid copyright and review red lines.[^blender-white-model-ai-video-camera-lock]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2130473203365757112)。 / Original: [link](https://x.com/xiaomovps/status/2130473203365757112).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [仿真就绪开放三维资产 / Simulation-ready open 3D assets](../../topics/simulation-ready-open-3d-assets.md)
- Topic: [智能体自动模式 / Agent auto mode](../../topics/agent-auto-mode.md)

[^blender-white-model-ai-video-camera-lock]: Lock AI Video Camera with Blender White Models, Goodbye to Prompt Blind Boxes
