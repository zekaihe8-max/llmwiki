---
type: Source
title: "低配本地运行 Qwen4-35B-A3B：16GB Mac 和 6GB 显卡也能扛住"
title_en: "Running Qwen4-35B-A3B on Low-End Hardware: 16GB Mac and 6GB GPU Can Handle It"
description: "帖文称 Qwen4-35B-A3B 可将 20.5B Engram 查找表卸载至 NVMe SSD 按需读取，从而在 16GB Mac 或 6GB 显卡设备上本地运行。"
description_en: "The post claims Qwen4-35B-A3B can offload its 20.5B Engram lookup table to NVMe SSD for on-demand reading, enabling local execution on 16GB Macs or 6GB GPU devices."
resource: https://x.com/xiaomovps/status/2129149278459138065
tags: [qwen, local-inference, low-vram, open-weight-models]
sources:
  - id: qwen4-35b-a3b-low-spec-local-run
    resource: https://x.com/xiaomovps/status/2129149278459138065
    title: "Running Qwen4-35B-A3B on Low-End Hardware: 16GB Mac and 6GB GPU Can Handle It"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T19:59:27+08:00
---

# 低配本地运行 Qwen4-35B-A3B：16GB Mac 和 6GB 显卡也能扛住

*Running Qwen4-35B-A3B on Low-End Hardware: 16GB Mac and 6GB GPU Can Handle It*

帖文称，Qwen4-35B-A3B 表面为 35B 参数，算上 20.5B 的 Engram 查找表实际接近 57B，但可将大表留在 NVMe 固态按需读取。作者推荐了 oMLX、Strata、Unsloth Desktop 和 llama.cpp 等低配本地运行方案，并提醒低内存强压会掉智商，且必须使用本机 NVMe 固态。[^qwen4-35b-a3b-low-spec-local-run]

The post claims Qwen4-35B-A3B is nominally 35B but approaches 57B including its 20.5B Engram lookup table, while allowing the large table to remain on NVMe SSD for on-demand reading. The author recommends oMLX, Strata, Unsloth Desktop, and llama.cpp as low-end local inference options, and warns that excessive memory compression reduces intelligence and requires local NVMe storage.[^qwen4-35b-a3b-low-spec-local-run]

## 摘要 / Summary

- Qwen4-35B-A3B 表面 35B，含 20.5B Engram 查找表后实际接近 57B。[^qwen4-35b-a3b-low-spec-local-run]
- Qwen4-35B-A3B is nominally 35B but approaches 57B including its 20.5B Engram lookup table.[^qwen4-35b-a3b-low-spec-local-run]
- oMLX 0.8.5 配 oQ4e-mtp 开启 SSD Offload 后，32GB Mac 常驻内存从 35.2 GB 压到 22.4 GB。[^qwen4-35b-a3b-low-spec-local-run]
- With oMLX 0.8.5 and oQ4e-mtp, enabling SSD Offload reduces resident memory on a 32GB Mac from 35.2 GB to 22.4 GB.[^qwen4-35b-a3b-low-spec-local-run]
- Strata 0.2.26+ 提供 Compact（11.49 GB）、Balanced（22.64 GB）、Ultra（28.08 GB）三档，官方称 6GB 显卡或 16GB Mac 可起步。[^qwen4-35b-a3b-low-spec-local-run]
- Strata 0.2.26+ offers Compact (11.49 GB), Balanced (22.64 GB), and Ultra (28.08 GB) tiers, officially claiming 6GB GPUs or 16GB Macs can get started.[^qwen4-35b-a3b-low-spec-local-run]
- Strata 自测词元一致率：Ultra 97.6%、Balanced 96.8%、Compact 89.3%。[^qwen4-35b-a3b-low-spec-local-run]
- Strata's self-tested token consistency: Ultra 97.6%, Balanced 96.8%, Compact 89.3%.[^qwen4-35b-a3b-low-spec-local-run]
- 硬盘按需读必须放本机 NVMe 固态，机械盘或慢速外接硬盘会导致速度直接崩。[^qwen4-35b-a3b-low-spec-local-run]
- On-demand disk reading must be on local NVMe SSD; mechanical or slow external drives will cause speed to collapse.[^qwen4-35b-a3b-low-spec-local-run]
- llama.cpp 跑需加 --lazy-mode on，8GB 显存配 16GB 内存可跑出十几 tok/s。[^qwen4-35b-a3b-low-spec-local-run]
- Running with llama.cpp requires --lazy-mode on; an 8GB GPU with 16GB RAM can achieve over ten tokens per second.[^qwen4-35b-a3b-low-spec-local-run]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129149278459138065)。 / Original: [link](https://x.com/xiaomovps/status/2129149278459138065).
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)

[^qwen4-35b-a3b-low-spec-local-run]: Running Qwen4-35B-A3B on Low-End Hardware: 16GB Mac and 6GB GPU Can Handle It
