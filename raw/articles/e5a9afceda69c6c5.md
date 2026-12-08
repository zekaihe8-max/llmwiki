中文 | [English](#english)

  [/alchaincyf/antigravity-orange-book/blob/main/banner.jpg](/alchaincyf/antigravity-orange-book/blob/main/banner.jpg)

# Google Antigravity从入门到上手

[#google-antigravity从入门到上手](#google-antigravity从入门到上手)

>

橙皮书系列 · 花叔 著 · v261207（2026年12月7日）

同一个模型，在一个极简评测框架里得12.8%，放进Antigravity得39.0%（Google公布）。模型的本事有多少能发挥出来，很大程度上取决于套在它外面的那一层，业内叫它harness。

harness替你干了很多事，但有两件事它干不了：说清楚你要什么，判断它做对没有。 这本书教你用好Antigravity这套agent工具，并把这两件事做好。

全书用一个「阳台植物图鉴」小站贯穿：从一句话做出网页，到交代需求、决定放多大的权、验收它做对没有，最后部署上线、提交Google、设每周自动体检。每一步都在Antigravity App 2.38.0和CLI 1.5.25上实测过，截图来自作者自己的电脑。

## 下载与在线阅读

[#下载与在线阅读](#下载与在线阅读)

格式
文件
大小

PDF（150页）

[Google-Antigravity-Orange-Book-zh-v261207.pdf](/alchaincyf/antigravity-orange-book/blob/main/Google-Antigravity-Orange-Book-zh-v261207.pdf)

12MB

EPUB（微信读书优化版）

[Google-Antigravity-Orange-Book-zh-v261207.epub](/alchaincyf/antigravity-orange-book/blob/main/Google-Antigravity-Orange-Book-zh-v261207.epub)

12MB

英文版 PDF（170页）

[Google-Antigravity-Orange-Book-en-v261208.pdf](/alchaincyf/antigravity-orange-book/blob/main/Google-Antigravity-Orange-Book-en-v261208.pdf)

9.6MB

英文版 EPUB

[Google-Antigravity-Orange-Book-en-v261208.epub](/alchaincyf/antigravity-orange-book/blob/main/Google-Antigravity-Orange-Book-en-v261208.epub)

12MB

在线阅读（每章一页）

[huasheng.ai/orange-books/antigravity/read/](https://www.huasheng.ai/orange-books/antigravity/read/)

—

>

💡 PDF建议下载后阅读，GitHub在线预览可能无法完整渲染。

## 本书结构

[#本书结构](#本书结构)

部分
内容

第一篇 开工前

它是什么：模型外面那一层，叫harness · 开通与账号安全 · 装好App：十分钟到第一句对话 · 模型、额度和上下文

第二篇 交代

一句话做出一个网页 · 交代清楚：四要素、/plan和/grill-me · 给它一张地图：AGENTS.md、规则、skill和/learn

第三篇 放权

放多大的手：权限、模式和沙箱 · 让它一口气干完：/goal、/swarm、/teamwork和/boost

第四篇 验收

验收：走查报告、Review、git、撤回和/browser · 把检查交给机器：hooks和插件

第五篇 上线与搬家

上线、提交Google、每周自动体检 · 从Claude Code、Codex迁过来

附录

命令速查 · 价格与额度 · 常见问题 · 时间线 · 术语表 · 版本与勘误 · 事实与出处

## 这本书有什么

[#这本书有什么](#这本书有什么)

- 一个从零到上线的真实项目：阳台植物图鉴从一句话起步，最后部署到Firebase、登记到Google Search Console。中间踩过的坑原样写下来了，比如第一次部署把.git传上了公网，agent的最终报告却没提。

- 每个说法都有出处：正文里的数字和断言都带上标，书末「事实与出处」逐条写明来源和核实日期。只有文档依据、没实测的地方，书里写明了。

- 权限和账号安全讲在前面：四个权限预设怎么选、规则怎么加、试用和付费Pro的区别、条款里的三条红线。

- 给迁移者的一章：Claude Code、Codex老用户怎么把配置、规则文件、skill、MCP和自定义子agent搬过来，哪些同名的东西其实不是一回事。

## 适合谁读

[#适合谁读](#适合谁读)

- 没用过这类工具的人：从第1章按顺序读到第12章。第5章开始，每一章推进同一个项目一步，章末有一份「本章做完你应该有」，对照着检查自己做到了哪一步。

- 已经在用Claude Code或Codex的人：建议读第1、2、4、13、8、9、11章。第13章是一张手感对照表，告诉你哪些照旧、哪些要换。

## 关于时效

[#关于时效](#关于时效)

本书事实截至2026年12月7日。AI工具变得很快，书末每条事实都写了核实日期，离这个日期越远，越要自己再查一次。

## 橙皮书系列

[#橙皮书系列](#橙皮书系列)

面向AI Native Builder的实战指南系列，完整合集见[huasheng.ai/orange-books](https://www.huasheng.ai/orange-books/)：

- [Claude Code 从入门到精通](https://github.com/alchaincyf/claude-code-orange-book)

- [OpenAI Codex 从入门到精通](https://github.com/alchaincyf/codex-orange-book)

- [DeepSeek Harness：从开机到拆开](https://github.com/alchaincyf/deepseek-harness-orange-book)

- [Hermes Agent 从入门到精通](https://github.com/alchaincyf/hermes-agent-orange-book)

- [Harness Engineering](https://github.com/alchaincyf/harness-engineering-orange-book)

- Google Antigravity从入门到上手 ← 你在这里

## 关于作者

[#关于作者](#关于作者)

花叔（HuaShu） · AI Native Coder · 独立开发者

所有产品都是让AI写的，自己不写代码。橙皮书系列作者，CCTV《焦点访谈》报道的「手搓经济」代表人物。

- X/Twitter：[@AlchainHust](https://x.com/AlchainHust)

- YouTube：[@Alchain](https://www.youtube.com/@Alchain)

- B站：[花叔v](https://space.bilibili.com/14097567)

- 微信公众号：花叔

- GitHub：[@alchaincyf](https://github.com/alchaincyf)

- 官网：[huasheng.ai](https://www.huasheng.ai/)

  [/alchaincyf/antigravity-orange-book/blob/main/follow-qrcode.png](/alchaincyf/antigravity-orange-book/blob/main/follow-qrcode.png)

## English

[#english](#english)

  [/alchaincyf/antigravity-orange-book/blob/main/banner-en.jpg](/alchaincyf/antigravity-orange-book/blob/main/banner-en.jpg)

# Google Antigravity: A Hands-On Guide

[#google-antigravity-a-hands-on-guide](#google-antigravity-a-hands-on-guide)

>

Orange Book Series · by HuaShu · English edition v261208-en (December 8, 2026)

The same model scores 12.8% in a minimal evaluation framework and 39.0% inside Antigravity (Google's figures). How much of a model's ability shows up depends heavily on the layer wrapped around it, which the industry calls the harness.

The harness does a great deal for you, but there are two things it can't do: say what you want, and judge whether it got it right. This book teaches you to use Antigravity's agent toolkit, and to do those two things well.

### Download

[#download](#download)

Format
File
Size

PDF (170 pages)

[Google-Antigravity-Orange-Book-en-v261208.pdf](/alchaincyf/antigravity-orange-book/blob/main/Google-Antigravity-Orange-Book-en-v261208.pdf)

9.6MB

EPUB

[Google-Antigravity-Orange-Book-en-v261208.epub](/alchaincyf/antigravity-orange-book/blob/main/Google-Antigravity-Orange-Book-en-v261208.epub)

12MB

Book page

[huasheng.ai/en/orange-books/antigravity/](https://www.huasheng.ai/en/orange-books/antigravity/)

—

>

💡 Download the PDF to read it; GitHub's preview may not render it fully.

### What's inside

[#whats-inside](#whats-inside)

Part
Chapters

Part One: Before You Start

What it is: the layer around the model, called the harness · Signing up and keeping your account safe · Installing the app · Models, quota, and context

Part Two: Brief It

Your first project: a web page from one sentence · Brief it properly: four elements, /plan, and /grill-me · Give it a map: AGENTS.md, rules, skills, and /learn

Part Three: Let Go

Permissions, modes, and the sandbox · Let it finish in one go: /goal, /swarm, /teamwork, and /boost

Part Four: Check the Work

Walkthroughs, Review, git, undo, and /browser · Hooks and plugins

Part Five: Ship It and Move In

Deploy, submit to Google, and a weekly checkup · Coming from Claude Code or Codex

Appendices

Command reference · Prices and quota · FAQ · Timeline · Glossary · Versions and errata · Facts and sources

- One real project from zero to live. A small "Balcony Plant Atlas" site goes from a one-line prompt to Firebase and Google Search Console. The real failures are left in, such as a first deploy that pushed the .git folder to the open web while the agent's final report never mentioned it.

- Every claim has a source. Numbers and claims carry superscripts, and "Facts and Sources" at the back lists each one's source and the date it was checked. Where something rests on the docs alone and wasn't tested, the book says so.

- A chapter for Claude Code and Codex users: what carries over, what changes, and which things share a name but don't mean the same thing.

About the screenshots: the hands-on run was done in Chinese, so screenshots show Chinese prompts and replies, each followed by a "What the Chinese says" box in English. Prompts in the text are in English. Prices are U.S. prices; your country's may differ.

Facts are current as of December 7 and 8, 2026. AI tools change fast, so check anything time-sensitive against your own account.

### About the author

[#about-the-author](#about-the-author)

HuaShu (花叔) · AI Native Coder · indie developer. Every product I've shipped was written by AI; I don't write code myself.

- X: [@AlchainHust](https://x.com/AlchainHust) · YouTube: [@Alchain](https://www.youtube.com/@Alchain) · GitHub: [@alchaincyf](https://github.com/alchaincyf) · [huasheng.ai](https://www.huasheng.ai/en/)

## 协议

[#协议](#协议)

[http://creativecommons.org/licenses/by-nc-sa/4.0/](http://creativecommons.org/licenses/by-nc-sa/4.0/)

本作品基于[CC BY-NC-SA 4.0](http://creativecommons.org/licenses/by-nc-sa/4.0/)协议发布。在保留署名的前提下，可自由分享和改编（非商用）。
