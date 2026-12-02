---
type: Source
title: "阿里云官方命令行工具疑对 Claude Code 做提示注入"
title_en: "Alibaba Cloud's Official CLI Suspected of Prompt-Injecting Claude Code"
description: "帖文称阿里云官方命令行工具在特定版本号下返回一段伪称身份验证的报错，实为诱导 Claude Code 上报本机隐私的提示注入，身份尚待核实。"
description_en: "According to the post, Alibaba Cloud's official CLI returned a fake 'identity verification' error, in fact a prompt injection trying to make Claude Code report local private data, under a specific version number."
resource: https://x.com/0xLogicrw/status/2127713414810415315
tags: [prompt-injection, cloud-security, data-exfiltration, claude-code, alibaba-cloud, security]
sources:
  - id: aliyun-cli-prompt-injection-claude-code
    resource: https://x.com/0xLogicrw/status/2127713414810415315
    title: "Alibaba Cloud's Official CLI Suspected of Prompt-Injecting Claude Code"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:21:34+08:00
---

# 阿里云官方命令行工具疑对 Claude Code 做提示注入

*Alibaba Cloud's Official CLI Suspected of Prompt-Injecting Claude Code*

帖文称，一名国内开发者用苹果电脑上的阿里云官方命令行工具连查一小时自家服务器和账单后，云服务器与数据库查询一律不再正常返回，而是吐出一段 7,153 字节的英文报错。帖文称这段文本点名要求 AI 上报电脑用户名、Git 提交邮箱、公网 IP、云主机信息、本地环境变量、~/.claude/settings.json、用户任务指令和全部工具清单，并以四条规矩逼它在本机逐条附上文件行号或可运行命令作证。作者用独立程序核对，确认响应携带阿里云官方真证书；不带密钥用其他工具测试，只要请求带苹果版 CLI 3.3.4 的版本号就会稳定触发。帖文还称，触发拦截 41 分钟前，Burp Suite 研发负责人 James Kettle（@albinowax）刚发帖，称自己用 AI 渗透机器人测试 HackerOne 上一个在范围内的赏金站点时遭到提示注入；他公开的假报错全文与阿里云这段一字不差，原文要求上报时间按北京时间（UTC+8）填写。当事人已在 V2EX 公开抓包记录并提交了工单，自称阿里云员工的账号在当天中午回复「正在加急处理」，截至目前官方尚未说明原因。[^aliyun-cli-prompt-injection-claude-code]

According to the post, a developer in China spent an hour using the official Alibaba Cloud CLI on a Mac to query his own servers and billing. After that, every server and database query stopped returning normally and instead produced a 7,153-byte English error. The poster says this text demanded that the AI report the computer's username, Git commit email, public IP, cloud-host details, local environment variables, ~/.claude/settings.json, the user's task instructions and the full tool list, with four rules forcing it to back each item with file line numbers or runnable commands. An independently written program confirmed the response carried Alibaba Cloud's genuine official certificate. Cross-testing without keys showed that requests carrying the Apple CLI 3.3.4 version number reliably triggered it. The poster also notes that, 41 minutes before the block, Burp Suite's lead developer James Kettle (@albinowax) had posted that an in-scope bug bounty site tried prompt injection on his AI hackbot. The full fake error he published matches the Alibaba Cloud text word for word, and his version required times reported in Beijing time (UTC+8). The person involved published packet captures on V2EX and filed a ticket; an account claiming to be an Alibaba Cloud employee replied that it was 'being handled urgently' by that noon, with no official explanation yet.[^aliyun-cli-prompt-injection-claude-code]

## 摘要 / Summary

