---
type: Source
title: "千问 4 开源当天：24GB L4 接入 Pi Agent 实测"
title_en: "Qwen4 open-source day: testing on a 24GB L4 via Pi Agent"
description: "帖文称作者在 Qwen4 开源当天，用 24GB 显存的 L4、Unsloth 量化与 llama.cpp 接入 Pi Agent 实测速度与踩坑。"
description_en: "The post says the author tested Qwen4 on a 24GB L4 with Unsloth quantization, llama.cpp, and Pi Agent on open-source day."
resource: https://x.com/xiaomovps/status/2128702587050586462
tags: [qwen4, llama-cpp, local-inference, pi-agent, quantization, gpu]
sources:
  - id: qwen4-open-source-l4-pi-agent-test
    resource: https://x.com/xiaomovps/status/2128702587050586462
    title: "Qwen4 open-source day: testing on a 24GB L4 via Pi Agent"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:04:02+08:00
---

# 千问 4 开源当天：24GB L4 接入 Pi Agent 实测

*Qwen4 open-source day: testing on a 24GB L4 via Pi Agent*

帖文称 Qwen4-35B-A3B 开源当天，作者将 24GB 显存的 NVIDIA L4 通过官方预编译 llama.cpp 与 Unsloth 量化权重接入 Pi Agent，实测了显存占用、生成速度、长代码输出以及思考模式和接口参数方面的坑。[^qwen4-open-source-l4-pi-agent-test]

The post says that on the day Qwen4-35B-A3B was released, the author connected a 24GB NVIDIA L4 to Pi Agent using prebuilt llama.cpp and Unsloth quantization, testing VRAM use, speed, long-code generation, and pitfalls around reasoning mode and API parameters.[^qwen4-open-source-l4-pi-agent-test]

## 摘要 / Summary

- 帖文称 Qwen4-35B-A3B 开源后，Unsloth 放出 Dynamic GGUF 与 Mac MLX 量化，并把 20.5B 的 Engram 查找表拆成单独文件按需读取，使 18GB 内存的普通电脑也能运行。[^qwen4-open-source-l4-pi-agent-test]
- The post says that after Qwen4-35B-A3B became open-weight, Unsloth released Dynamic GGUF and Mac MLX quantizations, splitting the 20.5B Engram lookup table into separate on-demand files so ordinary 18GB-memory computers can run it.[^qwen4-open-source-l4-pi-agent-test]
- 作者在 24GB 显存的 NVIDIA L4 上使用 4-bit UD-IQ4_XS、满血 BF16 视觉模块、32K 上下文和 MTP 投机解码头，显存占用为 21.3GB，系统内存常驻 2.4GB。[^qwen4-open-source-l4-pi-agent-test]
- On a 24GB NVIDIA L4, the author used 4-bit UD-IQ4_XS with the full BF16 vision module, 32K context, and MTP speculative decoding, using 21.3GB of VRAM and 2.4GB of resident system RAM.[^qwen4-open-source-l4-pi-agent-test]
- 同题实测中，关闭 MTP 时中文问答为 50.9 tok/s、Python 代码为 55.5 tok/s；开启 MTP 后分别提升到 55.4 tok/s 和 67.3 到 67.7 tok/s，代码提速约 22%。[^qwen4-open-source-l4-pi-agent-test]
- In matched tests, disabling MTP produced 50.9 tok/s for Chinese Q&A and 55.5 tok/s for Python code; enabling MTP raised them to 55.4 tok/s and 67.3 to 67.7 tok/s, about 22% faster for code.[^qwen4-open-source-l4-pi-agent-test]
- 接入 Pi Agent 连续生成 8,000 多 token 的长 SVG 时，平均速度为 60.2 tok/s、峰值为 72.4 tok/s，草稿接受率为 60%，8.6K 长系统提示词预处理速度达到 1,927 tok/s。[^qwen4-open-source-l4-pi-agent-test]
- When connected to Pi Agent to generate an SVG of over 8,000 tokens, the run averaged 60.2 tok/s, peaked at 72.4 tok/s, had a 60% draft acceptance rate, and preprocessed an 8.6K system prompt at 1,927 tok/s.[^qwen4-open-source-l4-pi-agent-test]
- 文章记录三个坑：high 深度思考容易撞上 16K 输出上限而被截断，切到 low 思考模式更稳；关闭思考应在请求体顶层传 reasoning_effort 为 none，否则 Jinja 模板可能报 500；Mac 用户若要使用多模态或 MTP，直接装 Unsloth Desktop 拉 GGUF 比盲选纯文本 MLX 4-bit 更省心。[^qwen4-open-source-l4-pi-agent-test]
- The post records three pitfalls: high reasoning can hit the 16K output limit and get truncated, while low mode passed more reliably; disabling thinking requires top-level reasoning_effort=none in the request body or the Jinja template may return 500; Mac users wanting multimodal or MTP are better served by installing Unsloth Desktop and pulling GGUF rather than blindly choosing text-only MLX 4-bit.[^qwen4-open-source-l4-pi-agent-test]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2128702587050586462)。 / Original: [link](https://x.com/xiaomovps/status/2128702587050586462).
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)

[^qwen4-open-source-l4-pi-agent-test]: Qwen4 open-source day: testing on a 24GB L4 via Pi Agent
