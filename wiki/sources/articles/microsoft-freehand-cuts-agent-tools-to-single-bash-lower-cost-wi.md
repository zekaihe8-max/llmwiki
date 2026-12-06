---
type: Source
title: "微软 Freehand 将 Agent 工具砍至单一 bash，强模型下成本更低"
title_en: "Microsoft Freehand Cuts Agent Tools to Single Bash, Lower Cost with Strong Models"
description: "微软研究院开源 Freehand，仅保留 bash 工具，在强模型基准上得分更高且成本更低，但弱模型表现不佳且缺乏沙箱。"
description_en: "Microsoft Research open-sources Freehand, keeping only the bash tool; it scores higher and costs less with strong models on benchmarks, but underperforms with weak models and lacks sandboxing."
resource: https://x.com/xiaomovps/status/2129497321691877733
tags: [microsoft, freehand, agent-harness, bash, coding-agent]
sources:
  - id: freehand-single-bash-agent
    resource: https://x.com/xiaomovps/status/2129497321691877733
    title: "Microsoft Freehand Cuts Agent Tools to Single Bash, Lower Cost with Strong Models"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:08:00+08:00
---

# 微软 Freehand 将 Agent 工具砍至单一 bash，强模型下成本更低

*Microsoft Freehand Cuts Agent Tools to Single Bash, Lower Cost with Strong Models*

「帖文称」微软研究院开源的 Agent Harness 项目 Freehand 将 Agent 工具砍到只剩一个 bash，提示词压缩至约 200 词，并在 GPT-6-astra、Claude Opus 5.5、Gemini 4 Carbon 等顶模基准上实现 11 组全胜，均分高出 5.1 个百分点、成本降低 49%；与 Pi 对比则为 10 组全赢、成本再省 28.2%、耗时短 13.2%。不过在 GPT-6 Sol、Claude Sonnet 5.5、DeepSeek V4.1 Flash 等中低档模型上跑 Terminal-Bench 4 时，官方 Harness 反而领先 5 到 7 分。Freehand 目前为 Alpha 阶段，无沙箱也不弹确认，直接以本机权限运行命令，暂仅支持 macOS、Linux 和 WSL2。[^freehand-single-bash-agent]

The post claims Microsoft Research's open-source Agent Harness project Freehand cuts Agent tools down to a single bash, compresses the prompt to about 200 words, and achieves 11 wins out of 11 on top-model benchmarks such as GPT-6-astra, Claude Opus 5.5, and Gemini 4 Carbon, with average scores 5.1 percentage points higher and costs 49% lower; versus Pi it won 10 out of 10, saving 28.2% in cost and 13.2% in time. However, on Terminal-Bench 4 with mid-to-low tier models like GPT-6 Sol, Claude Sonnet 5.5, and DeepSeek V4.1 Flash, official Harnesses led by 5 to 7 points. Freehand is currently in Alpha, has no sandbox or confirmation dialog, runs commands with local machine permissions, and supports only macOS, Linux, and WSL2.[^freehand-single-bash-agent]

## 摘要 / Summary

- Freehand 仅保留 1 个 bash 工具，提示词约 200 词（0.35K tokens），不规定读改流程，超时由模型自行定义。[^freehand-single-bash-agent]
- Freehand keeps only one bash tool, with a prompt of about 200 words (0.35K tokens), prescribing no read/edit workflow and letting the model define command timeouts itself.[^freehand-single-bash-agent]
- 对话历史以可编辑的 transcript.json 暴露，模型可自行删除旧记录、查看截图、清理输出，默认关闭自动压缩。[^freehand-single-bash-agent]
- Conversation history is exposed as an editable transcript.json, allowing the model to delete old records, view screenshots, and clear output; automatic compression is disabled by default.[^freehand-single-bash-agent]
- 每轮末尾附带实时账单状态栏，显示轮次、上下文占用、缓存、开销和耗时。[^freehand-single-bash-agent]
- Each round ends with a real-time billing status bar showing round number, context usage, cache, overhead, and duration.[^freehand-single-bash-agent]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129497321691877733)。 / Original: [link](https://x.com/xiaomovps/status/2129497321691877733).
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)

[^freehand-single-bash-agent]: Microsoft Freehand Cuts Agent Tools to Single Bash, Lower Cost with Strong Models
