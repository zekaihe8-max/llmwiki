---
type: Source
title: "闪电.skill · huashu-flash"
title_en: "huashu-flash · Lightning Skill"
description: "将 Anthropic 网站提速方法拆解为八个步骤的 Agent Skill，帮助网站通过测量、棘轮与护栏提升打开到可用速度。"
description_en: "Turns Anthropic's website speed method into an eight-step Agent Skill that improves time-to-usable through measurement, ratchets, and guardrails."
resource: https://github.com/alchaincyf/huashu-flash
tags: [agents, agent-skill, website-performance, anthropic, claude-code]
sources:
  - id: huashu-flash
    resource: https://github.com/alchaincyf/huashu-flash
    title: "huashu-flash · Lightning Skill"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T19:56:13+08:00
---

# 闪电.skill · huashu-flash

*huashu-flash · Lightning Skill*

「帖文称」花叔的 huashu-flash 将 Anthropic 2026 年 9 月工程博客《How we made claude.ai 3x faster in two weeks》中的方法拆成八个步骤，封装为可通过 `npx skills add alchaincyf/huashu-flash` 安装的 Agent Skill，用于给自有网站提速。该 Skill 要求先定义「打开到能用」、在冷缓存与 Fast 4G 下测 p75 基线，再建立黄金测试、视觉回归等护栏与棘轮，最后通过交替配对测量确认提升并由人批准上线。实战中，四个网站的 p75 打开到可用时间分别下降 90.7%、79.6%、11% 和 13.4%。[^huashu-flash]

The post says Huashu's huashu-flash converts Anthropic's September 2026 engineering post "How we made claude.ai 3x faster in two weeks" into an eight-step Agent Skill installable via `npx skills add alchaincyf/huashu-flash`, aimed at speeding up your own website. It requires defining "usable," measuring cold-cache Fast 4G p75 baselines, building golden-test and visual-regression guardrails plus ratchets, then confirming gains with interleaved paired measurements before human approval. In practice, four sites saw p75 time-to-usable drop by 90.7%, 79.6%, 11%, and 13.4%.[^huashu-flash]

## 摘要 / Summary

- Skill 包含八个步骤：写开工简报、定义「打开到能用」、测基线、建棘轮和护栏、找能数的指标、爬山循环、人掌握胆子品味方向、最终配对测并由人批准上线。[^huashu-flash]
- The Skill includes eight steps: write a kickoff brief, define "time-to-usable," measure baselines, build ratchets and guardrails, find numeric metrics, hill-climb one commit at a time, let humans keep ambition/taste/direction, and ship only after paired A/B tests and your approval.[^huashu-flash]
- 附带 scripts/bench.py 用于冷缓存、网络与 CPU 限速下的「打开到能用」测试，支持真打一个字确认能输入及 A/B 交替配对；scripts/ratchet.py 确保测得的数只许降不许升。[^huashu-flash]
- It ships scripts/bench.py for cold-cache, network/CPU-throttled time-to-usable testing with real keystroke confirmation and interleaved A/B pairing, plus scripts/ratchet.py to ensure measured numbers only go down, never up.[^huashu-flash]
- 实战覆盖四个网站：公众号排版器打开到能打字从 2238ms 降至 209ms（−90.7%），bookai.top 教程页从 7776ms 降至 1588ms（−79.6%），img2046.com 压缩工具从 1007ms 降至 895ms（−11%），huasheng.ai 首页 LCP 从 716ms 降至 620ms（−13.4%）。[^huashu-flash]
- Field results on four sites: the Markdown editor dropped from 2238ms to 209ms to first keystroke (−90.7%); bookai.top tutorial page from 7776ms to 1588ms (−79.6%); img2046.com compression tool from 1007ms to 895ms (−11%); huasheng.ai homepage LCP from 716ms to 620ms (−13.4%).[^huashu-flash]
- 护栏包括黄金测试、视觉回归、功能冒烟、SEO 字段一致，优化前后这些字段一个都不许变。[^huashu-flash]
- Guardrails include golden tests, visual regression, feature smoke tests, and SEO field parity; none of these may change before and after optimization.[^huashu-flash]
- 文中提到从自己电脑量线上时，所有网站首字节时间约在 1.4 秒，连 vercel.com 也是，原因是测量机走了代理，因此量线上前需先量一个对照站。[^huashu-flash]
- The article notes that measuring production from a local machine showed ~1.4s TTFB across all sites including vercel.com because the tester was behind a proxy, so an on-site control should be measured first.[^huashu-flash]
- 许可证为 MIT，可随便用、改、造；作者其他项目包括女娲 Skill 和达尔文 Skill。[^huashu-flash]
- Licensed under MIT, free to use, modify, and redistribute; the author also maintains the Nuwa and Darwin skills.[^huashu-flash]

## 相关 / Related

- 原文：[链接](https://github.com/alchaincyf/huashu-flash)。 / Original: [link](https://github.com/alchaincyf/huashu-flash).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Claude Code 作者与社区话筒 / Claude Code authorship and community voice](../../topics/claude-code-authorship-and-voice.md)
- Topic: [用 Skills 组合复刻原生感 App / Compose Skills to recreate native-feel apps](../../topics/skills-stack-native-app-recreation.md)
- Topic: [UX、DX 与 AX / UX, DX, and AX](../../topics/ux-dx-and-ax.md)

[^huashu-flash]: huashu-flash · Lightning Skill
