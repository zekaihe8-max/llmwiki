---
type: Source
title: "逢山开路，遇水架桥：让 Agent 接管没有接口的老系统"
title_en: "Paving the Way: How Agents Take Over Legacy Systems Without APIs"
description: "文章讨论用浏览器、电脑与手机操控、远程调度、脚本和请求重放、Key Proxy 等方式，让 Agent 逐步接管没有接口的老系统。"
description_en: "The article discusses how agents can progressively take over legacy systems without APIs through browser, computer, and phone control, remote scheduling, scripting, request replay, and key proxying."
resource: https://x.com/bylixing/status/2128428897494876391
tags: [agents, computer-use, browser-automation, legacy-systems, context-engineering]
sources:
  - id: 9c08c8cec884e6b4
    resource: https://x.com/bylixing/status/2128428897494876391
    title: "Paving the Way: How Agents Take Over Legacy Systems Without APIs"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T08:27:00+08:00
---

# 逢山开路，遇水架桥：让 Agent 接管没有接口的老系统

*Paving the Way: How Agents Take Over Legacy Systems Without APIs*

帖文称，Agent 时代应有一个朴素信念：屏幕上看得见的数据就有办法拿到，人能点的操作 Agent 就能做。作者基于自己折腾 browser-use、computer-use、phone-use 的实践，分享如何给 Agent 配齐浏览器、桌面与手机操控能力，并用 agent-remote-use 等工具解决云端 Agent 操控多台真机的问题；同时讨论通过脚本、请求重放、Cookie 同步、接口翻译与 Key Proxy 等方式，把老系统逐步改造成 Agent 可调用、可治理的基础设施。[^9c08c8cec884e6b4]

The post claims that in the agent era, data visible on screen can be obtained, and operations a human can click can be performed by an agent. Based on the author's hands-on experience with browser-use, computer-use, and phone-use, it shares how to equip agents with browser, desktop, and mobile control, and how tools like agent-remote-use let cloud agents operate multiple real devices. It also discusses turning legacy systems into agent-callable infrastructure through scripts, request replay, cookie synchronization, interface translation, and Key Proxy governance.[^9c08c8cec884e6b4]

## 摘要 / Summary

- 文章提出 Agent 时代的朴素信念：屏幕上看得见的数据就有办法拿到，人能点的操作 Agent 就能做，但有官方接口或导出功能时应优先走官方路径。[^9c08c8cec884e6b4]
- The article proposes a simple belief for the agent era: data visible on screen can be obtained, and actions a human can click can be performed by an agent, though official APIs or export functions should be preferred when available.[^9c08c8cec884e6b4]
- 作者建议先给 Agent 配齐浏览器和电脑操控能力，并列举了 Kimi Browser Extension、ego lite、cua、Kimi Code 等工具。[^9c08c8cec884e6b4]
- The author suggests first equipping agents with browser and computer control capabilities, listing tools such as Kimi Browser Extension, ego lite, cua, and Kimi Code.[^9c08c8cec884e6b4]
- 文章称作者开发了 agent-remote-use（aru），用于让云端或远程 Agent 调度多台真实设备，并用“网吧前台”比喻其登记、排班、传文件和记录操作的作用。[^9c08c8cec884e6b4]
- The article states that the author developed agent-remote-use (aru) to let cloud or remote agents schedule multiple real devices, comparing it to an internet-cafe front desk that registers sessions, schedules machines, transfers files, and logs actions.[^9c08c8cec884e6b4]
- 作者认为应保留 Agent 行为日志，把高频且拖慢流程的环节修平，方式包括让 Agent 写脚本、同步 Cookie、逆向签名、重放请求以及读取本地数据库。[^9c08c8cec884e6b4]
- The author argues that agent behavior logs should be retained so that high-frequency bottlenecks can be smoothed out through methods such as agent-written scripts, cookie synchronization, signature reverse engineering, request replay, and reading local databases.[^9c08c8cec884e6b4]
- 文章强调自动化要尊重风控边界，不建议对大 核心数据线或高风险系统做激进操作，而更适合授权范围内的内部老系统、小厂 SaaS 和个人设备。[^9c08c8cec884e6b4]
- The article emphasizes respecting risk-control boundaries, advising against aggressive automation against core high-risk data systems and favoring authorized internal legacy systems, smaller SaaS services, and personal devices.[^9c08c8cec884e6b4]

## 相关 / Related

- 原文：[链接](https://x.com/bylixing/status/2128428897494876391)。 / Original: [link](https://x.com/bylixing/status/2128428897494876391).
- Topic: [Computer Use / Computer Use](../../topics/computer-use.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)

[^9c08c8cec884e6b4]: Paving the Way: How Agents Take Over Legacy Systems Without APIs
