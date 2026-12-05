---
type: Source
title: "ARTEX 维护版开源发布：多智能体安全检查工具加强沙箱与网络隔离"
title_en: "Maintained ARTEX Open-Source Release: Multi-Agent Security Tool Hardens Sandbox and Network Isolation"
description: "帖文称经网安专业人士维护的 ARTEX 开源版本加入非 root 沙箱、独立容器与 TUN/gVisor 网关，支持一键 Docker 部署并用于自身安全检查。"
description_en: "The post says a maintained open-source ARTEX version by a cybersecurity professional adds non-root sandboxes, independent containers, and a TUN/gVisor gateway, with one-click Docker deployment for self security checks."
resource: https://x.com/wquguru/status/2129052547910615126
tags: [artex, multi-agent, cybersecurity, sandbox, open-source]
sources:
  - id: artex-maintained-version
    resource: https://x.com/wquguru/status/2129052547910615126
    title: "Maintained ARTEX Open-Source Release: Multi-Agent Security Tool Hardens Sandbox and Network Isolation"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T19:53:45+08:00
---

# ARTEX 维护版开源发布：多智能体安全检查工具加强沙箱与网络隔离

*Maintained ARTEX Open-Source Release: Multi-Agent Security Tool Hardens Sandbox and Network Isolation*

帖文称，原 ARTEX 仓库 10 月删库后，网上流传的 FORK 版本几乎全是裸奔状态，且存在很多漏洞；目前最推荐的开源版本由 @RuoJi6c 维护，帖文称其为值得信赖的网安专业人士，并最近加了防反杀机制。该版本让控制面只管调度多智能体，实际干活全扔进任务级非 root 沙箱，每个会话独立容器、限死资源、禁掉容器间通信，任务一停就直接销毁；网络侧多了一层透明代理网关，用 TUN 加 gVisor 接管沙箱的全部 TCP、DNS、UDP 和 ICMP 流量，把直接出网彻底堵死。模型方面支持 Claude、GPT、DeepSeek、GLM，脚本自带一键 Docker 部署，跑完直接进入本地 8787 端口的控制台，适合对自身目标进行安全检查；仓库指向 github.com/RuoJi6/ARTEX。帖文还引用纽约时报说法，称 FBI 和 CIA 被中国渗透、Agent ARTEX 入侵，并指出该工具诞生仅 4 个月、作者神秘。[^artex-maintained-version]

The post says that after the original ARTEX repository was deleted in October, circulating forks are mostly unmaintained and vulnerable; the currently recommended open-source version is maintained by @RuoJi6c, described by the post as a trusted cybersecurity professional, and recently added an anti-counter-kill mechanism. Its control panel only schedules multi-agents, while actual work runs in task-level non-root sandboxes with independent containers, resource limits, disabled inter-container communication, and destruction when a task stops. The network side adds a TUN/gVisor transparent proxy gateway intercepting all TCP, DNS, UDP, and ICMP traffic to block direct outbound connections. It supports Claude, GPT, DeepSeek, and GLM, ships one-click Docker deployment, and opens a local console on port 8787 for self security checks; the repository is github.com/RuoJi6/ARTEX. The post also cites a New York Times claim that the FBI and CIA were infiltrated by China and that Agent ARTEX was used in intrusion, noting the tool emerged only four months ago and its author is mysterious.[^artex-maintained-version]

## 摘要 / Summary

- 原仓库 10 月删库后，网上流传的 FORK 版本几乎全是裸奔状态，此外仓库本身也存在很多漏洞。[^artex-maintained-version]
- After the original repository was deleted in October, circulating forks are mostly unmaintained, and the repository itself has many vulnerabilities.[^artex-maintained-version]
- 最推荐的开源版本由 @RuoJi6c 维护，帖文称其为值得信赖的网安专业人士，最近还加了防反杀机制。[^artex-maintained-version]
- The most recommended open-source version is maintained by @RuoJi6c, described by the post as a trusted cybersecurity professional, and recently added an anti-counter-kill mechanism.[^artex-maintained-version]
- 控制面只管调度多智能体，实际干活全扔进任务级非 root 沙箱；每个会话独立容器，限死资源、禁掉容器间通信，任务一停就直接销毁。[^artex-maintained-version]
- The control panel only schedules multi-agents; actual work runs in task-level non-root sandboxes with independent containers, resource limits, disabled inter-container communication, and destruction when a task stops.[^artex-maintained-version]
- 网络侧多了一层透明代理网关，用 TUN 加 gVisor 接管沙箱的全部 TCP、DNS、UDP 和 ICMP 流量，把直接出网彻底堵死，防止异常外连。[^artex-maintained-version]
- The network side adds a TUN/gVisor transparent proxy gateway that intercepts all sandbox TCP, DNS, UDP, and ICMP traffic and blocks direct outbound connections.[^artex-maintained-version]
- 模型支持 Claude、GPT、DeepSeek、GLM，脚本自带一键 Docker 部署，跑完直接进本地 8787 端口的控制台；仓库为 github.com/RuoJi6/ARTEX。[^artex-maintained-version]
- Models including Claude, GPT, DeepSeek, and GLM are supported; the script includes one-click Docker deployment and opens a local console on port 8787; the repository is github.com/RuoJi6/ARTEX.[^artex-maintained-version]

## 相关 / Related

- 原文：[链接](https://x.com/wquguru/status/2129052547910615126)。 / Original: [link](https://x.com/wquguru/status/2129052547910615126).
- Topic: [网防 Agent Swarm 品类 / Agent swarms for cyber defense](../../topics/agent-swarms-cyber-defense.md)
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [前沿训练环境隔离 / Frontier training containment](../../topics/frontier-training-containment.md)
- Topic: [技术滥用关切的连续性 / Continuity of technology-misuse concern](../../topics/tech-misuse-concern-continuity.md)

[^artex-maintained-version]: Maintained ARTEX Open-Source Release: Multi-Agent Security Tool Hardens Sandbox and Network Isolation
