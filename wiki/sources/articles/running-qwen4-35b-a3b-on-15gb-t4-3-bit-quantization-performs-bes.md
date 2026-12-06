---
type: Source
title: "在 15GB T4 上跑 Qwen4-35B-A3B：3-bit 量化综合表现最佳"
title_en: "Running Qwen4-35B-A3B on 15GB T4: 3-bit quantization performs best overall"
description: "在 15GB 显存的 Tesla T4 上实测 Qwen4-35B-A3B 四档量化，发现 3-bit 混合卸载综合表现最好，4-bit 因速度暴跌体验最差"
description_en: "Testing four quantization levels of Qwen4-35B-A3B on a 15GB Tesla T4 shows 3-bit mixed offloading performs best overall, while 4-bit suffers severe speed drops and the worst experience"
resource: https://x.com/xiaomovps/status/2129404208843510075
tags: [agents, local-llm, quantization, gpu-inference, qwen]
sources:
  - id: qwen4-35b-a3b-t4-quantization-comparison
    resource: https://x.com/xiaomovps/status/2129404208843510075
    title: "Running Qwen4-35B-A3B on 15GB T4: 3-bit quantization performs best overall"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:09:31+08:00
---

# 在 15GB T4 上跑 Qwen4-35B-A3B：3-bit 量化综合表现最佳

*Running Qwen4-35B-A3B on 15GB T4: 3-bit quantization performs best overall*

帖文称，在单卡 15GB 显存 + 12GB 内存的 Tesla T4 上，使用社区现成 Unsloth GGUF 权重串行跑了 Qwen4-35B-A3B 的 1-bit 到 4-bit 四档量化，并将全部版本接入 pi Agent，用同一 Prompt 纯代码绘制巴黎埃菲尔铁塔并拼成 2×2 四宫格对比视频。实测显示，3-bit（UD-Q3_K_XL）混合卸载后综合表现最佳，画质与稳定性登顶；2-bit 全进显存、速度 33–38 tok/s，建筑质感已很出色；1-bit 建模过于粗糙，4-bit 因硬塞进联合内存导致速度暴跌至 3.5–4.4 tok/s 且上下文被迫缩水，观感反而不如 2-bit 和 3-bit。[^qwen4-35b-a3b-t4-quantization-comparison]

The post claims that on a single Tesla T4 with 15GB VRAM and 12GB system memory, four quantization levels of Qwen4-35B-A3B (1-bit to 4-bit) were serially run using community Unsloth GGUF weights, and all versions were connected to a pi Agent to render the Eiffel Tower in pure code with the same prompt, then compiled into a 2×2 comparison video. Testing shows 3-bit (UD-Q3_K_XL) with mixed offloading performed best overall in image quality and stability; 2-bit ran fully in VRAM at 33–38 tok/s with strong architectural texture; 1-bit was too rough, while 4-bit suffered speed drops to 3.5–4.4 tok/s and forced context shrinkage due to memory pressure, delivering worse visual impact than 2-bit and 3-bit.[^qwen4-35b-a3b-t4-quantization-comparison]

## 摘要 / Summary

- 1-bit（UD-IQ1_S）占用 9.75GB 核心显存，速度 35–41 tok/s，跑 8 轮 / 3.5 万 tokens 耗时 20 分钟，514 行代码 0 报错，但整体像塑料白模，天空有低模分面缝。[^qwen4-35b-a3b-t4-quantization-comparison]
- 1-bit (UD-IQ1_S) used 9.75GB core VRAM, speed 35–41 tok/s, ran 8 rounds / 35k tokens in 20 minutes, 514 lines of code with 0 errors, but overall looked like a plastic white model with visible low-poly sky seams.[^qwen4-35b-a3b-t4-quantization-comparison]
- 2-bit（UD-IQ2_XXS）占用 11.88GB 核心显存，速度 33–38 tok/s，跑 17 轮 / 4.59 万 tokens 耗时 28 分钟，633 行代码，金属泛光和闪烁金灯质感大幅提升，唯一瑕疵是因 Math.abs 导致天空着色器变成纯黑夜空。[^qwen4-35b-a3b-t4-quantization-comparison]
- 2-bit (UD-IQ2_XXS) used 11.88GB core VRAM, speed 33–38 tok/s, ran 17 rounds / 45.9k tokens in 28 minutes, 633 lines of code, with metallic highlights and flashing gold lights greatly improved; the only flaw was a black night sky caused by a Math.abs shader bug.[^qwen4-35b-a3b-t4-quantization-comparison]
- 3-bit（UD-Q3_K_XL）采用 24 层 GPU（12.5GB）+ 16 层内存，速度 11.7–13.8 tok/s，跑 6 轮 / 1.75 万 tokens 耗时 24 分钟，771 行代码 0 报错，巴黎蓝调黄昏天穹、双探照灯、棕铜铁桁架和三层暖金灯带齐全，综合表现最好。[^qwen4-35b-a3b-t4-quantization-comparison]
- 3-bit (UD-Q3_K_XL) used 24 GPU layers (12.5GB) + 16 memory layers, speed 11.7–13.8 tok/s, ran 6 rounds / 17.5k tokens in 24 minutes, 771 lines with 0 errors, featuring Paris blue twilight sky, dual spotlights, brown-copper iron trusses, and three-tier warm gold lights; best overall performance.[^qwen4-35b-a3b-t4-quantization-comparison]
- 4-bit（UD-Q4_K_XL）采用 21 层 GPU（13.7GB）+ 19 层内存，速度掉到 3.5–4.4 tok/s，仅用 3 轮 / 1.32 万 tokens 一发写完但耗时 63 分钟，708 行代码 0 报错，塔身偏暗成剪影，观感不如 3-bit 和 2-bit。[^qwen4-35b-a3b-t4-quantization-comparison]
- 4-bit (UD-Q4_K_XL) used 21 GPU layers (13.7GB) + 19 memory layers, speed dropped to 3.5–4.4 tok/s, completed in 3 rounds / 13.2k tokens but took 63 minutes, 708 lines with 0 errors; the tower appeared as a dark silhouette, with worse visual impact than 3-bit and 2-bit.[^qwen4-35b-a3b-t4-quantization-comparison]
- 四个版本全部拉成 API 接入 pi Agent，全程只花 5.6 个计算单元，折合约 0.56 美元；四档量化的 11.52GB Engram 文件 SHA256 完全一致，硬链接复用省下 34.5GB 流量。[^qwen4-35b-a3b-t4-quantization-comparison]
- All four versions were exposed as APIs and connected to the pi Agent, using only 5.6 compute units total (~$0.56); the 11.52GB Engram files for all four quantizations had identical SHA256 hashes, and hard-link reuse saved 34.5GB of traffic.[^qwen4-35b-a3b-t4-quantization-comparison]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129404208843510075)。 / Original: [link](https://x.com/xiaomovps/status/2129404208843510075).
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)

[^qwen4-35b-a3b-t4-quantization-comparison]: Running Qwen4-35B-A3B on 15GB T4: 3-bit quantization performs best overall
