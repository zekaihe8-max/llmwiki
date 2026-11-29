---
type: Source
title: "循环 Transformer：参数决定书架大小，循环决定草稿遍数"
title_en: "Looped Transformers: Parameters Decide Shelf Size, Loops Decide Draft Passes"
description: "帖文介绍循环 Transformer：用同一组权重反复计算中间层，以循环而非参数增加深度。"
description_en: "A post introduces looped Transformers, which repeatedly reuse the same middle layers to add depth through loops rather than parameters."
resource: https://x.com/dotey/status/2126711724359233963
tags: [looped-transformers, transformer-architecture, model-design, thinking-machines, z-ai]
sources:
  - id: 6b855a163674cba2
    resource: https://x.com/dotey/status/2126711724359233963
    title: "Looped Transformers: Parameters Decide Shelf Size, Loops Decide Draft Passes"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T19:54:49+08:00
---

# 循环 Transformer：参数决定书架大小，循环决定草稿遍数

*Looped Transformers: Parameters Decide Shelf Size, Loops Decide Draft Passes*

帖文称，Thinking Machines 的 Inkling 2 Mini 和 Z.ai 的 GLM-5.4 都在使用一种把神经网络中间几层原封不动反复计算的循环 Transformer 结构；视频借“书架大小 vs 打草稿遍数”的比喻和 David Louapre 的四组微型实验，解释不加参数如何变深、多循环能否多背知识、临时加轮是否管用、循环过多为何会崩，以及门控如何学会“算完就停”。[^6b855a163674cba2]

The post says Thinking Machines’ Inkling 2 Mini and Z.ai’s GLM-5.4 use a looped Transformer structure that repeatedly computes several middle neural-network layers unchanged; the video uses a “bookshelf size vs. draft passes” metaphor and David Louapre’s four micro-experiments to explain how loops can add depth without added parameters, whether extra loops help memorization or test-time performance, and how gating can learn to stop when done.[^6b855a163674cba2]

## 摘要 / Summary

- 帖文称，Inkling 2 Mini 与 GLM-5.4 使用“把神经网络中间几层原封不动反复算好几遍”的结构。[^6b855a163674cba2]
- The post says Inkling 2 Mini and GLM-5.4 use a structure that repeatedly computes several middle neural-network layers unchanged.[^6b855a163674cba2]
- 视频用“书架大小 vs 打草稿遍数”的比喻，并跟随 David Louapre 的四组微型实验讲解循环 Transformer。[^6b855a163674cba2]
- The video uses a “bookshelf size vs. number of draft passes” metaphor and follows David Louapre’s four micro-experiments to explain looped Transformers.[^6b855a163674cba2]
- 文中列出的问题包括不加参数为何能变深、多循环能否多背知识、考试时临时加轮是否管用、每轮在算什么，以及循环太多为何会崩。[^6b855a163674cba2]
- The questions listed include why depth can increase without added parameters, whether more loops can memorize more, whether adding rounds during an exam helps, what each round computes, and why too many loops can collapse.[^6b855a163674cba2]
- 帖文称门控可以让模型学会“算完就停”。[^6b855a163674cba2]
- The post says gating can teach the model to “stop when done.”[^6b855a163674cba2]
- 一句话结论是参数决定书架多大，循环决定草稿打几遍。[^6b855a163674cba2]
- The one-sentence conclusion is that parameters determine how big the bookshelf is, while loops determine how many draft passes are made.[^6b855a163674cba2]
- 资料来源列出 David Louapre 的《Looped Transformers: thinking twice with the same weights》、Thinking Machines 的 Inkling 2 Mini & TML-d24-varloop-research，以及 Z.ai 的 GLM-5.4。[^6b855a163674cba2]
- The sources listed are David Louapre’s “Looped Transformers: thinking twice with the same weights,” Thinking Machines’ “Inkling 2 Mini & TML-d24-varloop-research,” and Z.ai’s “GLM-5.4.”[^6b855a163674cba2]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2126711724359233963)。 / Original: [link](https://x.com/dotey/status/2126711724359233963).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [AI 任务时界增长 / AI task horizon growth](../../topics/ai-task-horizon-growth.md)

[^6b855a163674cba2]: Looped Transformers: Parameters Decide Shelf Size, Loops Decide Draft Passes
