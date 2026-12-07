---
type: Source
title: "本地模型：从0到1小白入门科普"
title_en: "Local Models: A Beginner's Guide from Zero to One"
description: "一篇面向新手的本地大模型入门科普，讲解本地与云端模型的区别、量化、模型命名及选型建议。"
description_en: "A beginner's guide to local large models, explaining the differences between local and cloud models, quantization, model naming, and selection advice."
resource: https://x.com/ai_xiaomu/status/2129860276115952010
tags: [local-ai, local-models, quantization, open-weight-models, consumer-gpu, privacy]
sources:
  - id: local-models-zero-to-one
    resource: https://x.com/ai_xiaomu/status/2129860276115952010
    title: "Local Models: A Beginner's Guide from Zero to One"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T20:11:30+08:00
---

# 本地模型：从0到1小白入门科普

*Local Models: A Beginner's Guide from Zero to One*

「帖文称」本地模型直接下载到电脑中运行，无需联网即可对话，类似在本地文件夹里看电影而非在线流媒体；文章以千问 4 为例，介绍了 Ollama、LM Studio、llama.cpp 等运行软件，以及 Hugging Face 和魔搭（ModelScope）等模型下载渠道。[^local-models-zero-to-one]

The post says local models run directly on your computer without internet, like watching movies from a local folder instead of streaming; using Qwen 4 as an example, it introduces runners such as Ollama, LM Studio, and llama.cpp, and download sources including Hugging Face and ModelScope.[^local-models-zero-to-one]

## 摘要 / Summary

- 本地模型的核心优势是数据安全和不受审查，资料不离开本机，避免云端服务留存或用于训练的风险。[^local-models-zero-to-one]
- The core advantages of local models are data security and freedom from censorship, since data never leaves the local machine and avoids risks of cloud retention or training use.[^local-models-zero-to-one]
- 量化通过降低参数精度压缩模型体积，例如 Q8、Q4、Q2 分别代表每个参数压到 8、4、2 位，建议能上 4 位就上 4 位，2 位以下仅在机器实在不够时将就。[^local-models-zero-to-one]
- Quantization compresses models by lowering parameter precision; Q8, Q4, and Q2 represent 8, 4, and 2 bits per parameter respectively, with advice to use 4-bit when possible and only resort to below 2-bit when hardware is insufficient.[^local-models-zero-to-one]
- 千问 4 全名 Qwen4-35B-A3B 是 MoE 模型，拥有 350 亿参数但每次工作仅调动约 30 亿参数，在 MacBook 上实测每秒可输出 53 到 55 个 token。[^local-models-zero-to-one]
- Qwen4-35B-A3B is an MoE model with 35 billion parameters that activates only about 3 billion per inference, real-tested at 53–55 tokens per second on a MacBook.[^local-models-zero-to-one]
- 选型主要看可用内存或显存，苹果电脑看总内存，Windows 游戏本看独立显卡显存，没有独立显卡的 Windows 笔记本基本跑不动千问 4。[^local-models-zero-to-one]
- Selection depends mainly on available memory or VRAM; Macs use total unified memory, Windows gaming laptops use discrete GPU VRAM, and Windows laptops without discrete graphics generally cannot run Qwen 4.[^local-models-zero-to-one]
- 作者在 64G MacBook 上实测千问 4 可完成发票识别、合同风险排查和员工手册问答，但合同续约涨价等数字计算仍需人工复核。[^local-models-zero-to-one]
- The author tested Qwen 4 on a 64GB MacBook for invoice recognition, contract risk screening, and employee handbook Q&A, but numeric calculations such as contract renewal price increases still require manual verification.[^local-models-zero-to-one]

## 相关 / Related

- 原文：[链接](https://x.com/ai_xiaomu/status/2129860276115952010)。 / Original: [link](https://x.com/ai_xiaomu/status/2129860276115952010).
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)

[^local-models-zero-to-one]: Local Models: A Beginner's Guide from Zero to One
