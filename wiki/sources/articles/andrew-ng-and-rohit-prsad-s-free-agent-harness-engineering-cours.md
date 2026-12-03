---
type: Source
title: "吴恩达与 Rohit Prsad 的 Agent Harness Engineering 免费课程"
title_en: "Andrew Ng and Rohit Prsad's Free Agent Harness Engineering Course"
description: "帖文称 DeepLearning AI 上线免费短课，用 coding agent 与 OpenWorker Harness SDK 构建带护栏和记忆的文件整理 Agent。"
description_en: "The post highlights a free DeepLearning AI course where a coding agent and OpenWorker Harness SDK are used to build a file-organizing agent with guardrails and memory."
resource: https://x.com/shao__meng/status/2128398670156673493
tags: [agent-harness, course, agents, guardrails, memory, deeplearning-ai]
sources:
  - id: agent-harness-engineering-course
    resource: https://x.com/shao__meng/status/2128398670156673493
    title: "Andrew Ng and Rohit Prsad's Free Agent Harness Engineering Course"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T20:09:58+08:00
---

# 吴恩达与 Rohit Prsad 的 Agent Harness Engineering 免费课程

*Andrew Ng and Rohit Prsad's Free Agent Harness Engineering Course*

帖文称，DeepLearning AI 上线了由吴恩达与 Rohit Prsad 联合讲授的免费初级短课「Agent Harness Engineering」，时长 1 小时 3 分钟。课程把 Agent Harness 定义为包在 LLM 外的程序层，通过反复调用模型来决定调用工具、执行动作或向用户发消息，并用 OpenWorker Harness SDK 演示带护栏和记忆的文件整理 Agent。[^agent-harness-engineering-course]

The post says DeepLearning AI has launched a free beginner short course, Agent Harness Engineering, taught by Andrew Ng and Rohit Prsad and lasting 1 hour and 3 minutes. It defines an agent harness as the code layer around an LLM that repeatedly calls the model so it can decide whether to call tools, take actions, or message the user, and uses OpenWorker Harness SDK to build a file-organizing agent with guardrails and memory.[^agent-harness-engineering-course]

## 摘要 / Summary

- 课程由 DeepLearning AI 上线，吴恩达与共同打造开源 OpenWorker Harness SDK 的 Rohit Prsad 联合授课，面向初级开发者。[^agent-harness-engineering-course]
- The course is offered by DeepLearning AI, co-taught by Andrew Ng and Rohit Prsad, who co-created the open-source OpenWorker Harness SDK, for beginner developers.[^agent-harness-engineering-course]
- 帖文将 Agent Harness 描述为包在 LLM 外的代码层：程序反复调用模型，模型决定调用工具、执行动作还是向用户发消息；切换 Agent 主要改指令和工具。[^agent-harness-engineering-course]
- The post describes an agent harness as a code layer wrapped around an LLM: the program repeatedly calls the model, and the model decides whether to call a tool, take an action, or message the user; switching agents mainly changes instructions and tools.[^agent-harness-engineering-course]
- 课程用 coding agent 和 OpenWorker Harness SDK 贯穿案例：把杂乱的 Downloads 文件夹整理进子目录，先搭出可运行版本，再补护栏、记忆和完整实现。[^agent-harness-engineering-course]
- The course uses a coding agent and OpenWorker Harness SDK for a continuous case: organizing a messy Downloads folder into subdirectories, starting with a runnable version and then adding guardrails, memory, and the complete implementation.[^agent-harness-engineering-course]
- 安全模块会演示拦截敏感文件读取、在内容进入 LLM 前脱敏 API key，以及在移动机密文件前征求用户批准；记忆模块会一次询问整理偏好并在后续复用。[^agent-harness-engineering-course]
- The safety module demonstrates blocking sensitive file reads, redacting API keys before content enters the LLM, and asking the user for approval before moving confidential files; the memory module asks for an organization preference once and reuses it in later runs.[^agent-harness-engineering-course]
- 课程包含 5 段视频、1 个代码实验和 1 项需 Pro 的计分测验；Practice Build 被官方称为新型交互实验，会安装 OpenWorker Skill，通过提示词让 coding agent 搭建整理器，不必手写代码。[^agent-harness-engineering-course]
- The course includes 5 videos, 1 code lab, and 1 Pro-gated scored quiz; Practice Build is described as a new type of interactive lab, installs OpenWorker Skill, and uses prompts to have the coding agent build the organizer without hand-written code.[^agent-harness-engineering-course]
- 帖文称这套 SDK 原本为改进 OpenWorker Desktop 而做，后来泛化并以 MIT 协议开源，不绑定特定模型厂商。[^agent-harness-engineering-course]
- The post says the SDK was originally built to improve OpenWorker Desktop, later generalized and released under MIT, and is not tied to a specific model vendor.[^agent-harness-engineering-course]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2128398670156673493)。 / Original: [link](https://x.com/shao__meng/status/2128398670156673493).
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [发模型前本地脱敏 / Local desensitization before sending to models](../../topics/local-desensitization-before-models.md)

[^agent-harness-engineering-course]: Andrew Ng and Rohit Prsad's Free Agent Harness Engineering Course
