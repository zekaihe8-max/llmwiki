---
type: Source
title: "Nano Banana 3 用一句话做抠图、深度与法线，全面对标 Meta SAM 3"
title_en: "Nano Banana 3 uses natural-language prompts for segmentation, depth, and surface normals, challenging Meta SAM 3"
description: "谷歌 Nano Banana 3 通过生图方式完成图像分割、深度估计和表面法线计算，在多项零样本测试中与 SAM 系列比较，部分指标领先但成本更高、速度更慢。"
description_en: "Google Nano Banana 3 performs image segmentation, depth estimation, and surface normal calculation via image generation, comparing against the SAM series in multiple zero-shot tests; it leads on some metrics but costs more and runs slower."
resource: https://x.com/dotey/status/2130438265517830420
tags: [google, meta, computer-vision, image-segmentation, depth-estimation]
sources:
  - id: nano-banana-3-vs-sam-3
    resource: https://x.com/dotey/status/2130438265517830420
    title: "Nano Banana 3 uses natural-language prompts for segmentation, depth, and surface normals, challenging Meta SAM 3"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-09T08:26:20+08:00
---

# Nano Banana 3 用一句话做抠图、深度与法线，全面对标 Meta SAM 3

*Nano Banana 3 uses natural-language prompts for segmentation, depth, and surface normals, challenging Meta SAM 3*

帖文称，谷歌 Nano Banana 3 只需一句话提示即可完成抠图、深度估计和表面法线计算，在 DIS-VD、ReasonSeg、Cityscapes 等测试中与 Meta SAM 3 及其变体比较，部分指标领先但成本与速度劣势明显，适合非实时场景，而 SAM 3 仍可免费下载并在本地运行。[^nano-banana-3-vs-sam-3]

The post claims Google Nano Banana 3 can perform segmentation, depth estimation, and surface normal calculation with a single natural-language prompt, comparing it against Meta SAM 3 and variants on DIS-VD, ReasonSeg, Cityscapes and other tests; it leads on some metrics but has clear cost and speed disadvantages, suiting non-real-time scenarios, while SAM 3 remains freely downloadable for local use.[^nano-banana-3-vs-sam-3]

## 摘要 / Summary

- Nano Banana 3 可通过提示词颜色规则输出分割、深度和法线图，再用小程序解码；SAM 3 仅支持短词提示，不处理长描述或深度/法线。[^nano-banana-3-vs-sam-3]
- Nano Banana 3 outputs segmentation, depth, and normal maps via prompt-agreed color rules and decodes them with a small program; SAM 3 only supports short-word prompts and does not handle long descriptions or depth/normals.[^nano-banana-3-vs-sam-3]
- 在 DIS-VD 高精度抠图测试中，Nano Banana 3 得分 88.7%，高于 HQ-SAM 的 66.2%。[^nano-banana-3-vs-sam-3]
- On the DIS-VD high-precision matting test, Nano Banana 3 scored 88.7%, higher than HQ-SAM's 66.2%.[^nano-banana-3-vs-sam-3]
- 深度估计方面，Nano Banana 3 在“谁近谁远”判断准确率达 95%-99%，但直接算几米远时误差在 1.25 倍以内的像素仅占 36%-66%，不如专用模型。[^nano-banana-3-vs-sam-3]
- For depth estimation, Nano Banana 3 achieves 95%-99% accuracy in judging relative distance, but only 36%-66% of pixels have absolute distance error within 1.25x, below dedicated models.[^nano-banana-3-vs-sam-3]
- 谷歌列出的限制包括：偶尔不按约定颜色作图、深度图边缘有杂点、真实距离不准、比专用小模型慢且成本更高。[^nano-banana-3-vs-sam-3]
- Google lists limitations including occasional color-rule violations, floating artifacts at depth-map edges, inaccurate real-world distance, and slower speed/higher cost than dedicated small models.[^nano-banana-3-vs-sam-3]
- Nano Banana 3 调用模型名为 gemini-nano-banana-3，输出 PNG，分辨率可选 1K 或 2K，文章未给单张图价格。[^nano-banana-3-vs-sam-3]
- Nano Banana 3 is invoked as gemini-nano-banana-3, outputs PNG, with optional 1K or 2K resolution; the article does not state per-image price.[^nano-banana-3-vs-sam-3]
- SAM 3 在一块 H200 显卡上处理 100 多个物体的图片需 30 毫秒，SAM 3.1 视频处理速度再提升一倍，Facebook Marketplace 已使用。[^nano-banana-3-vs-sam-3]
- SAM 3 processes images with over 100 objects in 30 ms on one H200 GPU; SAM 3.1 doubles video processing speed and is used by Facebook Marketplace.[^nano-banana-3-vs-sam-3]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2130438265517830420)。 / Original: [link](https://x.com/dotey/status/2130438265517830420).
- Topic: [Pro 与 Flash 模型策略 / Pro vs Flash model strategy](../../topics/pro-vs-flash-model-strategy.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)

[^nano-banana-3-vs-sam-3]: Nano Banana 3 uses natural-language prompts for segmentation, depth, and surface normals, challenging Meta SAM 3
