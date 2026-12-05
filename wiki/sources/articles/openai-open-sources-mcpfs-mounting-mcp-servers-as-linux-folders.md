---
type: Source
title: "OpenAI 开源 mcpfs，将 MCP 服务器挂载为 Linux 文件夹"
title_en: "OpenAI open-sources mcpfs, mounting MCP servers as Linux folders"
description: "OpenAI 开源的 mcpfs 可将任意 MCP 服务器挂载为 Linux 目录，让 Agent 通过 shell 命令调用工具、读取资源，以降低上下文 Token 开销。"
description_en: "OpenAI's open-source mcpfs mounts any MCP server as a Linux directory, letting agents invoke tools and read resources via shell commands to reduce context token overhead."
resource: https://x.com/0xLogicrw/status/2129139437364039919
tags: [openai, mcp, mcpfs, agents, linux, token-efficiency, context-engineering]
sources:
  - id: openai-mcpfs
    resource: https://x.com/0xLogicrw/status/2129139437364039919
    title: "OpenAI open-sources mcpfs, mounting MCP servers as Linux folders"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T20:07:19+08:00
---

# OpenAI 开源 mcpfs，将 MCP 服务器挂载为 Linux 文件夹

*OpenAI open-sources mcpfs, mounting MCP servers as Linux folders*

「帖文称」OpenAI 开源了实验项目 mcpfs，能把任意 MCP 服务器挂成 Linux 里的一个文件夹，工具变成命令、资源变成文件、Skills 变成目录，Agent 可用 ls、cat 和管道像普通命令一样调用工具，且中间结果不必经过模型。该项目试图将 Code Mode 的上下文压缩思路下沉到操作系统层，避免把所有工具说明一次性塞进上下文，同时让账号令牌留在机器外面；但目前仅支持 Linux，且 README 标注为开发者演示，不适合生产环境。[^openai-mcpfs]

The post says OpenAI has open-sourced the experimental project mcpfs, which mounts any MCP server as a folder in Linux, turning tools into commands, resources into files, and Skills into directories. Agents can use ls, cat, and pipes to invoke tools like ordinary commands, with intermediate results bypassing the model. The project attempts to bring Code Mode's context-compression idea down to the operating system layer, avoiding stuffing all tool descriptions into context upfront while keeping account tokens outside the machine; however, it currently supports only Linux and is marked as a developer demo not suited for production.[^openai-mcpfs]

## 摘要 / Summary

- mcpfs 将 MCP 服务器挂载为 Linux 文件夹，工具变成可执行命令，资源变成文件，Skills 变成目录。[^openai-mcpfs]
- mcpfs mounts MCP servers as Linux folders, turning tools into executable commands, resources into files, and Skills into directories.[^openai-mcpfs]
- Agent 可用 ls 查看能力、cat 读说明，并用管道将一条命令输出交给下一条，中间结果不必经过模型。[^openai-mcpfs]
- Agents can use ls to view capabilities, cat to read descriptions, and pipe one command's output to another, with intermediate results not needing to pass through the model.[^openai-mcpfs]
- 传统 MCP 需把所有工具说明和参数格式一次塞进上下文，Token 开销大；Code Mode 曾将上下文从 15 万 Token 压到约 2000，但需在各 Agent 框架内从头实现。[^openai-mcpfs]
- Traditional MCP requires stuffing all tool descriptions and parameter formats into context upfront, incurring large token costs; Code Mode once reduced context from 150k tokens to about 2,000, but had to be implemented from scratch within each agent framework.[^openai-mcpfs]
- mcpfs 将机制下沉到操作系统，MCP 协议原样不动，现有服务器可直接挂载，Agent 无需接 MCP 客户端，会敲命令即可使用。[^openai-mcpfs]
- mcpfs sinks the mechanism to the operating system, leaving the MCP protocol unchanged, allowing existing servers to be mounted directly; agents need no MCP client and can use it if they know shell commands.[^openai-mcpfs]
- 项目目前只支持 Linux，README 写明是开发者演示，不适合生产环境；挂载时需一次拉完所有工具目录，慢服务器会拖住全部。[^openai-mcpfs]
- The project currently supports only Linux, and the README states it is a developer demo not suitable for production; mounting requires pulling all tool directories at once, so a slow server can drag down everything.[^openai-mcpfs]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2129139437364039919)。 / Original: [link](https://x.com/0xLogicrw/status/2129139437364039919).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [代码重于规格 / Code over the spec](../../topics/code-over-spec.md)
- Topic: [项目指令与 Token 效率 / Project instructions and token efficiency](../../topics/agents-md-token-efficiency.md)

[^openai-mcpfs]: OpenAI open-sources mcpfs, mounting MCP servers as Linux folders
