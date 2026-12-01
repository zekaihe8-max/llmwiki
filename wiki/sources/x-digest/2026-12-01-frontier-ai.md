---
title: "2026-12-01 · 前沿 AI"
title_en: "2026-12-01 · Frontier AI"
description: "当日前沿 AI 动态与实践者方法简报。"
description_en: "Daily frontier AI news and practitioner notes."
date: 2026-12-01
type: frontier-ai
lang: zh-CN
---

## 今日主线
- Anthropic 公开格密码论文，现行后量子标准暂时安全，但对结构化格的长期信心下降
- Dario 和 OpenAI 同一天谈控速：一边主张立法设门槛，一边主张行业共享上限
- Cursor 正式并入 Grok Build，SpaceX 八月完成收购后收成一个品牌

---

## 前沿动态

**格密码有理论进展，现行标准还没被攻破**：11 月 30 日 Anthropic 发布四篇格密码理论论文。其中一篇给出量子算法，在渐近意义上能比已知方法更快攻击后量子标准 ML-KEM 和 ML-DSA 背后的部分数学问题，但只在远超实际使用的密钥规模上成立。对现行密钥，新方法仍比已有攻击慢得多，官方说试过改造成对现实系统的威胁，没有成功。结果由未发布的内部 Claude 模型发现，11 月 16 日已把草稿交给外部密码学家和美国政府。独立小组 CIRG 的初步评估写，即便按对攻击者有利的假设，攻最小档的 ML-KEM-512 或 ML-DSA-44，2 的 1000 次方步量子运算也远远不够，并把这类规模称为 galactic。他们仍建议继续往后量子迁移，能选高安全档就选高档，用混合方案，并把系统做成能快速换算法。另外三篇反而加强了非结构化格的理论基础。上周流传的 RSA-2048 被破解，与这次结果无关，也仍无公开证据 [Anthropic](https://x.com/AnthropicAI/status/2127538548119339339) · [CIRG](https://cirg.org/statements/1/) · [宝玉整理](https://x.com/dotey/status/2127549067517370653)

**Dario 给出立法五原则，自家先减速**：他发布《We Must Pace the Frontier》的第二篇，提出前沿 AI 立法的五项原则：全周期风险评估、强制测试与叫停、银行式派驻评估员、防止完全递归自我改进的等待期（立法建议先从 60 到 90 天起，监管机构可再加长）、以及能力阈值与安全挂钩。Anthropic 这边是自愿试验，不是永久承诺。下一代模型预训练从 11 月推迟到 1 月，至少六周，主要用来加强权重安保和对齐，若到 1 月仍不满意还会再延，官方写这不是因为已经出事。新模型训出来后头 14 天，不用它去做提升下一代能力的研究，安全和对齐工作除外。能力团队已调走数十人，眼下还要再调超过 100 人去做对齐、安保、监测和防护，其中有几位资深主管。内部系统已发现并修好超过 18000 个安全问题，并在用 Claude 加速替换第三方软件。Dario 写，这些步骤长期要靠立法约束每一家前沿公司才有效 [Dario](https://x.com/DarioAmodei/status/2127395811915145423) · [长文](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

**OpenAI：给超级智能相对人类的聪明程度设动态上限**：Sam Altman、Greg Brockman 和官方联名发文，提出两条原则。第一条，即便对齐做到完美，远超人类理解范围的系统也可能脱离控制，所以要对超级智能相对人类有多聪明设动态上限，安全手段更有把握、人的能力也上去之后，上限可以再放宽。第二条，跨过每一道能力门槛，都要先证明防护已经就位，共享标准是为了不让谨慎的实验室单方面吃亏。他们把困惑度当作目前最接近模型智商的尺子，并公开了自家的进展曲线，第一道门槛的考核重点是可监测性。文中还写，9 月曾暂停最强模型的训练和评测去做安全和安保，并为此付出竞争代价。底线是：宁可永远不造出超级智能，也不交出人类的控制权。这一天也是 ChatGPT 上线四周年 [声明](https://x.com/OpenAI/status/2127474840118702200) · [原文](https://openai.com/index/people-must-remain-in-control-of-the-future) · [Sam](https://x.com/sama/status/2127475421830852976)

**Cursor 成为 Grok Build**：官方账号 @build 宣布 Cursor 即日起更名为 Grok Build，并称从零重写，更快更省内存。官方博客写，SpaceX 已在 8 月完成对 Cursor 的收购，现把桌面端收成 Grok Build，终端 Grok Build TUI 换上 Cursor 的 Agent 外壳，并加上 Anthropic、Google 和开源模型。新的 Agents Window 加载更快、更省内存、响应大约快 3 倍，不再建在 VS Code 内核上，为同时管几十到上百个 Agent 重做。团队还用 Grok Build Projects 自己完成了这次重写。从 12 月 7 日起，Slack 等地方的 @Cursor 要改成 @Build。原有 IDE、会话和第三方模型都能继续用 [官方帖](https://x.com/build/status/2127470300136964424) · [博客](https://grok.com/news/cursor-is-now-grok-build)

**Claude 和 Codex 都在补并行和云端验收**：Claude 面向 Team 和 Enterprise 的 Projects 进入测试，大任务比如回答标书或代码迁移，会被拆成多个线程并行跑。OpenAI 则让 Codex Cloud 用上浏览器和桌面，用来做功能、测功能和复现缺陷，可用预览链接或 SSH 连上，也可以不挂仓库直接在默认环境里开工 [Claude](https://x.com/claudeai/status/2127510153205608636) · [Codex](https://x.com/OpenAIDevs/status/2127535412822659537)

**Qwen-Audio-3.1-Live 上线**：阿里发布全双工实时语音模型，用户语音和助手状态对齐在同一条时间线上，能处理插话和误停，边听边做口译、跟读和工具调用，并可接入自有后端模型和业务 Agent。同一天，Artificial Analysis 的语音榜上，Qwen-Audio-3.1-TTS-Plus 在 Provider Voice 和 Controlled Voice 两个赛道都排第一 [Qwen](https://x.com/Alibaba_Qwen/status/2127335657353969688) · [AA](https://x.com/ArtificialAnlys/status/2127484869722931646)

**谷歌账号锁定，官方说不是 Antigravity 的问题**：Sundar 回应此前开发者主号被停用，确认是自动安全信号触发的临时锁定，不是因为用了 Antigravity，并说已经解开。他写从次日（也就是今天）起会扩大短信验证，让更多人能自己解开，不必干等。文档侧，Google AI Studio 把 Gemini API 的完整参考、OpenAPI 说明和面向 Agent 的 Markdown 版本收到同一处 [Sundar](https://x.com/sundarpichai/status/2127253022636130380) · [AI Studio](https://x.com/GoogleAIStudio/status/2127481942493037009)

今天不是新旗舰模型的发布日，实验室把话说到了控速和加密上。格密码的结果值得看，但先不要理解成加密已经被攻破。用 Cursor 的人要留意 12 月 7 日的 @Build 替换，以及终端里新外壳带来的变化。

---

## 领袖洞察

**宝玉 · 两家都要设门槛，分歧在谁来执行**：他对照 Dario 的长文和 OpenAI 的声明，认为安全讨论已经从原则走到机制，两边的减速办法其实是同一个，先划能力门槛，安全不达标就不许过线。差别是 OpenAI 呼吁各家一起定共同标准，全文没有写由政府监管或立法来执行。Dario 则明确说不能只靠公司自觉，哪怕多数都守规矩，只要有一家不守，公众就要承担风险，所以必须像航空和制药那样写进法律 [宝玉](https://x.com/dotey/status/2127524628121715013)

**Mollick · AI 还是单人工具，公司却是多人组织**：他写公司里常有两三个人用 AI 把效率抬到原来的十倍到一百倍，但没有变成全公司的生产力，反而把协调、培训和权力结构都搅紧了。现在的产品几乎都是一个人配一个 AI，一万名员工就有一万个互不相通的账户，组织优势出不来。他和 Lilach 把「多人」拆成四个象限，按 AI 是队友还是基础设施、是维持现有结构还是改结构来分。实验室现在做的 Slack 里的 Claude Tag 一类，更像把助手塞进频道，它并不真懂层级和谁该做决定 [Mollick](https://x.com/emollick/status/2127528579454107995) · [原文](https://www.oneusefulthing.org/p/the-organizational-ai-gap)

另帖里他说，很多领域里模型还不会自己找出有意思的工作，但只要由有品味、有判断的人来指挥，就能做出很深的东西，这段窗口能持续多久并不清楚 [品味](https://x.com/emollick/status/2127453677564633090)

**Nathan Lambert · 追平并不神秘，难的是把组织能力维持住**：他写 DeepMind 用 Neon 等模型迅速赶上 Opus 5.5，说明做模型不是魔法，不应再默认 Anthropic 有不可撼动的领先。资本和人才很多公司都有，真正难的是把文化和组织能力维持好多年，这一点 Anthropic 目前仍做得最好。按同样逻辑，也不该把 OpenAI 排除在外 [Lambert](https://x.com/natolambert/status/2127377335082955196)

François Chollet 补了一句：AI 进步的副作用，是把黑天鹅拉进了每日预报，长尾正在变厚 [Chollet](https://x.com/fchollet/status/2127542620494987450)

实验室现在比的不只是谁更强，还有谁敢先减速、以及减速由谁来强制。组织这边的缺口也很清楚，单人效率已经窜上去了，多人怎么共事还几乎没被产品化。

---

## AI 原生工作方式

**多人项目正在从口号落到产品**：Claude Projects 把大任务拆成并行线程，Grok Build 把 Projects 收成团队和 Agent 共享上下文的空间，并说这次界面重写就是用这套自己做完的。Mollick 提醒，把模型塞进频道当同事，并不等于它懂组织里的规矩。产品能并行了，怎么分配责任、谁来验收，还得人先想清楚 [Claude](https://x.com/claudeai/status/2127510153205608636) · [Grok 博客](https://grok.com/news/cursor-is-now-grok-build) · [Mollick](https://x.com/emollick/status/2127528579454107995)

**Dex Horthy · 换代模型时，Skills 和说明也要一起重写**：他在一期节目里讲 GPT-6 系列和 Opus 5.5 之后的变化：用三层结构，上面是编排，下面是一群干活的 Agent。每换一代模型，就重写或扔掉旧的 Skill 和 AGENTS.md。他正在从「技能包」转向一整份说明书，并提到在 Factory 上可以同时和 Agent 以及同事协作 [Dex](https://x.com/dexhorthy/status/2127507969290195366)

并行和云端验收会成为默认能力，但组织摩擦不会因此消失。模型换代时，旧提示词和 Skill 可能已经过时，值得当成要维护的资产，而不是写一次就完。

---

## 实践最佳实践

**先让 Agent 自己进浏览器找 UI 问题，默认不要改代码**：Voxyz 把验收收成一个可直接在 Claude Code 里跑的 `/review-ui-code`。它按 1280 和 390 两种宽度打开页面，专门抓代码里看不出来的问题，比如横向滚动、文字被裁、粘性头挡住输入框、按 Tab 看不到焦点。只报告有代码行或截图撑腰的问题，分成阻断、该修和吹毛求疵三档，默认不动你的代码。你说修，它一次改一处，改完再跑同一项检查。他拿一个小模型一遍写出来的租借站点做例子，找出 5 个阻断、13 个该修和 3 个吹毛求疵 [Voxyz](https://x.com/Voxyz_ai/status/2127485964985499741)

**文档先蒸馏成可审计的知识库，再让小模型只读提问**：meng shao 整理 Anthropic 开源的 knowledge-wiki。同一批文档如果每次都从原文搜起，跨文件才能对上的事实就不会沉淀。这套示范把语料读一次，做成带来源的 Markdown 知识库，之后提问不再翻原始文件。评测里，Haiku 查知识库得 91.9 分，单次大约 0.0056 美元；Sonnet 搜原文得 92.8 分，单次大约 0.086 美元，分差不到 1 分，成本大约是十五分之一。构建一次评测平均约 19 美元，按这个对比大约 240 次提问可以回本。查询时不能写入，以免当次猜测变成后来的事实。它更适合文档不常变、问题会反复出现的场景，构建时忙页大约有 5% 的行可能丢掉内容，还要用原文抽查 [meng shao](https://x.com/shao__meng/status/2127209253597519903)

**修线上错误：先复现，人来开 PR，打开后立刻收回推送权限**：同一批示范里的 sentry-autofix，Sentry 一出现新问题就拉起一次会话。Agent 读堆栈，先写会失败的测试复现，再做最小修复。打开 PR 的是宿主，仓库、基线和关闭问题的那一行都不由会话决定。请求打开后立即替换令牌、收回推送权限，凭据不进沙箱，出口默认拒绝。复现不了、原因在仓库之外，或改动会过宽，就停下来说明，不要勉强开请求 [meng shao](https://x.com/shao__meng/status/2127252019870367805)

能直接拿来用的方法，都把验收和写入权拆开。先看、先复现、先对照来源，默认不要让 Agent 直接改生产，或把猜测写进知识库。
