---
type: Source
title: "Kandinsky ImageSR 2.0：开源图像放大，本地实测效果好但吃显存"
title_en: "Kandinsky ImageSR 2.0: Open-Source Image Upscaling That Works Locally but Demands VRAM"
description: "宝玉称 Kandinsky ImageSR 2.0 本地放大效果很好，但模型文件达 8.1 GB、约需 16 GB GPU 显存。"
description_en: "Baoyu says Kandinsky ImageSR 2.0 upscales images well in local testing, but its 8.1 GB model needs about 16 GB of GPU VRAM."
resource: https://x.com/dotey/status/2127178148689109172
tags: [image-upscaling, super-resolution, open-source, local-inference, gpu-vram]
sources:
  - id: kandinsky-imagesr-2-local-upscale
    resource: https://x.com/dotey/status/2127178148689109172
    title: "Kandinsky ImageSR 2.0: Open-Source Image Upscaling That Works Locally but Demands VRAM"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:11:43+08:00
---

# Kandinsky ImageSR 2.0：开源图像放大，本地实测效果好但吃显存

*Kandinsky ImageSR 2.0: Open-Source Image Upscaling That Works Locally but Demands VRAM*

帖文称，Kandinsky Lab 开源的 Kandinsky ImageSR 2.0 放大图片效果相当不错，作者已本地实测，但资源消耗相对较大：模型文件 8.1 GB，约需 16 GB GPU 显存。所引用的 lencx_ 帖文（11 月 29 日）介绍，它能在原尺寸下把画面修得更通透，也能将宽高直接放大到 2 倍或 4 倍（如 1024×1024 放大到 4096×4096），且不用写提示词、省去庞大的文本编码器，使用门槛低。[^kandinsky-imagesr-2-local-upscale]

According to the post, Kandinsky Lab's open-source Kandinsky ImageSR 2.0 upscales images very well and has been tested locally by the author, but it is relatively resource-hungry: an 8.1 GB model and about 16 GB of GPU VRAM. The quoted Nov 29 post by lencx_ says it can sharpen an image at its original size or enlarge it 2x or 4x (e.g., 1024×1024 to 4096×4096), with no prompts and no bulky text encoder, making it easy to use.[^kandinsky-imagesr-2-local-upscale]

## 摘要 / Summary

- 宝玉（@dotey）称已本地实测 Kandinsky ImageSR 2.0，放大图片效果很好。[^kandinsky-imagesr-2-local-upscale]
- Baoyu (@dotey) says he has tested Kandinsky ImageSR 2.0 locally and that its image upscaling works very well.[^kandinsky-imagesr-2-local-upscale]
- 帖文称该模型资源消耗相对较大：模型文件 8.1 GB，约需 16 GB GPU 显存。[^kandinsky-imagesr-2-local-upscale]
- The post says the model is relatively resource-heavy: 8.1 GB of model files and about 16 GB of GPU VRAM.[^kandinsky-imagesr-2-local-upscale]
- 所引用的 lencx_ 帖文（11 月 29 日）建议，手头有需要提清晰度或放大的图片可以试试 Kandinsky Lab 开源的 Kandinsky ImageSR 2.0。[^kandinsky-imagesr-2-local-upscale]
- The quoted Nov 29 post by lencx_ suggests trying Kandinsky Lab's open-source Kandinsky ImageSR 2.0 for images that need more clarity or enlarging.[^kandinsky-imagesr-2-local-upscale]
- 据该帖文，它能在原尺寸下把画面修得更通透，也能将宽高直接放大到 2 倍或 4 倍，例如把 1024×1024 放大到 4096×4096。[^kandinsky-imagesr-2-local-upscale]
- According to that post, it can make an image clearer at its original size and can directly enlarge width and height 2x or 4x, e.g., 1024×1024 to 4096×4096.[^kandinsky-imagesr-2-local-upscale]
- 该帖文称使用门槛低：不用写提示词，也省去了庞大的文本编码器，只需调一下 0–8（抓取文本在此处截断）。[^kandinsky-imagesr-2-local-upscale]
- The post says it is easy to use: no prompts and no bulky text encoder, just adjust 0–8 (the fetched text cuts off here).[^kandinsky-imagesr-2-local-upscale]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2127178148689109172)。 / Original: [link](https://x.com/dotey/status/2127178148689109172).
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [生图姿势参考库与质量边界 / Pose reference libraries and quality boundaries](../../topics/image-generation-pose-reference-libraries.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)

[^kandinsky-imagesr-2-local-upscale]: Kandinsky ImageSR 2.0: Open-Source Image Upscaling That Works Locally but Demands VRAM
