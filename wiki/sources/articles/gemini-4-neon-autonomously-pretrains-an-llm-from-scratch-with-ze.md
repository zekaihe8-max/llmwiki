---
type: Source
title: "Gemini 4 Neon 零人工介入自主完成 LLM 从零预训练"
title_en: "Gemini 4 Neon Autonomously Pretrains an LLM From Scratch With Zero Human Intervention"
description: "帖文称，Gemini 4 Neon 借助 Antigravity 在双机 16 张 H100 上零人工介入、24 小时从零训出 5.3B 总参数、1B 激活参数的 MoE 模型，性能超过同规模稠密模型。"
description_en: "The post says that with Antigravity, Gemini 4 Neon spent 24 hours training a 5.3B-total/1B-active-parameter MoE model from scratch on 16 H100 GPUs with zero human intervention, reportedly beating same-size dense models."
resource: https://x.com/Gorden_Sun/status/2129516489418080546
tags: [agents, gemini, autonomy, moe, llm-training]
sources:
  - id: gemini-4-neon-autonomous-pretraining
    resource: https://x.com/Gorden_Sun/status/2129516489418080546
    title: "Gemini 4 Neon Autonomously Pretrains an LLM From Scratch With Zero Human Intervention"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:12:58+08:00
---

# Gemini 4 Neon 零人工介入自主完成 LLM 从零预训练

*Gemini 4 Neon Autonomously Pretrains an LLM From Scratch With Zero Human Intervention*

Gorden Sun 在 X 上称，他使用 Antigravity 加 Gemini 4 Neon，在两台各配备 8 张 NVIDIA H100 80GB 显卡的服务器上，以双机 16 卡分布式训练、全程零人工介入的方式，用 24 小时从零训练出总参数 5.3B、激活参数 1B 的 MoE 模型，其性能超过同等规模的稠密模型。帖文称从制定实验策略到撰写论文的各个环节均由 Gemini 4 Neon 自主完成，并以「能独立完成这一整套的人不多吧？」作结。帖文附有论文与模型链接，以上细节均来自该帖，未见独立验证。[^gemini-4-neon-autonomous-pretraining]

In a post on X, Gorden Sun says he used Antigravity plus Gemini 4 Neon to train a MoE model from scratch in 24 hours on two servers with 8 NVIDIA H100 80GB GPUs each. The post describes a dual-node, 16-GPU distributed run with zero human intervention, yielding 5.3B total and 1B active parameters and reportedly outperforming dense models of the same size. According to the post, Gemini 4 Neon autonomously handled everything from setting the experiment strategy to writing the paper, and it closes by asking how few people could complete this entire workflow independently. The post links to the paper and the model; all details come from the post itself and have not been independently verified.[^gemini-4-neon-autonomous-pretraining]

## 摘要 / Summary

- 帖文称硬件与配置为 Antigravity + Gemini 4 Neon，两台各配备 8 张 NVIDIA H100 80GB 显卡的服务器，共 16 卡双机分布式训练，训练耗时 24 小时。[^gemini-4-neon-autonomous-pretraining]
- The post says the setup was Antigravity + Gemini 4 Neon on two servers with 8 NVIDIA H100 80GB GPUs each, trained over 24 hours using dual-node, 16-GPU distributed training.[^gemini-4-neon-autonomous-pretraining]
- 训出的模型为总参数 5.3B、激活参数 1B 的 MoE 模型，帖文称其性能超过同等规模的稠密模型。[^gemini-4-neon-autonomous-pretraining]
- The resulting model is a MoE with 5.3B total parameters and 1B active parameters, which the post claims outperforms dense models of the same size.[^gemini-4-neon-autonomous-pretraining]
- 帖文称从制定实验策略到撰写论文全程零人工介入，均由 Gemini 4 Neon 自主完成。[^gemini-4-neon-autonomous-pretraining]
- The post says there was zero human intervention throughout, from setting the experiment strategy to writing the paper, all done autonomously by Gemini 4 Neon.[^gemini-4-neon-autonomous-pretraining]
- 帖文列举的自主环节包括：编写 Tokenizer、模型架构与 Muon 优化器脚本的代码，配置双机 16 卡分布式训练，运行 25 组消融实验，排查硬件与编译报错，以及模型融合与撰写论文。[^gemini-4-neon-autonomous-pretraining]
- The steps the post says Gemini 4 Neon handled autonomously include writing the code (tokenizer, model architecture, Muon optimizer script), configuring dual-node 16-GPU distributed training, running 25 ablation experiments, debugging hardware and compilation errors, and model merging and paper writing.[^gemini-4-neon-autonomous-pretraining]
- 帖文以「能独立完成这一整套的人不多吧？」收尾，并附有论文链接（pretrainbench.org/papers/1123-19…，原文截断）和训练出的模型链接（huggingface.co/PreTrainBench/…，原文截断）。[^gemini-4-neon-autonomous-pretraining]
- The post ends by asking how few people could independently complete this whole workflow, and links to the paper (pretrainbench.org/papers/1123-19…, truncated in the source) and the trained model (huggingface.co/PreTrainBench/…, truncated in the source).[^gemini-4-neon-autonomous-pretraining]

## 相关 / Related

- 原文：[链接](https://x.com/Gorden_Sun/status/2129516489418080546)。 / Original: [link](https://x.com/Gorden_Sun/status/2129516489418080546).
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)
- Topic: [AI 任务时界增长 / AI task horizon growth](../../topics/ai-task-horizon-growth.md)

[^gemini-4-neon-autonomous-pretraining]: Gemini 4 Neon Autonomously Pretrains an LLM From Scratch With Zero Human Intervention
