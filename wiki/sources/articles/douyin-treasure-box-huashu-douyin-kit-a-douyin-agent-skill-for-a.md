---
type: Source
title: "抖音百宝箱 huashu-douyin-kit：装进 AI 助手的抖音 Agent Skill"
title_en: "Douyin Treasure Box huashu-douyin-kit: a Douyin Agent Skill for AI Assistants"
description: "一个基于抖音开放 CLI 的 Agent Skill，装到 AI 助手后可用自然语言完成抖音分析、拆解、复盘与受控发布。"
description_en: "An Agent Skill built on Douyin's open CLI that lets AI assistants analyze, break down, review, and carefully publish Douyin content via natural language."
resource: https://github.com/alchaincyf/huashu-douyin-kit
tags: [agent-skill, douyin, ai-assistant, cli, content-analysis, account-safety]
sources:
  - id: a9fe201bf2533ce4
    resource: https://github.com/alchaincyf/huashu-douyin-kit
    title: "Douyin Treasure Box huashu-douyin-kit: a Douyin Agent Skill for AI Assistants"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:02:59+08:00
---

# 抖音百宝箱 huashu-douyin-kit：装进 AI 助手的抖音 Agent Skill

*Douyin Treasure Box huashu-douyin-kit: a Douyin Agent Skill for AI Assistants*

仓库介绍称，huashu-douyin-kit 是基于抖音开放 CLI（douyin-open-cli）的 Agent Skill，装入 Claude Code、Codex、Kimi Code 等 AI 助手后，可用自然语言使用照妖镜、今日抖音、视频拆解、关键词热点、对标账号、作品复盘、发布助手和 AI 分身配置等模式；所有写操作都会先展示内容再执行，发布默认停在投稿前。[^a9fe201bf2533ce4]

The repository describes huashu-douyin-kit as an Agent Skill built on Douyin's open CLI (douyin-open-cli), which, once installed in AI assistants such as Claude Code, Codex, or Kimi Code, can perform modes like Mirror, Daily digest, video breakdown, keyword trends, competitor account analysis, account review, publish assistance, and AI avatar setup; write actions require confirmation and publishing stops before posting by default.[^a9fe201bf2533ce4]

## 摘要 / Summary

- 文章称该 Skill 提供八种玩法，包括照妖镜、今日抖音、拆爆款、关键词热点、对标账号、作品复盘、发布助手和配置抖音 AI 分身。[^a9fe201bf2533ce4]
- The article says the Skill offers eight modes: Mirror, Daily digest, breakdown of a viral video, keyword trends, competitor account analysis, account review, publish assistant, and AI avatar setup.[^a9fe201bf2533ce4]
- 安装方式是把仓库放进 AI 助手的 skill 目录，并让助手安装抖音开放 CLI 后扫码登录；照妖镜出卡还需要 Playwright 和 Chromium。[^a9fe201bf2533ce4]
- Installation involves placing the repository in the AI assistant's skill directory and installing the Douyin open CLI with QR login; Mirror card generation also requires Playwright and Chromium.[^a9fe201bf2533ce4]
- 文章明确写操作会先给用户看具体内容再执行，上传、投稿、评论和改分身默认不擅自完成，发布停在投稿前。[^a9fe201bf2533ce4]
- The article states that write operations are shown to the user before execution, and uploads, posting, comments, and avatar changes are not done silently; publishing stops before the final post.[^a9fe201bf2533ce4]
- 使用权限方面，扫码会授予默认权限，用户可在抖音授权管理撤销；照妖镜原始数据只存本机，但 AI 解读时数据会经过模型服务。[^a9fe201bf2533ce4]
- For permissions, the QR code grants default permissions that can be revoked in Douyin's authorization management; Mirror raw data stays local, but AI interpretation may send it to the model service.[^a9fe201bf2533ce4]
- 能力边界包括不能替你刷推荐流、不能点赞关注收藏、不能发私信、不能自动去评论别人，对标分析只基于 CLI 能拿到的高赞作品样本。[^a9fe201bf2533ce4]
- Limitations include no recommendation-stream scrolling, no liking/following/favoriting, no private messages, no automatic commenting on others, and competitor analysis only uses high-engagement samples accessible through the CLI.[^a9fe201bf2533ce4]

## 相关 / Related

- 原文：[链接](https://github.com/alchaincyf/huashu-douyin-kit)。 / Original: [link](https://github.com/alchaincyf/huashu-douyin-kit).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)
- Topic: [哪些活已放心交给 AI / Tasks confidently handed over to AI](../../topics/tasks-confidently-handed-to-ai.md)
- Topic: [智能体自动模式 / Agent auto mode](../../topics/agent-auto-mode.md)

[^a9fe201bf2533ce4]: Douyin Treasure Box huashu-douyin-kit: a Douyin Agent Skill for AI Assistants
