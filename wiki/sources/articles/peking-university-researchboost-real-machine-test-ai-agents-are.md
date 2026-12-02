---
type: Source
title: "北京大学 ResearchBoost 实测：AI Agent 正在填平 CUDA 生态护城河"
title_en: "Peking University ResearchBoost Real-Machine Test: AI Agents Are Closing the CUDA Moat"
description: "北京大学团队开源项目 ResearchBoost 真机对比显示，编程 Agent 可将代码迁移至华为昇腾 910C 并大幅提速，削弱 CUDA 生态壁垒。"
description_en: "Peking University's open-source ResearchBoost real-machine comparison shows programming agents can port code to Huawei Ascend 910C and deliver large speedups, eroding the CUDA ecosystem moat."
resource: https://x.com/0xLogicrw/status/2127718694583492989
tags: [agents, ai-coding, cuda, ascend, open-source]
sources:
  - id: pku-researchboost-ai-agent-cuda-moat
    resource: https://x.com/0xLogicrw/status/2127718694583492989
    title: "Peking University ResearchBoost Real-Machine Test: AI Agents Are Closing the CUDA Moat"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:22:26+08:00
---

# 北京大学 ResearchBoost 实测：AI Agent 正在填平 CUDA 生态护城河

*Peking University ResearchBoost Real-Machine Test: AI Agents Are Closing the CUDA Moat*

帖文称，北京大学团队开源项目 ResearchBoost 给出华为昇腾 910C 与英伟达 H200 的真机对比，Gemini 4 Neon 将 910C 性能提升至自身上限的 92.6%，接近 H200 的 93.7%，并称 AI Agent 正在填平 CUDA 生态护城河。[^pku-researchboost-ai-agent-cuda-moat]

The post claims Peking University's open-source ResearchBoost project provides real-machine comparison between Huawei Ascend 910C and NVIDIA H200, with Gemini 4 Neon lifting 910C to 92.6% of its own ceiling, close to H200's 93.7%, and states AI agents are closing NVIDIA's CUDA moat.[^pku-researchboost-ai-agent-cuda-moat]

## 摘要 / Summary

- ResearchBoost 在昇腾 910C 和 H200 上对同一批任务做底层优化，剔除硬件规格差异后，Gemini 4 Neon 使 910C 达到自身性能上限 92.6%，H200 为 93.7%。[^pku-researchboost-ai-agent-cuda-moat]
- ResearchBoost performed underlying optimization on the same tasks on Ascend 910C and H200; excluding hardware spec differences, Gemini 4 Neon brought 910C to 92.6% of its own ceiling versus 93.7% on H200.[^pku-researchboost-ai-agent-cuda-moat]
- 团队称部分代码迁移到国产芯片后不报错却大幅降速，最慢环节曾变慢 1933 倍，AI 可自主排查减速 bug 并从零写昇腾底层代码。[^pku-researchboost-ai-agent-cuda-moat]
- The team says some code migrated to domestic chips runs without errors but slows dramatically, with the slowest link once 1933x slower; AI can autonomously debug slowdowns and write Ascend underlying code from scratch.[^pku-researchboost-ai-agent-cuda-moat]
- 六类任务在昇腾上跑出 2.18 倍到 203.5 倍加速；无现成支持的 3D 场景渲染任务，Gemini 4 Neon 从零写底层程序，单步提速 203.5 倍。[^pku-researchboost-ai-agent-cuda-moat]
- Six task types achieved 2.18x to 203.5x speedups on Ascend; for a 3D scene rendering task with no existing support, Gemini 4 Neon wrote underlying code from scratch, speeding up a single step 203.5x.[^pku-researchboost-ai-agent-cuda-moat]
- 针对 1767 亿参数大模型，Agent 离线写出 1021 行代码，补齐缺失模块并跑通 64K 长文本推理。[^pku-researchboost-ai-agent-cuda-moat]
- For a 176.7-billion-parameter model, the agent wrote 1021 lines of code offline, filled missing modules, and ran 64K long-text inference.[^pku-researchboost-ai-agent-cuda-moat]
- 开源模型 GLM-5.4 接入团队整理的 ascend-opt 技能包后，20 分钟完成昇腾底层程序编译，并通过 4 项 10 小时真机测试；LLaVA 微调中 910C 算力利用率提升至 59.25%，接近 H200 的 63.0%。[^pku-researchboost-ai-agent-cuda-moat]
- After accessing the team's ascend-opt skill pack, open-source model GLM-5.4 compiled Ascend underlying code in 20 minutes and passed four 10-hour real-machine tests; in LLaVA fine-tuning, 910C compute utilization rose to 59.25%, close to H200's 63.0%.[^pku-researchboost-ai-agent-cuda-moat]
- 团队已将全部优化代码、手写底层程序、13 份调试记录和 ascend-opt 技能包开源至 GitHub，供昇腾用户接入编程 Agent。[^pku-researchboost-ai-agent-cuda-moat]
- The team has open-sourced all optimization code, hand-written underlying programs, 13 debug records, and the ascend-opt skill pack on GitHub for Ascend users to connect programming agents.[^pku-researchboost-ai-agent-cuda-moat]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2127718694583492989)。 / Original: [link](https://x.com/0xLogicrw/status/2127718694583492989).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [面向 Agent 的编程语言 / Languages for agents](../../topics/languages-for-agents.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)

[^pku-researchboost-ai-agent-cuda-moat]: Peking University ResearchBoost Real-Machine Test: AI Agents Are Closing the CUDA Moat
