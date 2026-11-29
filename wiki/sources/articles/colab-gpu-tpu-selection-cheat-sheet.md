---
type: Source
title: "Colab GPU/TPU 选卡速查"
title_en: "Colab GPU/TPU selection cheat sheet"
description: "帖文整理 Google Colab 的 GPU/TPU 规格、CU 消耗与适用任务，并给出省 CU 的实战习惯。"
description_en: "The post organizes Google Colab GPU/TPU specs, compute-unit costs, and suitable tasks, plus practical habits for saving compute units."
resource: https://x.com/0xlangeai/status/2126805585278439440
tags: [google-colab, gpu, tpu, compute-units, cloud-ai]
sources:
  - id: colab-gpu-tpu-selection-cheatsheet
    resource: https://x.com/0xlangeai/status/2126805585278439440
    title: "Colab GPU/TPU selection cheat sheet"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T19:58:46+08:00
---

# Colab GPU/TPU 选卡速查

*Colab GPU/TPU selection cheat sheet*

帖文称，用 Google Colab 跑模型最容易踩的坑是选错卡；只要连着运行时就会按小时扣计算单元，发呆改代码也在烧钱，而且不同规格消耗差了 15 倍。作者把 Colab 现有的 GPU / TPU 规格整理成选卡速查，按任务对号入座，并给出三段式切换、订阅别乱买、最后 Cell 自动释放等省 CU 习惯。[^colab-gpu-tpu-selection-cheatsheet]

The post says the easiest pitfall when running models on Google Colab is choosing the wrong card; compute units are charged hourly while the runtime is connected, even when idle, and consumption can differ by 15x across specs. It turns current Colab GPU/TPU options into a task-based quick reference and shares compute-saving habits such as staged switching, careful subscription choices, and automatic runtime release.[^colab-gpu-tpu-selection-cheatsheet]

## 摘要 / Summary

- T4 与 L4：T4 为 15G 显存、免费或约 1.5 CU/h，适合入门学习、传统 CV、BERT、Whisper、7B 模型 4-bit 轻量试跑，但不支持 BF16 和 FlashAttention-2；L4 为 24G 显存、约 2–3 CU/h，支持 BF16/FP8 和约 53G 内存，适合 7B–14B 模型 LoRA/Unsloth 微调与推理、SDXL/Flux 量化画图。[^colab-gpu-tpu-selection-cheatsheet]
- T4 and L4: T4 has 15G VRAM and costs free or about 1.5 CU/h, suitable for learning, traditional CV, BERT, Whisper, and light 4-bit 7B trials, but lacks BF16 and FlashAttention-2; L4 has 24G VRAM, about 2–3 CU/h, supports BF16/FP8 and about 53G RAM, and fits 7B–14B LoRA/Unsloth fine-tuning/inference and quantized SDXL/Flux image generation.[^colab-gpu-tpu-selection-cheatsheet]
- A100 为 40G / 80G 显存、约 5.5–10.5 CU/h，适合 7B–14B 全参微调、32B 模型微调、文生视频/扩散模型训练和 RL 训练；帖文称其高带宽且生态最稳，几乎所有开源项目默认都在 A100 上验证过。[^colab-gpu-tpu-selection-cheatsheet]
- A100 comes in 40G/80G VRAM at about 5.5–10.5 CU/h and fits full fine-tuning of 7B–14B models, 32B model fine-tuning, text-to-video/diffusion training, and RL training; the post says its high bandwidth and stable ecosystem make it the default validation target for almost all open-source projects.[^colab-gpu-tpu-selection-cheatsheet]
- G4 / RTX PRO 6000 为 96G 显存、约 7–10 CU/h，适合单卡塞 32B–70B 模型（量化/LoRA）、长上下文推理、高分辨率视频/3D 生成；帖文称其 96G 显存和 176G 内存比 H100 显存还大，每小时消耗却只有 H100 的一半左右。[^colab-gpu-tpu-selection-cheatsheet]
- G4 / RTX PRO 6000 offers 96G VRAM at about 7–10 CU/h and fits running 32B–70B models on one card via quantization/LoRA, long-context inference, and high-resolution video/3D generation; the post says its 96G VRAM and 176G RAM exceed H100 VRAM while costing about half as much per hour.[^colab-gpu-tpu-selection-cheatsheet]
- H100 为 80G 显存、约 18 CU/h，适合代码 100% 跑通后的大规模训练或赶 Deadline 暴力刷实验；帖文提醒 100 CU 只够跑约 5.5 小时，不要开着 H100 写代码、pip install 或下权重。[^colab-gpu-tpu-selection-cheatsheet]
- H100 has 80G VRAM at about 18 CU/h and is for large-scale training after the code is fully working or deadline-driven brute-force experiments; the post warns that 100 CU lasts only about 5.5 hours, so do not keep H100 running while coding, pip installing, or downloading weights.[^colab-gpu-tpu-selection-cheatsheet]
- TPU v6e-1 为 32G HBM、约 4 CU/h，适合 JAX / Flax / Keras 3 玩家（比如微调 Gemma）；帖文称它用约 4 CU/h 就能拿到接近旗舰卡的 BF16 算力，但常规 PyTorch + CUDA 算子用户不宜选 TPU。[^colab-gpu-tpu-selection-cheatsheet]
- TPU v6e-1 has 32G HBM at about 4 CU/h and suits JAX/Flax/Keras 3 users, such as fine-tuning Gemma; the post says it provides near-flagship BF16 compute for about 4 CU/h, but users with conventional PyTorch + CUDA operators should avoid TPU.[^colab-gpu-tpu-selection-cheatsheet]
- 省 CU 习惯：先开 CPU 写代码、挂 Drive、下好数据集和模型，再切 T4/L4 跑 10 个 step 确认不报错，最后切 A100/G4/H100 正式跑；偶尔用可买 Pay-As-You-Go（$9.99/100 CU，90 天有效），需要挂通宵或开 G4/H100 再上 Pro+；最后一个 Cell 加上 runtime.unassign() 自动释放。[^colab-gpu-tpu-selection-cheatsheet]
- Compute-saving habits: start with CPU for coding, Drive mounting, and downloading datasets/models; switch to T4/L4 for 10 steps to confirm no errors; then switch to A100/G4/H100 for the real run. For occasional use, buy Pay-As-You-Go ($9.99/100 CU, valid for 90 days); use Pro+ for overnight runs or G4/H100. Add runtime.unassign() in the last cell to release automatically.[^colab-gpu-tpu-selection-cheatsheet]

## 相关 / Related

- 原文：[链接](https://x.com/0xlangeai/status/2126805585278439440)。 / Original: [link](https://x.com/0xlangeai/status/2126805585278439440).
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [个人 Agent 云环境的备份、隔离与定时检查 / Personal-agent cloud env: backup, isolation, and schedule checks](../../topics/personal-agent-cloud-env-pitfalls.md)
- Topic: [高端 AI 订阅价值 / Premium AI subscription value](../../topics/premium-ai-subscription-value.md)

[^colab-gpu-tpu-selection-cheatsheet]: Colab GPU/TPU selection cheat sheet
