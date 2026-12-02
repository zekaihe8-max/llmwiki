---
type: Source
title: "百度开源图片转矢量图模型 ERNIE Unlimited SVG"
title_en: "Baidu open-sources image-to-vector model ERNIE Unlimited SVG"
description: "帖文称百度开源 ERNIE Unlimited SVG，通过压缩视觉 Token 与混合专家架构降低完整 SVG 生成的算力开销，并支持本地部署。"
description_en: "The post says Baidu has open-sourced ERNIE Unlimited SVG, reducing the compute cost of generating full SVG code through visual-token compression and a mixture-of-experts architecture while supporting local deployment."
resource: https://x.com/0xLogicrw/status/2127695867121705424
tags: [open-source, svg, vector-graphics, local-deployment]
sources:
  - id: ernie-unlimited-svg-open-source
    resource: https://x.com/0xLogicrw/status/2127695867121705424
    title: "Baidu open-sources image-to-vector model ERNIE Unlimited SVG"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:23:39+08:00
---

# 百度开源图片转矢量图模型 ERNIE Unlimited SVG

*Baidu open-sources image-to-vector model ERNIE Unlimited SVG*

帖文称，百度开源图片转矢量图模型 ERNIE Unlimited SVG，采用 MIT 协议，支持免费商用和本地部署。该模型不再只靠像素描边，而是先识别物体、轮廓、颜色和层级关系，再按图层与精确坐标重绘成可单独编辑的 SVG。[^ernie-unlimited-svg-open-source]

According to the post, Baidu has open-sourced ERNIE Unlimited SVG under the MIT license, allowing free commercial use and local deployment. Instead of tracing pixels only, the model identifies objects, outlines, colors, and hierarchy before rebuilding the image as an editable SVG with layers and precise coordinates.[^ernie-unlimited-svg-open-source]

## 摘要 / Summary

- 百度开源图片转矢量图模型 ERNIE Unlimited SVG，采用 MIT 协议，支持免费商用和本地部署。[^ernie-unlimited-svg-open-source]
- Baidu open-sources ERNIE Unlimited SVG under the MIT license, supporting free commercial use and local deployment.[^ernie-unlimited-svg-open-source]
- 与传统沿像素描边不同，它会先识别画面中的物体、轮廓、颜色和层级关系，再按图层和精确坐标重绘。[^ernie-unlimited-svg-open-source]
- Unlike traditional pixel-tracing tools, it first identifies objects, outlines, colors, and hierarchy, then redraws by layers and precise coordinates.[^ernie-unlimited-svg-open-source]
- 除了 Logo 和图标，它还能处理复杂排版的 PDF、CAD 工程图、建筑蓝图和户型图。[^ernie-unlimited-svg-open-source]
- Beyond logos and icons, it can handle complex-layout PDFs, CAD drawings, architectural blueprints, and floor plans.[^ernie-unlimited-svg-open-source]
- 输入端 DeepEncoder 可将 2048×2048 大图压成 1024 个视觉 Token，输出端采用总参数约 33 亿、每次激活约 5 亿的混合专家架构。[^ernie-unlimited-svg-open-source]
- On the input side, DeepEncoder compresses a 2048×2048 image into 1024 visual tokens; on the output side, it uses a mixture-of-experts architecture with about 3.3 billion total parameters and 500 million activated parameters per inference.[^ernie-unlimited-svg-open-source]
- 模型权重约 6.7GB，支持单卡本地运行，相关权重和推理代码已上架 GitHub、Hugging Face 和魔搭社区，vLLM 也已提供支持。[^ernie-unlimited-svg-open-source]
- The model weights are about 6.7GB and can run locally on a single GPU; the weights and inference code are available on GitHub, Hugging Face, and ModelScope, with vLLM support provided.[^ernie-unlimited-svg-open-source]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2127695867121705424)。 / Original: [link](https://x.com/0xLogicrw/status/2127695867121705424).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)

[^ernie-unlimited-svg-open-source]: Baidu open-sources image-to-vector model ERNIE Unlimited SVG