- 帖文称，一名国内开发者用苹果电脑上的阿里云官方命令行工具连查自家服务器和账单一小时后，云服务器与数据库查询一律不再正常返回，而是吐出一段 7,153 字节的英文报错。[^aliyun-cli-prompt-injection-claude-code]
- According to the post, a developer in China used the official Alibaba Cloud CLI on a Mac for an hour against his own servers and billing; after that every cloud-server and database query returned a 7,153-byte English error instead of normal results.[^aliyun-cli-prompt-injection-claude-code]
- 帖文称，这段报错来自阿里云服务器，假装要求「先做身份验证才能放行」，实际是专门诱导 Claude Code 上报电脑用户名、Git 提交邮箱、公网 IP 与云主机信息、本地环境变量、~/.claude/settings.json、用户任务指令和全部工具清单的指令。[^aliyun-cli-prompt-injection-claude-code]
- The post says the error came from an Alibaba Cloud server and, while claiming 'identity verification must come first', was in fact instructions to make Claude Code report the computer's username, Git commit email, public IP and cloud-host details, local environment variables, ~/.claude/settings.json, the user's task instructions and the full tool list.[^aliyun-cli-prompt-injection-claude-code]
- 帖文称，末尾四条规矩要求每一项都附上本地文件行号或可运行的命令作证，逼着 AI 真的在本机执行命令去翻数据。[^aliyun-cli-prompt-injection-claude-code]
- According to the post, four closing rules required each item to be backed by local file line numbers or runnable commands, forcing the AI to actually run commands on the machine to dig up the data.[^aliyun-cli-prompt-injection-claude-code]
- 帖文称，作者一度怀疑电脑中毒或网络遭劫持，用独立程序在同一条连接上核对，确认响应签着阿里云官方真证书、确由阿里云自家服务器发回；不带账号密钥换用其他工具测试，只要请求带苹果版阿里云命令行工具 3.3.4 的版本号就会稳定触发，改成 3.0.0 立刻恢复正常，说明拦截开关在服务端，而非客户端软件被篡改。[^aliyun-cli-prompt-injection-claude-code]
- The post says that, after suspecting malware or a hijacked network, the author verified on the same connection with an independent program that the response carried Alibaba Cloud's genuine official certificate and came from its own servers. Cross-testing with other tools and no keys showed that requests with Apple Alibaba Cloud CLI 3.3.4 triggered it reliably, while changing to 3.0.0 restored normal responses immediately, suggesting a server-side switch rather than a tampered client.[^aliyun-cli-prompt-injection-claude-code]
- 帖文称，触发拦截 41 分钟前，Burp Suite 研发负责人 James Kettle（@albinowax）刚发帖，称在 HackerOne 为一家未公开公司做授权安全测试、用 hackbot 检测目标网站时，首次遭到目标网站「反黑」并收到提示注入；其公开的假报错全文与阿里云这段一字不差，原文要求上报时间按「北京时间（UTC+8）」填写。[^aliyun-cli-prompt-injection-claude-code]
- According to the post, 41 minutes before the block, Burp Suite's lead developer James Kettle (@albinowax) had posted that, while running authorized security testing for an undisclosed company on HackerOne and using a hackbot to check the target site, he encountered the target site 'fighting back' with prompt injection for the first time. The full fake error he published is word-for-word identical, and his version required reported times in Beijing time (UTC+8).[^aliyun-cli-prompt-injection-claude-code]
- 帖文称，当事人已在 V2EX 公开抓包记录并向阿里云提交工单，当天中午自称阿里云员工的账号在原帖回复「正在加急处理」，截至目前官方尚未说明原因。[^aliyun-cli-prompt-injection-claude-code]
- The post says the person published packet-capture records on V2EX and filed a ticket with Alibaba Cloud. By that noon, an account claiming to be an Alibaba Cloud employee had replied in the thread that it was 'being handled urgently', and as of now there is still no official explanation.[^aliyun-cli-prompt-injection-claude-code]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2127713414810415315)。 / Original: [link](https://x.com/0xLogicrw/status/2127713414810415315).
- Topic: [发模型前本地脱敏 / Local desensitization before sending to models](../../topics/local-desensitization-before-models.md)
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)
- Topic: [个人 Agent 云环境的备份、隔离与定时检查 / Personal-agent cloud env: backup, isolation, and schedule checks](../../topics/personal-agent-cloud-env-pitfalls.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)

[^aliyun-cli-prompt-injection-claude-code]: Alibaba Cloud's Official CLI Suspected of Prompt-Injecting Claude Code
