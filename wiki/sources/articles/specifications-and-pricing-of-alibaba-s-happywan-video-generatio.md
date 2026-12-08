---
type: Source
title: "阿里 HappyWan 视频生成模型的规格与价格"
title_en: "Specifications and Pricing of Alibaba's HappyWan Video Generation Model"
description: "阿里发布支持 45 秒单次直出和 70 项多模态参考的 HappyWan 视频生成模型，并公布百炼 API 按秒计费标准。"
description_en: "Alibaba releases the HappyWan video model supporting 45-second single-pass output and 70 multimodal references, and announces Bailian API per-second pricing."
resource: https://x.com/0xLogicrw/status/2130102810771681331
tags: [alibaba, happywan, video-generation, api-pricing]
sources:
  - id: ali-happywan-specs-pricing
    resource: https://x.com/0xLogicrw/status/2130102810771681331
    title: "Specifications and Pricing of Alibaba's HappyWan Video Generation Model"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-08T19:59:20+08:00
---

# 阿里 HappyWan 视频生成模型的规格与价格

*Specifications and Pricing of Alibaba's HappyWan Video Generation Model*

帖文称，阿里巴巴发布新一代全模态视频生成模型 HappyWan，全球首次支持单次原生直出最长 45 秒有声视频，单次参考素材上限提升至 70 个；模型在阿里云百炼标准版 API 按秒计费，480P、720P、1080P 分别为每秒 0.3 元、0.6 元、1.2 元，45 秒 720P 视频约需 27 元，1080P 约需 54 元。[^ali-happywan-specs-pricing]

The post claims Alibaba has released the next-generation full-modal video model HappyWan, the first globally to support native single-pass output of up to 45 seconds with audio, raising the single-pass reference limit to 70 items; the model is billed per second on Alibaba Cloud Bailian Standard API at 0.3, 0.6, and 1.2 yuan per second for 480P, 720P, and 1080P respectively, with a 45-second 720P video costing about 27 yuan and 1080P about 54 yuan.[^ali-happywan-specs-pricing]

## 摘要 / Summary

- HappyWan 支持单次原生直出最长 45 秒有声视频，单次参考素材上限 70 个（最多 50 张图片、10 段视频、10 段音频，参考视频与音频各自总时长不超过 45 秒）。[^ali-happywan-specs-pricing]
- HappyWan supports native single-pass output of up to 45 seconds with audio, with a single-pass reference limit of 70 items (max 50 images, 10 videos, 10 audio; reference video and audio each total no more than 45 seconds).[^ali-happywan-specs-pricing]
- 百炼标准版 API 按秒计费，480P、720P、1080P 分别为每秒 0.3 元、0.6 元、1.2 元，开启或关闭音频同价，输入参考视频按对应输出分辨率同价计费。[^ali-happywan-specs-pricing]
- Bailian Standard API bills per second at 0.3, 0.6, and 1.2 yuan per second for 480P, 720P, and 1080P respectively; audio on/off is the same price, and input reference videos are billed at the corresponding output resolution at the same price.[^ali-happywan-specs-pricing]
- 仅算生成端费用，一条 45 秒的 720P 视频需要 27 元，1080P 需要 54 元。[^ali-happywan-specs-pricing]
- Counting only generation-side costs, a 45-second 720P video costs 27 yuan, and 1080P costs 54 yuan.[^ali-happywan-specs-pricing]
- 模型支持文生视频、首尾帧生成、单双向视频延长，以及对长片段指定时间段和元素的精准编辑，并原生生成数十种语言和方言的对白、音乐与画面文字。[^ali-happywan-specs-pricing]
- The model supports text-to-video, first/last frame generation, single/directional video extension, and precise editing of specified time periods and elements in long segments, natively generating dialogue, music, and on-screen text in dozens of languages and dialects.[^ali-happywan-specs-pricing]
- API 同步提供标准版和速度更快的 prime 版，目前模型已上线阿里云百炼、QwenCloud 及 LibTV 等平台。[^ali-happywan-specs-pricing]
- The API simultaneously provides standard and faster prime versions; the model is currently available on Alibaba Cloud Bailian, QwenCloud, and LibTV.[^ali-happywan-specs-pricing]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2130102810771681331)。 / Original: [link](https://x.com/0xLogicrw/status/2130102810771681331).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [Pro 与 Flash 模型策略 / Pro vs Flash model strategy](../../topics/pro-vs-flash-model-strategy.md)
- Topic: [生图姿势参考库与质量边界 / Pose reference libraries and quality boundaries](../../topics/image-generation-pose-reference-libraries.md)

[^ali-happywan-specs-pricing]: Specifications and Pricing of Alibaba's HappyWan Video Generation Model
