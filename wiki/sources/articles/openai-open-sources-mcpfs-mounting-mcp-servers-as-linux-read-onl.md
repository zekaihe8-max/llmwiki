---
type: Source
title: "OpenAI 开源 mcpfs，将 MCP 服务器挂载为 Linux 只读文件夹"
title_en: "OpenAI open-sources mcpfs, mounting MCP servers as Linux read-only folders"
description: "OpenAI 的 Rust 开源项目 mcpfs 可将 HTTP 或本地 stdio MCP 服务器挂载为 Linux 只读文件夹，让 Agent 通过命令行直接调用工具与资源。"
description_en: "OpenAI's Rust open-source project mcpfs mounts HTTP or local stdio MCP servers as Linux read-only folders, letting Agents call tools and resources directly via the command line."
resource: https://x.com/xiaomovps/status/2129960876555784648
tags: [openai, mcp, linux, agents, filesystem]
sources:
  - id: openai-mcpfs
    resource: https://x.com/xiaomovps/status/2129960876555784648
    title: "OpenAI open-sources mcpfs, mounting MCP servers as Linux read-only folders"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-08T08:25:19+08:00
---

# OpenAI 开源 mcpfs，将 MCP 服务器挂载为 Linux 只读文件夹

*OpenAI open-sources mcpfs, mounting MCP servers as Linux read-only folders*

「帖文称」OpenAI 12 月初在 GitHub 悄悄发布了 Rust 开源项目 mcpfs（Apache-2.0，已超 2,800 Star），能把任意 HTTP 或本地 stdio 的 MCP 服务器直接挂成 Linux 里的只读文件夹，Agent 可用 ls、--help 和管道 JSON 等普通命令行操作调用工具、资源与技能，并支持经 QEMU virtio-fs 在沙盒中通过 Linux 内核 ioctl 跨边界调用，凭据留在宿主机；但官方标明这只是开发者 Demo，仅限 Linux，单次调用 5 秒超时，不支持交互式 OAuth，仅建议挂完全信任的 MCP 尝鲜。[^openai-mcpfs]

The post says OpenAI quietly released the Rust open-source project mcpfs (Apache-2.0, over 2,800 stars) on GitHub in early December, allowing any HTTP or local stdio MCP server to be mounted as a read-only folder in Linux, where Agents can use ordinary command-line operations such as ls, --help, and piped JSON to invoke tools, resources, and skills, and supports cross-boundary calls through Linux kernel ioctl inside QEMU sandboxes via virtio-fs while credentials remain on the host; however, the official project is labeled a developer demo, Linux-only, with a 5-second per-call timeout, no interactive OAuth support, and is recommended only for mounting fully trusted MCP servers for experimentation.[^openai-mcpfs]

## 摘要 / Summary

- OpenAI 12 月初在 GitHub 发布 Rust 开源项目 mcpfs，采用 Apache-2.0 协议，已获 2,800 多个 Star。[^openai-mcpfs]
- OpenAI released the Rust open-source project mcpfs on GitHub in early December under Apache-2.0, gaining over 2,800 stars.[^openai-mcpfs]
- mcpfs 可将 HTTP 或本地 stdio MCP 服务器挂载为 Linux 只读文件夹，Agent 无需堆工具定义，可用普通命令行调用。[^openai-mcpfs]
- mcpfs mounts HTTP or local stdio MCP servers as read-only Linux folders, so Agents can invoke them via ordinary command lines without piling up tool definitions.[^openai-mcpfs]
- 挂载后目录自动分 tools/、resources/、skills/，根目录提供本地 search，可用 ls 查看、--help 查用法、传命名参数或管道 JSON 调用。[^openai-mcpfs]
- After mounting, directories are automatically split into tools/, resources/, and skills/, with a local search at root; users can list with ls, check usage with --help, and invoke with named parameters or piped JSON.[^openai-mcpfs]
- 支持放进 QEMU 虚拟机经 virtio-fs 共享，API 凭据留在宿主机，沙盒 Agent 通过 Linux 内核 ioctl 跨边界调用。[^openai-mcpfs]
- Supports sharing into QEMU VMs via virtio-fs, keeping API credentials on the host while sandboxed Agents make cross-boundary calls through Linux kernel ioctl.[^openai-mcpfs]
- 官方标明仅为开发者 Demo，仅支持 Linux，单次调用 5 秒超时取消，不支持交互式 OAuth，只建议挂完全信任的 MCP。[^openai-mcpfs]
- The official project is marked as a developer demo only, supports Linux only, cancels calls after a 5-second timeout, does not support interactive OAuth, and is recommended only for fully trusted MCP servers.[^openai-mcpfs]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129960876555784648)。 / Original: [link](https://x.com/xiaomovps/status/2129960876555784648).
- Topic: [跨 Agent 统一资源库 / Unified cross-agent resource library](../../topics/unified-agent-resource-library.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [面向 Agent 的联网搜索重做 / Agent-native web search rebuild](../../topics/agent-native-web-search.md)
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)

[^openai-mcpfs]: OpenAI open-sources mcpfs, mounting MCP servers as Linux read-only folders
