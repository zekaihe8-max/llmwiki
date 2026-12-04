---
type: Source
title: "星月写作 × Cola 联名网文小说 Skill"
title_en: "Xingyue Writing × Cola Web Fiction Novel Skill"
description: "帖文称该仓库用四组核心提示词覆盖150章大纲、黄金开篇、逐章续写与审稿精修，并附番茄分类参考、目录结构和安装方式。"
description_en: "The repo reportedly uses four core prompt sets for outlining, golden openings, chapter continuation and review, plus a genre reference, folder setup and install steps."
resource: https://github.com/marswaveai/xingyue-cola-novel
tags: [skills, creative-writing, agents, context-engineering]
sources:
  - id: xingyue-cola-novel-skill
    resource: https://github.com/marswaveai/xingyue-cola-novel
    title: "Xingyue Writing × Cola Web Fiction Novel Skill"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:08:54+08:00
---

# 星月写作 × Cola 联名网文小说 Skill

*Xingyue Writing × Cola Web Fiction Novel Skill*

帖文称，星月写作 × Cola 联名网文小说 Skill 收录了星月写作最核心的四组商业网文提示词。这四组分别负责150章大纲（references/01-outline.md）、黄金开篇（references/02-golden-opening.md）、单章续写（references/03-continue-chapter.md）和审稿精修（references/04-review-polish.md）。帖文建议作者先立大纲，再写前两章，第3章起进入「续写+审稿」循环，并把全书放进 my-novel/ 目录。安装方式是把仓库软链到 Cola 账号的 skills 目录。帖文声明其授权非 MIT：仅限 Cola 用户使用，以及其他 Agent 的个人开发者个人非商业使用。[^xingyue-cola-novel-skill]

According to the post, the Xingyue Writing × Cola co-branded web-fiction Skill bundles four core commercial prompt sets: a 150-chapter outline (references/01-outline.md), a golden opening (references/02-golden-opening.md), single-chapter continuation (references/03-continue-chapter.md) and review/polish (references/04-review-polish.md). It advises outlining first, then writing the first two chapters, then a write-and-review loop from chapter 3, with the whole book kept in a my-novel/ folder. Installation is a symlink into the Cola account's skills directory. The post states a non-MIT license limited to Cola users and other agents' individual developers for personal, non-commercial use.[^xingyue-cola-novel-skill]

## 摘要 / Summary

- 帖文称，大纲环节生成15字书名、300字无钩子简介、人物与五级金手指设定集，以及按10章小循环、30章大循环排布的150章章纲。[^xingyue-cola-novel-skill]
- According to the post, the outline step generates a 15-character title, a 300-character hook-free blurb, character and five-tier cheat ('golden finger') settings, and 150 chapter outlines arranged in 10-chapter micro and 30-chapter macro cycles.[^xingyue-cola-novel-skill]
- 帖文称，黄金开篇按番茄风写4000到6000字前两章，开篇300字亮出金手指与核心危机，并以章末悬崖钩子收尾；续写第N章时读入前N-1章定稿、设定集和第N章大纲，按四段式输出2000到2100字，对话占比40%以上。[^xingyue-cola-novel-skill]
- According to the post, the golden opening is 4,000–6,000 words of Fanqie-style chapters 1–2 that reveal the cheat and core crisis within the first 300 words and end on a cliffhanger. Chapter N continuation reads chapters 1 to N-1, the settings and the chapter N outline, then produces 2,000–2,100 words in four segments with at least 40% dialogue.[^xingyue-cola-novel-skill]
- 帖文称，审稿精修以第1至N-1章和设定集为事实基准，排查A/B级逻辑硬伤并清除AI模板痕迹，字数严格控制在原文的97%到101%。[^xingyue-cola-novel-skill]
- According to the post, review/polish uses chapters 1 to N-1 and the settings as its factual baseline, checks for A/B-level logic flaws, removes AI template traces, and keeps the final word count at 97–101% of the original.[^xingyue-cola-novel-skill]
- 帖文建议长篇连载用 my-novel/ 目录存放00-大纲与设定集.md和chapters/，避免纯对话窗口撑爆或遗忘伏笔；流程为起盘出大纲、写黄金开篇、第3章起逐章续写后审稿定稿，已有半截稿子也可中途切入。[^xingyue-cola-novel-skill]
- The post suggests keeping long serials in a my-novel/ folder with 00-大纲与设定集.md and chapters/, because a pure chat window can overflow or lose track of setups. Its three-step flow is outline, golden opening, then write-and-review per chapter from chapter 3, and existing partial drafts can also be picked up midway.[^xingyue-cola-novel-skill]
- 帖文称，仓库另附 references/tomato-genres.md，整理番茄9大推荐分类与边界口径（含「脑洞」剥离金手指测试、各分类禁区与公版衍生范围）；安装需把仓库软链到 `~/.cola/accounts/<account-id>/skills/xingyue-cola-novel`。[^xingyue-cola-novel-skill]
- The post says the repo also includes references/tomato-genres.md covering Fanqie's 9 recommended categories and their boundaries, including the 'brain-hole' cheat-stripping test, category red lines and public-domain derivatives. Installation means symlinking the repo to `~/.cola/accounts/<account-id>/skills/xingyue-cola-novel`.[^xingyue-cola-novel-skill]
- 帖文声明授权为非MIT：仅限Cola用户使用，其他Agent的个人开发者可个人非商业使用，企业使用或其他Agent平台集成、分发与商业服务均须取得星月写作与Cola双方授权；专项题材与拆书、细纲等模块需到星月写作官网查找。[^xingyue-cola-novel-skill]
- The post states a non-MIT license: only Cola users and other agents' individual developers for personal, non-commercial use. Enterprise use and any integration, distribution or commercial service on other agent platforms require authorization from both Xingyue Writing and Cola. Genre-specific and module prompts are sought on the Xingyue Writing official site.[^xingyue-cola-novel-skill]

## 相关 / Related

- 原文：[链接](https://github.com/marswaveai/xingyue-cola-novel)。 / Original: [link](https://github.com/marswaveai/xingyue-cola-novel).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Agent Skills 开放标准 / Agent Skills open standard](../../topics/agent-skills-open-standard.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [长对话默认压缩低于模型窗口 / Long-conversation default compression below model window](../../topics/long-conversation-default-compression.md)

[^xingyue-cola-novel-skill]: Xingyue Writing × Cola Web Fiction Novel Skill
