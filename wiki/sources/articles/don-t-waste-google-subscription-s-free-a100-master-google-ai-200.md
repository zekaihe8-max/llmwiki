---
type: Source
title: "别浪费 Google 订阅白送的 A100！用透 Google AI 200–1000 算力：Antigravity+Neon 遥控 Colab 保姆全攻略"
title_en: "Don't Waste Google Subscription's Free A100! Master Google AI 200–1000 Compute Units: Antigravity+Neon Remote-Control Colab Full Guide"
description: "一份在 MacBook Air 上通过 Antigravity+Neon 驱动 Google Colab CLI，利用 Google AI 订阅附送算力跑 Blender 光追与 ComfyUI AI 视频的保姆级实测攻略。"
description_en: "A nanny-level practical guide to running Blender ray tracing and ComfyUI AI video on MacBook Air via Antigravity+Neon-driven Google Colab CLI, using compute units bundled with Google AI subscriptions."
resource: https://x.com/servasyy_ai/status/2127254272651968897
tags: [google-colab, colab-cli, ai-compute-units, blender-rendering, comfyui, macbook-air, google-ai-subscription]
sources:
  - id: servasyy-ai-colab-compute-guide
    resource: https://x.com/servasyy_ai/status/2127254272651968897
    title: "Don't Waste Google Subscription's Free A100! Master Google AI 200–1000 Compute Units: Antigravity+Neon Remote-Control Colab Full Guide"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T19:57:38+08:00
---

# 别浪费 Google 订阅白送的 A100！用透 Google AI 200–1000 算力：Antigravity+Neon 遥控 Colab 保姆全攻略

*Don't Waste Google Subscription's Free A100! Master Google AI 200–1000 Compute Units: Antigravity+Neon Remote-Control Colab Full Guide*

帖文称，作者在 MacBook Air 上通过 Antigravity+Neon 驱动 google-colab-cli，借 Google AI 订阅每月附送的 Colab 计算单元（CU），在云端完成 Blender 曼哈顿城光线追踪渲染、ComfyUI + MiniMax H3 有声 AI 视频以及 111 秒 2K《龙珠第三集》超分，两天实测总耗约 29.6 CU，并总结了 T4/L4/A100 选卡“田忌赛马”方法与 8 个避坑点。[^servasyy-ai-colab-compute-guide]

The post claims that on a MacBook Air, the author drove google-colab-cli via Antigravity+Neon, using Colab compute units (CU) bundled with Google AI subscriptions to complete Blender Manhattan ray-tracing rendering, ComfyUI + MiniMax H3 AI video with audio, and 2K upscaling of a 111-second Dragon Ball episode, costing about 29.6 CU in two days of real-world testing, and summarizing T4/L4/A100 card selection "Tian Ji's horse racing" methodology and 8 pitfalls.[^servasyy-ai-colab-compute-guide]

## 摘要 / Summary

- 帖文称，Google AI Plus 每月附送 50 CU，Pro 200 CU，Ultra 5x 1000 CU，Ultra 20x 2000 CU；实测费率 T4 1.24 CU/hr、L4 2.33 CU/hr、A100 10.99 CU/hr。[^servasyy-ai-colab-compute-guide]
- Google AI Plus includes 50 CU/month, Pro 200 CU, Ultra 5x 1000 CU, Ultra 20x 2000 CU; tested rates are T4 1.24 CU/hr, L4 2.33 CU/hr, A100 10.99 CU/hr.[^servasyy-ai-colab-compute-guide]
- 两天实测中，曼哈顿 2K 双帧探针仅 0.21 CU，3 秒 1080p 成片实扣 0.68 CU，111 秒 2K《龙珠第三集》全流程约 29.6 CU（A100 生片 22.5 CU + 双路 L4 升 2K 7.06 CU）。[^servasyy-ai-colab-compute-guide]
- In two days of testing, the Manhattan 2K dual-frame probe cost only 0.21 CU, the 3-second 1080p short film cost 0.68 CU, and the full 111-second 2K Dragon Ball episode cost about 29.6 CU (A100 generation 22.5 CU + dual-L4 2K upscale 7.06 CU).[^servasyy-ai-colab-compute-guide]
- A100 虽有 80 GB 显存但无光追核心，跑 Blender 仅比 L4 快约 15% 而费率是 L4 的 4.7 倍；2K 超分峰值显存仅 19.05 GB，开 A100 等于闲置 60 GB 显存。[^servasyy-ai-colab-compute-guide]
- Although A100 has 80 GB VRAM but no ray-tracing core, it runs Blender only about 15% faster than L4 while charging 4.7 times the rate; 2K upscaling peaks at only 19.05 GB VRAM, so using A100 leaves 60 GB idle.[^servasyy-ai-colab-compute-guide]
- 作者在 Colab 内用 git clone 拉取 110 MB 曼哈顿仓库并云端导出烘焙，从开机到光追不到 1 分钟；T4 上 2K 夜景单帧显存峰值仅 2.3 GB。[^servasyy-ai-colab-compute-guide]
- The author cloned the 110 MB Manhattan repo inside Colab and exported/baked in the cloud, going from boot to ray tracing in under 1 minute; on T4, the 2K night scene peak VRAM was only 2.3 GB.[^servasyy-ai-colab-compute-guide]
- 使用 aria2c -x 16 -s 16 并行拉取权重，将 ComfyUI 冷启动从社区流传的 80 分钟压缩到约 5 分钟，下载峰值达 398–530 MiB/s。[^servasyy-ai-colab-compute-guide]
- Using aria2c -x 16 -s 16 parallel weight downloads compressed ComfyUI cold start from the community-circulated 80 minutes to about 5 minutes, with download peaks of 398–530 MiB/s.[^servasyy-ai-colab-compute-guide]
- 重任务应在 Colab 机内用 subprocess.Popen(start_new_session=True) 后台运行，避免 Mac 休眠断开 WebSocket 导致 trap 清理失效、A100 空转烧掉 69.46 CU。[^servasyy-ai-colab-compute-guide]
- Heavy tasks should run in the background inside Colab via subprocess.Popen(start_new_session=True) to avoid Mac sleep disconnecting WebSocket, which can disable trap cleanup and leave A100 idling, burning 69.46 CU overnight.[^servasyy-ai-colab-compute-guide]

## 相关 / Related

- 原文：[链接](https://x.com/servasyy_ai/status/2127254272651968897)。 / Original: [link](https://x.com/servasyy_ai/status/2127254272651968897).
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)
- Topic: [远程 AI Coding 时笔记本只需轻与续航 / Laptops need only lightness and battery when AI coding is remote](../../topics/laptop-light-battery-remote-ai-coding.md)
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)

[^servasyy-ai-colab-compute-guide]: Don't Waste Google Subscription's Free A100! Master Google AI 200–1000 Compute Units: Antigravity+Neon Remote-Control Colab Full Guide
