---
type: Source
title: "读懂 Harness 源码的 5 个极简开源库"
title_en: "5 Minimal Open-Source Libraries for Reading Agent Harness Source"
description: "帖文挑了 5 个把 Agent Harness 骨架拆到一两百行的开源库，帮新手绕开几十万行的大框架。"
description_en: "The post picks five open-source libraries that shrink the Agent Harness skeleton to a hundred-odd lines, helping newcomers skip the giant frameworks."
resource: https://x.com/xiaomovps/status/2127337455141753237
tags: [agents, harness, open-source, learning, minimalism]
sources:
  - id: minimal-harness-libs-5
    resource: https://x.com/xiaomovps/status/2127337455141753237
    title: "5 Minimal Open-Source Libraries for Reading Agent Harness Source"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:04:44+08:00
---

# 读懂 Harness 源码的 5 个极简开源库

*5 Minimal Open-Source Libraries for Reading Agent Harness Source*

帖文称，很多人想搞懂 Agent 底层怎么转，一上来就去啃几十万行的大框架，看半天目录就被劝退；其实大模型只管思考，外面的 Agent Harness 无非是一个死循环调工具、管上下文和卡权限，核心骨架拆开也就一两百行。为此作者挑了 5 个专门帮新手祛魅的开源项目，前两个自带完整中文教程和图解。[^minimal-harness-libs-5]

The post argues that people who want to understand how an agent actually runs tend to start with hundred-thousand-line frameworks and give up at the directory listing; in fact the model only thinks, while the surrounding Agent Harness is just a loop calling tools, managing context and gating permissions — a core skeleton of a hundred-odd lines. It therefore picks five open-source projects that demystify this for beginners, the first two shipping full Chinese tutorials and diagrams.[^minimal-harness-libs-5]

## 摘要 / Summary

- learn-claude-code 在 GitHub 上已冲到 8.1 万多 Star，自带中文文档，围绕一个 while 循环搭出类 Claude Code 的运行环境，把工具分发、权限拦截、Hooks、子 Agent、Skill 按需加载、上下文压缩和独立验收拆成 s01 到 s17 共 17 节递进小课，每节只加一个机制。[^minimal-harness-libs-5]
- learn-claude-code has passed 81,000 GitHub stars and ships Chinese docs; it builds a Claude Code-like runtime around a single while loop, splitting tool dispatch, permission interception, hooks, sub-agents, on-demand skill loading, context compaction and separate acceptance into 17 progressive lessons s01–s17, each adding one mechanism.[^minimal-harness-libs-5]
- learn-agent-architecture 约 1300 Star，自带简体中文教程和循环动图，把 Claude Code、Hermes Agent、mini-swe-agent 和国产 deepseek-harness 摆在一起拆了 24 层，每层代码放在独立目录，不配 API Key 也能跑离线测试。[^minimal-harness-libs-5]
- learn-agent-architecture, at roughly 1,300 stars, ships a Simplified Chinese tutorial and looping animations, dissecting Claude Code, Hermes Agent, mini-swe-agent and the Chinese deepseek-harness across 24 layers, with each layer in its own directory and offline tests that run without an API key.[^minimal-harness-libs-5]
- mini-swe-agent 由普林斯顿和斯坦福 SWE-bench 团队做出，已获 1 万多 Star，核心 Agent 类只有约 100 行 Python，全程只留一个 bash 工具和纯线性对话历史，每步用独立进程跑命令，在 SWE-bench Verified 上通过率超过 74%。[^minimal-harness-libs-5]
- mini-swe-agent, from the Princeton and Stanford SWE-bench team, has over 10,000 stars and a core Agent class of about 100 lines of Python; it keeps only one bash tool and a purely linear conversation history, runs each command in a separate process, and still clears over 74% on SWE-bench Verified.[^minimal-harness-libs-5]
- PocketFlow 有 1.1 万 Star，核心只有 100 行代码、不到 60KB，做到零第三方依赖并支持中文文档，仓库把 RAG、MCP、Agent Skills、后台心跳监控和评审循环都做成了入门食谱。[^minimal-harness-libs-5]
- PocketFlow has 11,000 stars with a core of just 100 lines and under 60KB, zero third-party dependencies and Chinese docs; the repo turns RAG, MCP, Agent Skills, background heartbeat monitoring and review loops into beginner recipes.[^minimal-harness-libs-5]
- mini-harness 是作者为教学写的实战库，约 1400 行 Python、只依赖 anthropic 和 mcp 两个包，在 Terminal-Bench 2.1 配 DeepSeek Flash 也能排进前四，塞进了服务端压缩、只追加不改历史的缓存保活、Jev 权限裁判和带独立审查员的 /goal 模式，但目前只支持 Anthropic 消息格式的接口。[^minimal-harness-libs-5]
- mini-harness is a teaching-oriented practical repo of about 1,400 lines of Python depending only on the anthropic and mcp packages; paired with DeepSeek Flash it still places in the top four on Terminal-Bench 2.1, and packs in server-side compaction, append-only cache keep-alive, a Jev permission judge and a /goal mode with a separate reviewer — though it currently only supports the Anthropic message format.[^minimal-harness-libs-5]
- 帖文建议纯新手只盯第一个 learn-claude-code、按顺序翻完前 8 节课，并提醒两个坑：认准根目录的 s01 到 s17、别点进 docs 里的旧版目录；mini-swe-agent 说的 100 行指核心类，算上沙盒环境和命令行完整仓库大约有 4000 行。[^minimal-harness-libs-5]
- The post advises pure beginners to stick to learn-claude-code and read the first eight lessons in order, and flags two pitfalls: use the root-level s01–s17 rather than the old directories under docs, and note that mini-swe-agent's 100 lines refers to the core class — the full repo with sandbox and CLI is around 4,000 lines.[^minimal-harness-libs-5]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2127337455141753237)。 / Original: [link](https://x.com/xiaomovps/status/2127337455141753237).
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)
- Topic: [精简核心与社区扩展 / Minimal core and community extensions](../../topics/minimal-core-community-extensions.md)
- Topic: [先复用再编写 / Reuse before write](../../topics/reuse-before-write.md)

[^minimal-harness-libs-5]: 5 Minimal Open-Source Libraries for Reading Agent Harness Source
