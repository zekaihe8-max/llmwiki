---
type: Source
title: "研究博客：MedGemma 2，面向健康 AI 开发者的开放模型"
title_en: "Introducing MedGemma 2: Our most capable open model for health AI developers"
description: "帖文称 Google 发布 MedGemma 2，基于 Gemma 4，面向健康 AI 开发者提供原生医疗工具调用、引用落地与服务器及边缘设备两种规格的开放模型。"
description_en: "The post announces MedGemma 2, an open health AI model built on Gemma 4 with native medical tool calling, grounding, and server- and edge-oriented sizes."
resource: https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers
tags: [open-models, health-ai, tool-calling, edge-ai, medgemma]
sources:
  - id: introducing-medgemma-2
    resource: https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers
    title: "Introducing MedGemma 2: Our most capable open model for health AI developers"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T08:22:04+08:00
---

# 研究博客：MedGemma 2，面向健康 AI 开发者的开放模型

*Introducing MedGemma 2: Our most capable open model for health AI developers*

帖文称，MedGemma 2 是 Google 面向健康 AI 开发者推出的开放模型，基于 Gemma 4，加入原生医疗工具调用与 grounding 能力，并提供面向服务器和边缘设备的两种规格。[^introducing-medgemma-2]

The post presents MedGemma 2 as an open model for health AI developers, built on Gemma 4 with native medical tool calling and grounding, offered in two sizes for servers and edge devices.[^introducing-medgemma-2]

## 摘要 / Summary

- MedGemma 2 基于 Gemma 4，支持多模态输入和文本输出，提供 26B MoE 与 E4B 两种规格，其中 26B MoE 每 token 激活 4B 参数。[^introducing-medgemma-2]
- MedGemma 2 is built on Gemma 4, supports multimodal input and text output, and comes in 26B MoE and E4B sizes, with the 26B MoE activating 4B parameters per token.[^introducing-medgemma-2]
- 帖文称 MedGemma 2 加入原生医疗工具调用，可生成 SQL 和 FHIR 查询、编写可在沙箱中运行的临床评分 Python 代码，并基于给定参考资料生成带引用的回答。[^introducing-medgemma-2]
- The post says MedGemma 2 adds native medical tool calling, can generate SQL and FHIR queries, write sandbox-runnable Python code for clinical scores, and produce cited answers grounded in supplied references.[^introducing-medgemma-2]
- 帖文称在 MedAgentBench、AgentEHR、MedCalc-Bench-Verified 和内部 grounding 基准上，MedGemma 2 相对 Gemma 4 有提升，例如 E4B 在 MedCalc-Bench-Verified 上相对准确率提升 56%。[^introducing-medgemma-2]
- The post reports MedGemma 2 improvements over Gemma 4 on MedAgentBench, AgentEHR, MedCalc-Bench-Verified, and an internal grounding benchmark, including a 56% relative accuracy gain for E4B on MedCalc-Bench-Verified.[^introducing-medgemma-2]
- 部署方面，16-bit 的 MedGemma 2 26B MoE 可在单张 80GB 以上 GPU 上运行；16-bit 的 E4B 可在 24GB GPU 或 PC/Mac 工作站运行，4-bit 混合精度版本面向移动和桌面设备。[^introducing-medgemma-2]
- For deployment, the 16-bit MedGemma 2 26B MoE can run on a single 80GB+ GPU; the 16-bit E4B can run on a 24GB GPU or PC/Mac workstation, while a 4-bit mixed-precision build targets mobile and desktop devices.[^introducing-medgemma-2]
- 帖文称 MedGemma 2 可通过 Hugging Face Transformers、vLLM、Ollama、Unsloth、llama.cpp、MLX 以及 Google Cloud Model Garden 等生态进行部署和微调。[^introducing-medgemma-2]
- The post says MedGemma 2 can be deployed and fine-tuned across ecosystems including Hugging Face Transformers, vLLM, Ollama, Unsloth, llama.cpp, MLX, and Google Cloud Model Garden.[^introducing-medgemma-2]

## 相关 / Related

- 原文：[链接](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers)。 / Original: [link](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [可编程边缘计算 / Programmable edge compute](../../topics/programmable-edge-compute.md)

[^introducing-medgemma-2]: Introducing MedGemma 2: Our most capable open model for health AI developers
