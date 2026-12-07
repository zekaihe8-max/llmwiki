---
title: "2026-12-07 · 前沿 AI"
title_en: "2026-12-07 · Frontier AI"
description: "当日前沿 AI 动态与实践者方法简报。"
description_en: "Daily frontier AI news and practitioner notes."
date: 2026-12-07
type: frontier-ai
lang: zh-CN
---

## 今日主线
Anthropic 首席科学家 Jared Kaplan 公开自家预训练损失曲线，回应 OpenAI 用损失给前沿设限的提议，并指出只看损失会漏掉强化学习带来的能力，还可能把实验室推向更多 RL
Sundar 说 Gemini 4 Neon 上线两周，API 累计 token 已破 100 万亿，比以往任何模型都快 50%，Antigravity 日活涨超 60%，Ultra 付费订阅自 Gemini 4 发布以来翻了一倍多
Artificial Analysis 给 MiniMax M4 打出 Intelligence Index 47 分，与 Kimi K3.1 Pro 持平，单任务成本不到一半

周五晚选已写过千问 Qwen4-35B-A3B 开源，周六晚选已写过 OpenAI 与 Anthropic 的加密联合声明，这里不再展开

## 前沿动态
- Anthropic 首席科学家 Jared Kaplan 发文《Measuring model capabilities for pacing the frontier》，并公开 Anthropic 的预训练损失曲线，回应 OpenAI 首席科学家 Jakub Pachocki（@merettm）上月提出的做法：用损失和其他指标设「共同上限」，理解与监控跟得上再往前走。两家各自在自己的代码库上测损失，绝对高度不能横比，但两边已发布的最强模型，在 Anthropic 内部版 ECI（AECI）上大约都落在 10 分以内。Kaplan 认为损失是很好的研究工具，单独拿来设限有三个问题：它几乎看不到强化学习带来的能力跃迁，容易被合理的训练选择「做差」而不伤最终模型，而且只限制预训练会倒逼实验室去做更多 RL。他举的例子很硬：GPT-4o 和 o1 的损失都大约是 0.904，o3 只降到 0.902，但 AECI 从 127 升到 142.5 再升到 149；GPT-4.5 损失更低（约 0.876），AECI 却只有 137。Claude 3.5、3.6、3.7 Sonnet 的预训练损失几乎一样，AECI 分别是 130、133、140。文中还写，今年发布的多数 Claude，包括一些把能力边界往前推的模型，训练计算量都不到 1e26 FLOPs，不少还明显更低。METR 的估计是，2026 年初以来 OpenAI 的损失下降速度大约加快了 4 到 10 倍，ECI 却没有相应加速。他的判断是，就目前看到的证据，能力更多来自预训练、少做 RL，对齐上可能更稳一些，因此不赞成把节奏主要绑在损失上，更稳妥的是几项指标一起看，再加上能进实验室实测的嵌入式评估方。注意，Claude 用的是内部最佳设置，OpenAI 用的是公开设置，两条 AECI 线不能当成同一把尺子。[原帖](https://x.com/AnthropicAI/status/2128932614069444731) [研究博客](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) [Pachocki 原文](https://x.com/merettm/status/2124549218995949967)
- 谷歌 CEO Sundar Pichai 说，Gemini 4 Neon 发布两周，API 累计 token 已突破 100 万亿，达到这一量级比以往任何模型都快 50%；Antigravity 日活涨了 60% 以上，而且还在涨。自 Gemini 4 发布以来，Google AI Ultra 付费订阅翻了一倍多，Gemini 应用用量也创了新高。[原帖](https://x.com/sundarpichai/status/2129009868380279120) [Logan](https://x.com/OfficialLoganK/status/2129011456029122582)
- Gemini API 上线即时配额档位升级，方便把 Neon 用量往上加；Logan 还说缓存做了改进，很多情况下命中率提高超过 10%。Gemini 4 Neon 也开始在搜索里面向 Google AI Pro 和 Ultra 全球推开，可在 AI Mode 的模型下拉里选用，处理更绕、更多步的问题。[配额](https://x.com/OfficialLoganK/status/2128985771411673205) [搜索](https://x.com/Google/status/2128672364518887798)
- Artificial Analysis 给 MiniMax M4 的独立分数出来了：Intelligence Index 最高思考档 47 分，比 M3 的 19 分高 28 分，与 Kimi K3.1 Pro 并列他们评过的中国实验室最高分，单任务成本 1.74 美元，Kimi 是 3.68 美元。仓库代码 FrontierCode-AA 2.0 上 M4 是 33%，高于 GLM-5.4 的 28%、Qwen4 Max 的 26% 和 Kimi 的 25%；终端任务上 M4 从 M3 的 2% 提到 Terminal-Bench 4.1 的 56%、Terminal-Bench-Science 的 43%，Kimi 在 Terminal-Bench 4.1 仍领先，是 68%。知识幻觉率从 91% 降到 42%，但答题覆盖从 98% 降到 67%，准确率从 45% 略降到 41%。权重仍未开放，官方说要等内部和第三方安全评估。[评测](https://x.com/ArtificialAnlys/status/2128949346867843393)
- 同一天 Artificial Analysis 还评了智谱 GLM-5.4，称这是新旗舰，增加了图像和视频输入，API 已上线，权重暂未开放。Intelligence Index 最高思考档 42 分，比 GLM-5.3 的 32 分高 10 分，夹在 Qwen4 Max（xhigh，43）和 Step 5（40）之间。规格写的是 750B Loop Transformer、100 万上下文，定价每百万 token 输入 1.40 美元、缓存 0.26 美元、输出 4.40 美元。带图的两项评测几乎翻倍：HLE-Diamond 从 18% 到 37%，GDP.pdf 从 11% 到 22%；物理 CritPt v2 困难子集 52%，FrontierCode-AA 2.0 为 28%。幻觉率从 39% 降到 12%，但答题覆盖从 60% 降到 36%，准确率从 32% 降到 26%，单任务成本几乎没变（5.08 美元对 5.01 美元）。我这边没有搜到智谱官方账号的原帖，细节以 AA 这篇为准。[评测](https://x.com/ArtificialAnlys/status/2128925339179221033)

## 观察与洞见
- Ethan Mollick 提醒，别按「今天刚好够用的最便宜模型」去锁死方案。他摆了两条曲线：智力不只是答案更聪明，还会降低错误率，长任务里错误会放大，小幅提升准确和判断就能带来很大结果差；Epoch 估计，同等表现下每季度成本大约下降 47%，大约相当于一年降到原来的十三分之一，Anthropic 也提到更强模型可以调度更便宜的模型、在不明显掉表现的前提下省钱。组织和流程本身还在变，把今天的性价比外推到明年，容易变成当年那个只为单一编码流程绑死 Llama 4 的团队。[原帖](https://x.com/emollick/status/2129636554201022496)
- 他转述 defensesindepth.bio 的估算：数学领域过去半年的发现速度已经越过 Dario 那条线（Dario 曾说 5 到 10 年走完 50 到 100 年的科学进步），这半年大约相当于 25 年的进度，或 10 到 30 亿美元的数学家时间。这是一篇外部估算，不是实验室官方数字。[原帖](https://x.com/emollick/status/2129448409635406039) [原文](https://defensesindepth.bio/quantifying-the-mathocalypse/)
- 他对谷歌产品的体感是，各处混用了不同代际、不同 harness、而且常常不标明是哪款模型，用户在某个角落碰到的可能是 Gemini 3 Flash 或旧版 Gemini Live，反而看不到前沿。另一边，谷歌和 Meta 证明了自己拥有前沿模型的好处：不只是能力更强，组织也更敢拿自己的 AI 去做会动摇现有业务的尝试，比如 Muse 动到信息流，Gemini 动到搜索。[混用](https://x.com/emollick/status/2129415167314370846) [自有模型](https://x.com/emollick/status/2129402605357150270)
- François Chollet 认为，Agent 提高效率的首要方式，不是替你把活干完，而是把每个重要决定都变成可以立刻做的实验。你能想到的测试，现在离一个提示词的距离，一年前还做不到这种系统性试错。[原帖](https://x.com/fchollet/status/2129685026321400168)

## 工作方式
- Guillermo Rauch 说本地 Agent 和云端 Agent 不是二选一，应该到处都是 Agent。他推的 Vercel Board 用来在本地、云和混合环境里协调工作，不绑死某一套 harness 或模型，也可以用自己已有的订阅。他的判断是，不会只剩一个 Agent、一个模型或一座工厂。[原帖](https://x.com/rauchg/status/2129681590657888542)
- 他把验证环写得很具体：fx.sh 每次发版大约要跑 3 万项校验，其中核心测试已经超过 2 万项。验证越强，Agent 就能越快合 PR，产品也越稳，这是会复利的投入。[原帖](https://x.com/rauchg/status/2129406860239520128)
- Peter Steinberger 发现最新一代模型已经不太需要他以前写的那些 CLI 了，直接打开 SQLite 就能查，又是一次 Bitter Lesson。[原帖](https://x.com/steipete/status/2129344796506657146)
- meng shao 整理了 Port 创始人 Zohar Einy 和 Grok Bot 工程师 poteto 围绕「软件工厂」的争论。poteto 把集中工厂比成计划经济，更愿押个人卓越：先改代码库和接口，再叠 lint、类型和测试，然后是运行时与形式化验证，最后才少用规则、Skills 和 AGENTS.md；重复犯错时优先写成可执行检查，而不是再堆一句提示。她在演讲里提到，一个月大约 1.1 万个 PR，回退率约 0.5%，并总结「工程师不想要集中工厂，CTO 想要」。Zohar 认可个人发挥，但反对把编码 Agent 发给所有人再鼓励各自搭工厂，主张把 Agent、Skills 和 MCP 收成组织级共享基建，先防重复和标准失守。旁观者有人提出折中：中心化只做检查、权限和账单，执行方式留给个人。[原帖](https://x.com/shao__meng/status/2129721255977005140)
- 向阳乔木说，现在做 Mac 应用会习惯性加上 CLI，这样任意 Agent 都能调用，不必打开软件，也方便接进各种工作流，比如让 Rockshot 的命令行去截 Antigravity 的操作并加上边框。[原帖](https://x.com/vista8/status/2129719382154867012)
- Lenny Rachitsky 做了一期 Forward Deployed Engineer 深访，把 FDE 称作眼下增长最快的技术岗位之一，并和 Serval 的创始 FDE 聊了这项工作到底做什么、为什么需求起来，以及为什么有人觉得它对产品经理也是一条值得考虑的路。[原帖](https://x.com/lennysan/status/2129624145013133504)

## 实践方法
- Vox 把一套可复制的全自动编码流水线写成了长文，338 个收藏。协调器用 Opus 5.5 xhigh，只分活、收结果、合并和提问，不改产品代码；前端用 Opus，后端和日常审查用 GPT-6.2 Sol，Astra 只做只读：开工前给 PLAN.md 找漏洞并锁死验收标准，涉及钱、登录、隐私、迁移或删除的改动再加审一轮。先让 Opus 写需求，再交给 Astra 挑矛盾，验收标准逐条写进仓库根目录的 PLAN.md。审查发现要打分：发生频率和严重程度各 1 到 10，乘积低于 15 的只建 issue 不改（钱、隐私、登录且严重程度 8 以上仍要改）；两轮之后不再接受新建议，第三轮必须指出挡住合并的具体问题。他一开始把门槛设在 5，两天里 20 个 PR 中有 6 个审了四五轮，有个只想改一处重试的 PR 膨胀到 +918 行。角色分在独立 worktree 里并行，做完必须在交接文件末行写 READY，因为完成通知有时会晚 37 分钟，协调器重启过一次还拖了 2 小时 10 分钟。在真实项目的审查测试集上，Sol 能找出 84% 的问题，Astra 是 96%，但 Astra 慢一倍、贵四倍，日常审查不必全上最贵模型。人只在上线前做最终签字，生产推送、改线上库、涉及钱的操作，测试过了也必须先问。[原帖](https://x.com/Voxyz_ai/status/2129561525043990607) [文章](https://x.com/i/article/2129517120643817473)
- 他还往 CLAUDE.md 里加了一条：「假装我没有手脚。」网页上的点击、填表和登录都由 Agent 做，只有指纹、二次验证码或支付确认才能来叫人，「需要登录」「点不了」「请打开这个页面」都不算卡住。写 Skill 时他把固定步骤从段落里抽成真正的脚本，只留目标、完成标准、约束和判断准则，避免每次让前沿模型在脑子里跑一遍流程。[无手脚](https://x.com/Voxyz_ai/status/2129652096118984715) [Skill](https://x.com/Voxyz_ai/status/2129335014748004379)
- Dex Horthy 谈软件工厂时强调：现有数据说明模型还难以长期维护一个代码库，所以系统理解得留在人这边；开工前花 30 分钟做计划，能省掉审查时的数小时，但也不要过度规划，有些事只有碰到代码和问题本身才能决定。[原帖](https://x.com/dexhorthy/status/2129689840921006381)
- 小墨发现 Antigravity 应用默认上下文是 512K，切到 AGY CLI 则是 1M。CLI 更适合长仓库任务，但要先配好权限，否则会反复弹窗：在 CLI 里用 /permissions，或到 `~/.gemini/antigravity-cli/settings.json` 里把 git status、ls、cat、diff 这类只读命令放进 allow，把 git push 和改 .env 留给 ask 或 deny。官方还支持用 statusLine 脚本把模型、思考档、上下文和额度倒计时显示在状态栏。[原帖](https://x.com/xiaomovps/status/2129550170119377026)

## 今日判断
预训练损失适合拿来对照进度，但不适合单独当成设限尺子，Kaplan 把「只看损失会漏掉 RL，还可能把人推向更多 RL」讲得很清楚。Neon 已经从发模型走到搜索和即时提配额，用量起来很快。编码这边比较能直接抄的，还是先把验收和验证写进文件，再让 Agent 并行，人只在上线和钱相关的地方点头。
