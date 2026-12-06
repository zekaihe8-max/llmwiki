---
type: Source
title: "用 Antigravity 与 Colab A100 不碰本地显卡制作 80 秒 2K《龙珠 Z》片段"
title_en: "Making an 80-Second 2K Dragon Ball Z Clip with Antigravity and Colab A100 Without Local GPU"
description: "帖文称作者用 Google Antigravity 多 Agent 与云端 Colab A100 完成 80 秒 2K 日语配音和中英字幕的《龙珠 Z》短片，全程不依赖本地显卡。"
description_en: "The post says the creator used Google Antigravity multi-agent workflows and a cloud Colab A100 to produce an 80-second 2K Japanese-dubbed Dragon Ball Z clip with bilingual subtitles without relying on a local GPU."
resource: https://x.com/servasyy_ai/status/2129421049070813317
tags: [antigravity, colab, a100, multi-agent, video-generation, super-resolution]
sources:
  - id: antigravity-colab-a100-dragon-ball-z-2k
    resource: https://x.com/servasyy_ai/status/2129421049070813317
    title: "Making an 80-Second 2K Dragon Ball Z Clip with Antigravity and Colab A100 Without Local GPU"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:06:44+08:00
---

# 用 Antigravity 与 Colab A100 不碰本地显卡制作 80 秒 2K《龙珠 Z》片段

*Making an 80-Second 2K Dragon Ball Z Clip with Antigravity and Colab A100 Without Local GPU*

帖文称，作者用 Google Antigravity 多 Agent 并行筹备，并借助 colab-cli 抢到的 Colab A100-40GB 原地复用，完成从剧本、人物场景图、连续出片到同卡超分和中英双语字幕的 80 秒 2K《龙珠 Z·那美克星篇：悟空 vs 弗利萨》短片，全程不碰本地显卡。[^antigravity-colab-a100-dragon-ball-z-2k]

The post says the creator used Google Antigravity multi-agent preparation and a reused Colab A100-40GB to produce an 80-second 2K Dragon Ball Z clip, from scripts and character/scene images to continuous video generation, same-GPU super-resolution, and bilingual subtitles, without using a local GPU.[^antigravity-colab-a100-dragon-ball-z-2k]

## 摘要 / Summary

- 帖文称，作者用 colab-cli 抢到一台 A100-40GB 后，先花 10 分钟跑完上一条 15 秒 4K 视频超分，完事不关机并原地复用这台 A100，靠 Colab 的 270 MiB/s 千兆网在 3 分多钟拉齐 52GB 全套模型和 LoRA。[^antigravity-colab-a100-dragon-ball-z-2k]
- The post says that after using colab-cli to obtain an A100-40GB, the author spent ten minutes finishing a previous 15-second 4K super-resolution task, then kept the machine running and reused the same A100, pulling 52GB of models and LoRAs over Colab's 270 MiB/s gigabit network in a little over three minutes.[^antigravity-colab-a100-dragon-ball-z-2k]
- 帖文称，Antigravity 多 Agent 并行筹备：1 个子 Agent 按开源武打 Skill h3-fight 写出 8 段剧本，并通过 0 报错检查与防重复门禁；另 2 个子 Agent 同步画出 10 张 16:9 定妆人物和那美克星三阶段场景图。[^antigravity-colab-a100-dragon-ball-z-2k]
- The post says that Antigravity multi-agent preparation ran in parallel: one sub-agent used the open-source fight skill h3-fight to write eight script segments with zero errors and pass deduplication checks, while two other sub-agents produced ten 16:9 character designs and three-stage Namek scene images.[^antigravity-colab-a100-dragon-ball-z-2k]
- 帖文称，A100 上运行 ComfyUI、MiniMax H3、Qwen3-VL 32B、4 组 LoRA、SelfLift 3D 潜空间放大和 H3SigmaRefiner，8 段自动以上一段末帧续接，涵盖界王拳、元气弹、克林陨落、初变超一和终结波，零翻边零返工。[^antigravity-colab-a100-dragon-ball-z-2k]
- The post says the A100 ran ComfyUI, MiniMax H3, Qwen3-VL 32B, four LoRA sets, SelfLift 3D latent-space amplification, and H3SigmaRefiner, with eight segments automatically continuing from the previous segment's last frame, covering Kaioken, Spirit Bomb, Krillin's death, the first Super Saiyan transformation, and the final wave, with zero flips and zero rework.[^antigravity-colab-a100-dragon-ball-z-2k]
- 帖文称，拼片后对齐日语原声时间戳并烧制中英双语字幕，随后在同一台 A100 上用 FlashVSR+ 和 Triton 稀疏注意力把视频拉到 2K。[^antigravity-colab-a100-dragon-ball-z-2k]
- The post says that after concatenation, the Japanese audio timestamps were aligned and Chinese-English subtitles were burned in, then the same A100 was used with FlashVSR+ and Triton sparse attention to upscale the video to 2K.[^antigravity-colab-a100-dragon-ball-z-2k]
- 帖文称，整部 80 秒 2K 短片从部署到超分完成约需 1 小时 40 分钟，在单台 9.59 CU/hr 的 A100 上消耗约 16 至 18 个 Colab 积分，本地零显卡压力。[^antigravity-colab-a100-dragon-ball-z-2k]
- The post says the entire 80-second 2K clip took about one hour and forty minutes from deployment to completed super-resolution, consuming about 16 to 18 Colab credits on a single A100 billed at 9.59 CU/hr, with zero local GPU pressure.[^antigravity-colab-a100-dragon-ball-z-2k]

## 相关 / Related

- 原文：[链接](https://x.com/servasyy_ai/status/2129421049070813317)。 / Original: [link](https://x.com/servasyy_ai/status/2129421049070813317).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [个人 Agent 云环境的备份、隔离与定时检查 / Personal-agent cloud env: backup, isolation, and schedule checks](../../topics/personal-agent-cloud-env-pitfalls.md)
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)

[^antigravity-colab-a100-dragon-ball-z-2k]: Making an 80-Second 2K Dragon Ball Z Clip with Antigravity and Colab A100 Without Local GPU
