[/0xLogicrw](/0xLogicrw)
[思维怪怪](/0xLogicrw)
[@0xLogicrw](/0xLogicrw)

Show translation
面壁智能开源端侧智能体模型 MiniCPM5-15B-A2.5B，采用稀疏混合专家（MoE）架构，总参数 15B、单次推理仅激活 2.5B，支持 524K 上下文。

Artificial Analysis 独立评测显示，它在最新 Intelligence Index v5.0.2 中得 11 分，排 20B 以下模型第一，高于 30B 规模的 Meta Muse Glimmer（6 分）和 Google Gemma 4 31B（4 分）。

在面壁对 10 款 9B 到 35B 开源模型的 36 项综合自测里，它以 64.4 的均分居首，超过总参数两倍多的 Qwen3.6-35B-A3B（59.9）和 Qwen3.6-27B（63.0），代码智能体 SWE-Bench Pro Verified（52.2）和数学证明 IMO-ProofBench（64.1）均为这批对比模型最高。

2026 年全国中学生数学奥林匹克（CMO 2026）决赛中，它拿到 123 分（满分 126 分），按学生标准获官方金牌认定。2026 年国际数学奥林匹克（IMO 2026）面壁自测里，它在未接触赛题的情况下又得 32 分，超过 29 分金牌线，成为首个达到 IMO 金牌水准的端侧模型。面对这类证明题，模型在推理阶段运行「生成、验证、优化」闭环，靠多轮自检修错拉高上限。

15B 模型的 4-bit 量化版仍有 8.49 GB，常规手机装不下全量参数，频繁从闪存读取权重容易卡顿。面壁把专家预取写进训练阶段，提前预判下一步要调用的专家并预加载，预测准确率平均提高约 11 个百分点。iPhone 18 Pro Max 实测内存不限时达 52 tokens/s，压到约 3 GB 内存占用仍能跑到 30 tokens/s。

模型权重已按 Apache 2.0 协议在 Hugging Face 和魔搭社区开放，支持 llama.cpp、Ollama 等本地部署，可直接接入 Claude Code、Codex、OpenCode 在个人设备上处理代码与文档。
[/OpenBMB/status/2128481966773452987](/OpenBMB/status/2128481966773452987)[/OpenBMB](/OpenBMB)[OpenBMB](/OpenBMB)
[@OpenBMB](/OpenBMB)

[22h](/OpenBMB/status/2128481966773452987)

📢 Meet MiniCPM5-15B-A2.5B, an open-source foundation model for on-device agents.

With 15B total parameters and just 2.5B active parameters, it brings strong reasoning and agent capabilities to devices with limited memory and compute.

Highlights:
🧠Capability Density: Ranked #1

00:00

[View media](/OpenBMB/status/2128481966773452987/photo/2)

[View media](/OpenBMB/status/2128481966773452987/photo/3)

[View media](/OpenBMB/status/2128481966773452987/photo/4)

[View media](/OpenBMB/status/2128481966773452987/photo/5)
