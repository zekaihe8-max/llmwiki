---
type: Source
title: "Pi 官方下场做沙盒，又挖到 5 个硬核新插件"
title_en: "Pi official sandbox yields 5 hardcore new plugins"
description: "帖文称 Pi 官方及社区提供 5 个不同方向的实用插件，涵盖微虚拟机聊天桥接、本地语音转写、生态检索、缓存倒计时与桌面软件模板，并提示清理旧技能以降低 Token 开销。"
description_en: "The post claims Pi official and community offer 5 practical plugins in different directions, covering micro-VM chat bridging, local voice transcription, ecosystem retrieval, cache countdown, and desktop software template, and reminds users to clean old skills to reduce token overhead."
resource: https://x.com/xiaomovps/status/2127354451984052699
tags: [pi, plugins, agent-extensions, token-saving]
sources:
  - id: 7e212dfcb8c44069
    resource: https://x.com/xiaomovps/status/2127354451984052699
    title: "Pi official sandbox yields 5 hardcore new plugins"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:06:18+08:00
---

# Pi 官方下场做沙盒，又挖到 5 个硬核新插件

*Pi official sandbox yields 5 hardcore new plugins*

「帖文称」Pi 官方团队和社区仓库中藏着多款路数很野的配套扩展，挑出 pi-chat、pi-voice、awesome-pi-coding-agent、luongnv89/pi-extensions 和 pi-agent-sdk-starter 五个不同方向的实用项目。帖文还提醒，Pi 启动默认会扫描 ~/.agents/skills，旧技能可能把空载上下文从 1358 Token 悄悄涨到上万，测试时建议加上 --no-skills。[^7e212dfcb8c44069]

The post claims that Pi's official team and community repositories hide several unconventional companion extensions, highlighting five practical projects in different directions: pi-chat, pi-voice, awesome-pi-coding-agent, luongnv89/pi-extensions, and pi-agent-sdk-starter. It also reminds users that Pi scans ~/.agents/skills on startup, and old skills may silently inflate idle context from 1,358 tokens to tens of thousands, so tests should use --no-skills.[^7e212dfcb8c44069]

## 摘要 / Summary

- pi-chat 是官方出品的微虚拟机聊天桥接器，把 Discord 频道和 Telegram 私聊群组接进 Pi，每个频道独立分配一台基于 Alpine Linux 的 Gondolin 微虚拟机，未发布到 npm，需克隆仓库本地安装，Mac 需先用 brew install qemu 配好虚拟化环境。[^7e212dfcb8c44069]
- pi-chat is an official micro-VM chat bridge connecting Discord channels and Telegram private groups to Pi, assigning each channel an independent Alpine Linux-based Gondolin micro-VM; it is not on npm and must be installed by cloning the repository, with Mac users needing brew install qemu first.[^7e212dfcb8c44069]
- pi-voice 是官方本地语音输入与音视频转写工具，进入 /voice-settings 下载本地语音模型后，默认按 Ctrl+Space 即可说话上屏，支持转写最大 512MB、约两小时的本地音视频文件，需提前装好 ffmpeg，Pi 0.99.2 以上可将 transcribeFileExposure 设为 deferred。[^7e212dfcb8c44069]
- pi-voice is an official local voice input and audio/video transcription tool; after downloading the local model via /voice-settings, Ctrl+Space defaults to speech-to-text, supporting transcription of local audio/video files up to 512MB or about two hours, requiring ffmpeg pre-installed; on Pi 0.99.2+, transcribeFileExposure can be set to deferred.[^7e212dfcb8c44069]
- awesome-pi-coding-agent 是带月下载量的全网检索站，每天自动抓取更新，已收录 1.76 万个资源和 1.55 万个扩展，每个包标注 npm 月下载量和更新时间，网页版为 awesome-pi.site。[^7e212dfcb8c44069]
- awesome-pi-coding-agent is a web-wide retrieval site with monthly download metrics, automatically crawled and updated daily, having collected 17,600 resources and 15,500 extensions, with each package labeled by npm monthly downloads and update time; the web version is awesome-pi.site.[^7e212dfcb8c44069]
- luongnv89/pi-extensions 打包了 13 个扩展和 8 套主题，支持单装，其中 timestamp-pi 在底栏盯着 5 分钟缓存倒计时，剩不到 1 分钟变黄提醒，时间戳只显示在终端不喂给模型；cache-warm 可在剩 60 秒内自动续命，空闲满 30 分钟自动停。[^7e212dfcb8c44069]
- luongnv89/pi-extensions bundles 13 extensions and 8 themes supporting single installation, including timestamp-pi which watches a 5-minute cache countdown in the bottom bar and turns yellow when less than 1 minute remains, with timestamps shown only in the terminal and not fed to the model; cache-warm can auto-renew within the last 60 seconds and auto-stop after 30 minutes of idle.[^7e212dfcb8c44069]
- pi-agent-sdk-starter 把 pi-coding-agent 嵌进 Electron 和 React 桌面壳子里，自带调研、分析、写稿三阶段流水线与快慢模型分流，认证单独存进 ~/.pi-sdk，不会污染 ~/.pi/agent 配置，拉下来试用需用 bun install，npm install 会在编译原生模块时报错。[^7e212dfcb8c44069]
- pi-agent-sdk-starter embeds pi-coding-agent into an Electron and React desktop shell, with a built-in three-stage pipeline of research, analysis, and writing plus fast/slow model routing; authentication is stored separately in ~/.pi-sdk without polluting ~/.pi/agent configuration, and trying it requires bun install because npm install errors when compiling native modules.[^7e212dfcb8c44069]
- Pi 启动默认会扫描 ~/.agents/skills 目录，电脑上积累的旧技能可能把空载上下文从 1358 Token 悄悄涨到上万，测试时建议加上 --no-skills。[^7e212dfcb8c44069]
- Pi scans the ~/.agents/skills directory by default on startup; accumulated old skills on the machine may silently inflate idle context from 1,358 tokens to tens of thousands, so it is recommended to add --no-skills when testing.[^7e212dfcb8c44069]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2127354451984052699)。 / Original: [link](https://x.com/xiaomovps/status/2127354451984052699).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [Agent Skills 开放标准 / Agent Skills open standard](../../topics/agent-skills-open-standard.md)
- Topic: [精简核心与社区扩展 / Minimal core and community extensions](../../topics/minimal-core-community-extensions.md)

[^7e212dfcb8c44069]: Pi official sandbox yields 5 hardcore new plugins
