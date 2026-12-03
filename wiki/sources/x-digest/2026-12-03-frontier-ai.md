---
title: "2026-12-03 · 前沿 AI"
title_en: "2026-12-03 · Frontier AI"
description: "当日前沿 AI 动态与实践者方法简报。"
description_en: "Daily frontier AI news and practitioner notes."
date: 2026-12-03
type: frontier-ai
lang: zh-CN
---

## 今日主线
- 谷歌发布 Gemini 4 Live 和 Live Translate，首音延迟降到 0.39 秒，口译等待也几乎减半
- DeepMind 开源 CellGemma，百万级虚拟筛选后，在实验室验证了给抗性肿瘤细胞做 CAR T 增敏
- OpenAI 把包括 Astra 在内的模型重新送进 Grok Build，并和 AWS 一起把网络安全模型与本地部署铺开

---

## 前沿动态

**Gemini 4 Live 把实时语音的延迟压了下来**：谷歌 12 月 2 日发布 Gemini 4 Live 和 Gemini 4 Live Translate。官方写，Live 的首音延迟是 0.39 秒，比 Gemini 3.8 Live 的一秒以上快三倍以上，高思考档在 Tau Voice v2 上从 65.1% 提到 79.6%，可先应一声，再在后台做多步工具调用。开发者可在 AI Studio 和 Gemini Live API 里选用 2000 多种预设音色，还有定制音色复制和主动视频，模型看着摄像头或屏幕，只在有帮助时插话。Live Translate 覆盖 70 多种语言，起始等待从三秒以上降到两秒以内，并加了回声抑制。Live 已进入 Antigravity、Gemini 应用，正在推到 Search，翻译模型在 Translate 和 Meet 上线，智能眼镜预计 12 月 10 日，商务版还要再等 [Sundar](https://x.com/sundarpichai/status/2128176058906399018) · [DeepMind](https://x.com/GoogleDeepMind/status/2128176059686248660) · [展开](https://x.com/GoogleDeepMind/status/2128176062198661539) · [博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)

**CellGemma 开源，实验室里跑通了增敏路径**：DeepMind 和 Gemma 团队 12 月 1 日傍晚发布 CellGemma，基于 Gemma 4 E4B，Apache 2.0 开源，可在单张工作站 GPU 上跑。官方写它在超过 5.64 亿个细胞状态上训练，用来预测细胞对药物、细胞因子、CRISPR 和临床干预的反应。和学术合作方一起，做了超过 100 万次虚拟模拟，覆盖近 2 万个人类基因和 1.5 万种小分子，寻找能提高肿瘤表面抗原 GPNMB 的候选药。后续在 GPNMB 很低或检测不到的甲状腺癌细胞系里验证：若干优先药物提高了 GPNMB，预处理后再与人源 GPNMB CAR T 共培养，可以把肿瘤细胞清除，单用 CAR T 做不到。这是细胞系里的概念验证，不是临床结果。权重已放上 Hugging Face，也可在 Colab 和 AI Studio 试用 [DeepMind](https://x.com/GoogleDeepMind/status/2127810443485851867) · [Sundar](https://x.com/sundarpichai/status/2127810568619012413) · [Demis](https://x.com/demishassabis/status/2127850794989109276) · [博客](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

**OpenAI 模型重新进入 Grok Build**：官方说已和 SpaceX 谈成新协议，包括 Astra 在内的 OpenAI 模型重新回到 Grok Build（原 Cursor）。前一阵模型被撤出过，12 月 1 日品牌切换时只保证原有第三方模型还能用，这次是明确把自家模型送回去 [OpenAI](https://x.com/OpenAI/status/2128275305320399293)

**OpenAI 和 AWS 把网络安全模型与本地部署一起铺开**：12 月 2 日，OpenAI 宣布新模型 GPT-6.2 Cyber，称网络安全能力更强、token 更省，合格客户可经 API、Codex 和 Amazon Bedrock 提前使用，Bedrock 上正式供应还要再等。现在 Bedrock 上先能用的是 Daybreak：Red 是 GPT-6 Cyber，Blue 是 GPT-6 Sol 和 Luna。作为扩大合作的一部分，OpenAI 出资最多 2500 万美元 AWS 积分，面向合格的关键行业客户，官方博客写每人最多 5 万美元，有效期到 2027 年 3 月 31 日，两家还会联合做驻场工程。另一条是 AWS AI Factories：由 AWS 搭建并运维专用基础设施，通过 Bedrock 在客户自己的数据中心跑模型，推理（含提示和回复）留在客户安全边界内，接口和云上 Regions 一样。OpenAI 已官方确认这条路径，AWS 新闻稿标题里同时写了 Anthropic 和 OpenAI [Cyber](https://x.com/OpenAI/status/2127923202923860274) · [Factories](https://x.com/OpenAI/status/2128193948124619259) · [OpenAI 博客](https://openai.com/index/openai-aws-reinvent-2026/)

**Devin 用上独立 GPU，并接入 AWS Transform**：Cognition 说以前在 CPU 上玩游戏大约每秒 1 帧，现在每个会话独占一张 NVIDIA T4，同一套 Minecraft 模组能到 60 帧，可在 Unity、Unreal、Godot 里构建、试玩和发布。独立开发者可申请超过 9000 美元积分，上规模的工作室最高 6.5 万美元。刚还宣布 Devin 进入 AWS Transform：AWS 负责把遗留代码现代化，Devin 接着把它跑到 AWS 生产环境，工程师审查后再决定上线 [GPU](https://x.com/cognition/status/2128179682491486613) · [Indie](https://x.com/cognition/status/2128179689420169619) · [Transform](https://x.com/cognition/status/2128278587392262504)

**NVIDIA 预告 Nemotron 4 Super**：在华盛顿 GTC 上，官方介绍 Nemotron 4，说能支撑跑几天、很快到几周的长程编程 Agent。面向编程和企业 Agent 的 Nemotron 4 Super 预计 2027 年初推出，并强调开放模型可按自有数据定制、在自有基础设施上跑 [NVIDIA](https://x.com/nvidia/status/2127886337613427117) · [NVIDIAAI](https://x.com/NVIDIAAI/status/2127873158245998930)

另外，OpenAI 的 dots 已向 ChatGPT Plus、Pro 和 Business 开放 [OpenAIDevs](https://x.com/OpenAIDevs/status/2128148539834544387)

今天的发布很密集，但重心不在再推一个通用旗舰，而在把已有模型送进更低延迟的语音、更靠近实验室的科学工具，以及更靠近客户机房和现有编辑器的地方。Grok Build 重新接上 OpenAI，对每天用这套工具的人是最直接的变化。

---

## 领袖洞察

**Chollet · 以后拉开差距的不是阶层，是还肯自己想的人**：他问，当 AI 帮忙帮到「让它替你想」成了最省事的路，未来的分野会落在能动性上。一边是用 AI 绕过自己动手，一边是明明不必亲力亲为，仍守住那些会改变自己的过程。他的看法是，学习、艺术和运动一样，过程本身就有价值，人会被自己坚持亲自做的事定义 [Chollet](https://x.com/fchollet/status/2127844083020509326)

另帖里他用 AlphaFold 和写脚本解数独作比：如果系统还没有认知自主，问题的目标、动机和前提主要仍由人把握，那它就是手里的工具，把问题解掉的仍是人 [工具](https://x.com/fchollet/status/2127878358855999952)

**Noam Brown · 人类水平不是上限**：他写，很多人以为大模型只在人类数据上训练，就只能模仿或内插人类表现。实际情况不是这样，数学上已经看得很清楚 [Noam](https://x.com/polynoamial/status/2127818010006290451)

**Mollick · 又到了「这一周某家好像落后，所以没戏了」的轮回**：他问，现在是不是又在重复「按 X 上的体感，Anthropic、OpenAI 或谷歌稍微落后，于是这家要完」这套叙事。他说这个循环已经隔几个月就来一次，持续好几年了 [Mollick](https://x.com/emollick/status/2128043088002122089)

**Levie · Agent 会比人多处理、多写出两个数量级的内容**：Box 发布季度财报时，他写过去一年的模型进展，已让他们确信 AI 会改写各行各业的大部分工作。过去企业内容的价值受限于人能写、能改、能读多少，Agent 让它按机器速度运转，他判断 Agent 处理和生成的数据会到人的 100 倍，Box 要做的是把内容管住、接进各种外部 Agent，并在「用 Agent 的远多于人」的环境里保护数据 [Levie](https://x.com/levie/status/2127974157589860732)

**Anthropic · 和幸福感更相关的是怎么用，不是用多少**：官方做了付费观察研究，3 月调查约 2000 名 Claude 用户的生活满意度、能力感、关系和自我认知，9 月回访约 624 人，并对照他们的实际使用。结论是用得多不多，几乎说不清和幸福感的关系，更相关的是用得是否有意识。六个月里能力感有小幅下降，在 18 到 24 岁、也是有意识使用最少的一组里最明显。官方自己写，关联幅度不大，而且是观察研究，不能推论因果 [Anthropic](https://x.com/AnthropicAI/status/2128191064435802542) · [论文页](https://www.anthropic.com/research/wellbeing-ai-use)

模型变强之后，真正稀缺的更像是判断和自我要求。Chollet 说的是个人，Levie 说的是组织里会多出来的海量内容，Anthropic 的调查则提醒，用得勤并不自动等于用得好。

---

## AI 原生工作方式

**Rauch · Agent 要从「一人一助手」改成可横向扩展的系统**：他发文《The mainframe era of AI is ending》，把早期云计算从大型机转向一堆可容错商用机器的过程，类比到今天的 Agent。第一阶段是工程师和 Agent 大致一对一，Jira、GitHub Issues、Linear 和 Slack 就够用。下一阶段是 Agent 和 Agent 协作、人在旁边审计，需要全局状态，不然同一件事会被不同 Agent 重复做三四遍。Vercel 为此做了 Board，官方把它比作 Agent 工作的 Redux 或 etcd，不绑死某一种 harness，一个 Agent 挂了，另一个可以接上。文章也提醒，大规模协同既能做出大成果，也会放大误用，所以这块治理要握在自己手里 [Rauch](https://x.com/rauchg/status/2127907745345229302)

**宝玉 · 不再靠「看」代码做审查，改成先审设计、再验收结果**：他写，Coding Agent 出现之前，审查会先想清楚问题和自己的做法，再对照实现。但很多看起来没问题的代码，进了测试环境仍会炸，因为不少问题只有跑起来才暴露。不带运行环境的审查（他点名 GitHub Copilot 那类）往往只能挑鸡毛蒜皮。他现在的做法是：复杂功能先让 Agent 写设计文档，自己看，必要时换另一个模型再审一眼；做完后新开对话，把功能说明和设计文档交给它，在本机用 Computer Use 或 Browser Use 真跑一遍，并要截图、录像或报告作证据，有问题再修。安全、成本相关的才回头做更细的代码审查 [宝玉](https://x.com/dotey/status/2128204210994925990)

**Voxyz · 生成速度超过人能看代码时，瓶颈变成「证明它能跑」**：他写，他们能做到每人每天合入上百个 PR、不再通读代码，关键是全力投入无头端到端测试，并用数字孪生模拟 Stripe、Slack、Gmail 等上百个外部服务，测试时只替换 base URL。单元测试在他看来大多没用了，当前模型很少在局部逻辑上写错，反而一重构就碎，Agent 把时间耗在修测试上。他建议写进 AGENTS.md：写完代码后不要再补单元测试，尽量只用 E2E 验证复杂功能，并在测试结束时留下可重复核对的产物 [Voxyz](https://x.com/Voxyz_ai/status/2128111953633566855)

人和 Agent 的分工在往两头走：设计、品味和治理留在人这边，执行和验收集中到能真跑环境的 Agent。Rauch 补的是再往上的一层，人不够盯的时候，要有一块共享的任务板来做协调和容错。

---

## 实践方法

**Voxyz 整理了 7 个不那么显眼的 Claude Code 用法**：`/schedule` 是云端定时任务，笔记本合上也会跑；`/btw` 可在干活时问旁路问题，不打断也不进对话历史；1M 上下文的模型现在默认接近 40 万 token 才自动压缩，把 `/autocompact` 设到 20 万可以更早压缩、少烧 token；`/loop` 只在会话开着时循环；空输入连按两次 Esc 可回退代码和对话；空输入按 `?` 看快捷键；回复后按 Tab 或右方向键可接受灰色的下一句建议。他另写过一条路线图提示词，核心是假设构建成本降到十分之一，但审查、用户注意力和决策流程不变，让模型重写路线图，并把工期先除以 30，再区分真正的约束、继承来的约束和验证缺口 [功能](https://x.com/Voxyz_ai/status/2128232759021674605) · [提示词](https://x.com/Voxyz_ai/status/2128134593307988005)

**宝玉转述 Erwin：Claude Code 和 Codex 同改一个仓库，先把车间搭好**：场景是一个写后端、一个写前端，容易抢同一文件或同一端口，分开看都对，合起来跑不起来。文章把关键收成：代码交给程序，怎么干交给模型；先做 ACP 驱动、worktree 隔离和流程关卡，沙箱等团队大了再加 [宝玉](https://x.com/dotey/status/2128218433359606181)

**小墨用 GitHub 官方 MCP 同步 Gemini 和 Antigravity**：在 Gemini 的 MCP 连接器里添加 GitHub 官方远程 MCP，完成 OAuth，AGY 关联同一仓库，两边就能读写同一份项目或文档，也可以分别用两边的额度。他测过 Gemini 自带的 GitHub 绑定有 bug，所以改走官方 MCP。坑是长时间不用时，要主动调一次 MCP，让它重新进上下文 [小墨](https://x.com/xiaomovps/status/2128118234775769425)

**meng shao 提醒 Advent of Claude 2026 已开张**：Anthropic 的 Ado Kukic 去年连续 31 天分享 Claude Code 技巧，今年扩成每天三条，覆盖 Claude 生态、Claude Code 和平台，31 天共 93 则。首日三条的共同指向是：把循环和编排从模型上下文里搬出去，对话里只留最终答案 [meng shao](https://x.com/shao__meng/status/2128117872950157731)

Hamel 还提出一个该被问的问题：做基准测试的人如果同时还卖用于刷分的数据、环境和咨询，该不该披露利益冲突 [Hamel](https://x.com/HamelHusain/status/2128186312390042003)

能直接拿走的很具体：审查改成设计和真机验收，测试改成可重复的端到端，多 Agent 先用 worktree 隔开，工具之间用一个共同仓库对齐。这些都不依赖再等一个更强的模型。
