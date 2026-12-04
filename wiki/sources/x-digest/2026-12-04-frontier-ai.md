---
title: "2026-12-04 · 前沿 AI"
title_en: "2026-12-04 · Frontier AI"
description: "当日前沿 AI 动态与实践者方法简报。"
description_en: "Daily frontier AI news and practitioner notes."
date: 2026-12-04
type: frontier-ai
lang: zh-CN
---

## 今日主线
八家公司一起呼吁尽快迁到后量子密码，Cloudflare 把完成期限从 2029 提前到 2027，CEO 说被简报过、细节还不能全说，但已经不是演习
MiniMax 发布 M4：2.74 万亿总参数、每 token 激活 660 亿、100 万上下文，API 定价每百万 token 输入 0.8 美元、输出 3.1 美元，权重稍后开放
谷歌放出面向医疗的开源模型 MedGemma 2，Claude 上了 Apple Watch，美国 Pro / Max / Ultra 的理财功能也推到了全量 beta

## 前沿动态
- MiniMax 官方发布 M4：原生多模态 MoE，2.74T / 66B 激活 / 1M 上下文，已上 API、M Plan 和 MiniMax Code，定价 $0.8 / $3.1、约 100 TPS，权重稍后开放。官方称新注意力 MSA2 把每 token 的 KV 需求降到上代的四分之一，再配合 MFlashKV 把大部分缓存放到 SSD，降低对 HBM 的依赖，可在华为 950DT 和平头哥 Zhenwu M890 超节点上跑。官方还写，在 100 TPS 时，950DT 上的 M4 吞吐是 GB300 上 Kimi K3.1 的 3 倍（Kimi 数据引自 SemiAnalysis），而 950DT 的 HBM 只有 GB300 的一半、算力约 13%。强化学习用了约预训练算力的 20%。这些能力对比主要来自官方自己的评测，权重还没放，独立验证还要等。[原帖](https://x.com/MiniMax_AI/status/2128508504067436763) [技术博客](https://www.minimax.io/blog/m4)
- 谷歌发布 MedGemma 2，基于 Gemma 4 的开源医疗模型，从问答走到带工具的工作流：可查授权病历、写临床评分代码、引用可核验的指南。两种规格：26B MoE（每 token 激活 4B，面向医院服务器和私有云，16-bit 可跑在单张 80GB+ GPU）和 E4B（面向手机和离线工作站）。官方写前代下载超过 1000 万次，强调要有临床把关，不是直接拿来看病。[DeepMind](https://x.com/GoogleDeepMind/status/2128536778009108496) [Pichai](https://x.com/sundarpichai/status/2128536733155479702) [研究博客](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)
- Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 八家联合声明，支持美国政府把系统迁到 NIST 后量子密码标准，并尽快加速。Cloudflare CEO Matthew Prince 说他们被简报过、事情很大、细节还不能全说，更宜称作 post-AI 标准。稍后他又说研究人员处理得比较克制，技术公开前还有窗口，但已不是演习。Cloudflare 把全面完成期限从 2029 提前到 2027，关键系统争取一季度末到位。公司博客引用 NSA、CISA、ONCD 的判断：新发现会影响现有部分密码，但目前还不是眼前的全面威胁。[Anthropic](https://x.com/AnthropicAI/status/2128328091781226844) [Prince](https://x.com/eastdakota/status/2128329678633287903) [期限](https://x.com/eastdakota/status/2128489246545867062) [Cloudflare 博客](https://blog.cloudflare.com/project-quantum-leap/)
- Claude 上了 Apple Watch：可在手腕上开语音对话，或接着最近一次聊，所有套餐都能用，更新 iPhone 上的 Claude 应用即可。[原帖](https://x.com/claudeai/status/2128507514912407674)
- Claude 的 Personal Finance 已在美国对全部 Pro、Max、Ultra 用户开放 beta。[原帖](https://x.com/claudeai/status/2128554320027066723)
- OpenAI Foundation 拿出 1 亿美元做 Frontier for All，帮非营利组织补技术人才、灵活资金和上手指导，非营利可自选工具。同期开放首批 Fellows 申请：为期两年的驻场 AI 工程师，已邀请 30 家机构接待第一批。[OpenAI](https://x.com/OpenAI/status/2128580034936087028) [Foundation](https://x.com/FoundationOAI/status/2128536043704185020)
- OpenAI 发文谈如何衡量对齐：固定任务评测、训练和内部部署中的监控、对抗审计，三件套各有缺口，合在一起才更有把握决定何时发布。它还写，能力往前走时，上一代的对齐证据往往不够用下一代。[原帖](https://x.com/OpenAI/status/2128551052429635794)
- Gemini API 预览了 system_input：会话中途可追加系统指令，或增删函数工具，而不打掉 prompt cache，已覆盖全部 Gemini 4，走 Interactions API。[原帖](https://x.com/googledevs/status/2128581479903154540)
- OpenClaw 更新 ShellBench：新加 7 个模型，现为 19 个模型、5 套 harness、84600 次尝试。日常任务仍然很难，GPT-6 Astra 以 62.5% 领先，Claude Fable 5.2 和 GPT-6.1 Sol 差不到 1 分，Gemini Carbon 紧随其后。[原帖](https://x.com/openclaw/status/2128539116946276458)

## AI 原生工作方式
- Guillermo Rauch 写了一篇现场指南，把这场密码风波拆成网站、数据、认证、加密货币四块，并开源了检测站点是否后量子就绪的工具。他的判断是：人还在风暴眼里，不是眼前全面崩盘。美国机构的原话是新发现会影响部分在用密码，但还不是立即的广泛威胁。重点落在 256 位椭圆曲线（P-256、X25519、Ed25519），不是所有加密一齐失效。浏览器和 CDN 的流量加密很多已上混合后量子密钥交换，证书身份仍是经典算法，盘中 AES-256 大体还站得住，团队现在该盘的是 PKI、SSH、固件和 KMS 这些长期信任根。Vercel CDN 也在试验 P-384 证书，配合已有的 X25519MLKEM768。[文章](https://x.com/rauchg/status/2128588951602811012) [P-384](https://x.com/rauchg/status/2128619417483592118)
- Mitchell Hashimoto 公开了 Rex：让世界上任意一台机器用起来像 localhost。客户端目前是 macOS / iOS，Windows / Linux 还在测试，服务端支持 Linux、FreeBSD、Windows。[原帖](https://x.com/mitchellh/status/2128542537535365125)
- 李理写了一组给 Agent 用的远程调度思路：人用的远程是「一个人连 n 台电脑」，他做的 agent-remote-use 是「多台设备上的多个 Agent 去抢 Computer、浏览器和手机」，负责发工牌、排班、传文件、记操作账。他的信念很朴素：屏幕上看得见的数据就有办法拿到，人能点的操作 Agent 就能做。只有一台电脑不必装。[文章](https://x.com/bylixing/status/2128428897494876391)
- system_input 对跑长会话的 Gemini agent 很实际：规则和工具列表可以中途改，cache 还在。官方帖没有展开限制，开发者讨论里提到增删目前只覆盖函数工具、还不包括 MCP 服务端工具，并且仍是预览。[原帖](https://x.com/googledevs/status/2128581479903154540)

## 观点与洞察
- Ethan Mollick 转述 Cloudflare CEO 的帖，认为此前传闻的密码分析突破「看来是真的」。他随后写，AI 网络攻防眼下比最糟剧本更有秩序：Anthropic 把 Mythos 说得很重，推动了政府行动，闭源模型上的网络工作也压了风险，这次密码声明又赶在造成实际伤害之前，先走一步算一步。[传闻](https://x.com/emollick/status/2128365233479573748) [秩序](https://x.com/emollick/status/2128372737324249281)
- Aaron Levie 说，每家企业都该把这件事当成即将到来的大事，是时候迁到后量子了。[原帖](https://x.com/levie/status/2128393047834816869)
- François Chollet 说听好几个人讲，BTC 大概要完，「靠算力生，也会因算力死」。这是他转述的判断，不是已证实的崩盘结论，跟这场后量子讨论绑在一起看就行。[原帖](https://x.com/fchollet/status/2128435582850457855)
- Nathan Lambert 对 MiniMax 持保留态度：他们在头部开源实验室里，刷榜的名声比别人更重一些，希望这次分数是真的。[原帖](https://x.com/natolambert/status/2128622834083627300)

## 实践方法
- Vox 给了一段可直接贴进 Claude Code 的只读盘点提示：把项目里依赖 RSA、ECC 或 Diffie-Hellman 的代码、配置、依赖、密钥和证书都列出来，标上文件行号、保护对象、后量子替换（ML-KEM 或 ML-DSA），以及现在就换还是等库，优先长期秘密，顺手标出 SHA-1、MD5 和 AES-128。[原帖](https://x.com/Voxyz_ai/status/2128375843487408461)
- 他还整理了 11 条可追加到提示词末尾的界面规则，用来让 Claude Code 或 Codex 一次出看起来像样的网站，比如去掉装饰标签和多余按钮、标题不用斜体、正文和标题各用一种字体、字号和字重收敛、大标题收紧字距和行距、避免标题最后一行只剩一个词、区块之间留足空白、用高质量实拍图。[原帖](https://x.com/Voxyz_ai/status/2128595139673145759)
- Hamel Husain 转述 xeophon 审计基准超过 1 万小时后最常见的错误：评分器没和模型隔离，模型可能改写评分器；用了被阉割或不适合该模型的 harness；为防查答案而锁死或限制联网。他提醒这些最近还出现在流行基准里。[原帖](https://x.com/HamelHusain/status/2128552523883852268)
- 宝玉把 Lauren 列的 12 个词拆开讲，并给了能直接对 AI 说的需求：游戏手感里的 coyote time、hitstop、impact frame，界面里的感知延迟、乐观更新、优雅降级、渐进披露、信息气味，系统里的活性、无死锁、线性一致性、空真。他的结论是：好体验多半早就有了名字，叫得出名字，才要得到。[原帖](https://x.com/dotey/status/2128597439124746602)
- 小墨拿 Gemini 4 Carbon 配 Antigravity，和 Claude Opus 5.5 复刻同一支视频，观感差很大。他的判断是：模型本身说明不了全部问题，Claude 会主动调用本机其他模型和 MCP，谷歌这边更闷在自己的 harness 里用代码硬生成。[原帖](https://x.com/xiaomovps/status/2128441533703827871)
- vista8 也觉得 Opus 5.5 仍比 Gemini 4 Neon 干活快很多，Neon 还常犯低级错误、要不少微操，一个像自动挡，一个像手动挡。[原帖](https://x.com/vista8/status/2128525450951668142)
- 李理用 MiniMax M4 跑了几个真实历史 Bug 盲测：比 M3.1-Flash 的代码深度是质变，性格像慢热、偏强迫的高级工程师，严谨、适合 review、也容易过度设计，风格接近 GPT，tps 约 130。[原帖](https://x.com/bylixing/status/2128524646027071955)

## 小工具
- 枫影（lxfater）介绍 Forma：用 Rust 重写无头 Blender，体积从 953MB 压到不到 2MB，声明式 Forma-Pipe 语法替代冗长 Python 脚本。他转述官方对 12 个模型、对比无头 Blender 5.3 的实测：冷启动导出快 77 倍，输出 token 平均省 3.5 倍、最高 15.5 倍，通过率从 79.1% 提到 95.5%，4 个 MCP 工具合计约 789 token，还能四视角预览让模型自检。零件、3D 打印和工程图更顺手，影视级材质渲染仍要回到 Blender。[原帖](https://x.com/lxfater/status/2128425258000454011)

## 今日收束
今天最硬的一条不是又发了一个模型，而是密码迁移被提前了。八家一起发声，Cloudflare 把工期砍了两年，但官方和 Rauch 都说不是眼前全面崩盘，该立刻盘的是长期密钥、证书、SSH 这些信任根，网站流量加密很多已经在过渡。
MiniMax M4 把「在更紧的显存和更多样的芯片上，把智能做上去」摆到台面上，价格也够猛，不过权重要晚些才放，Lambert 的保留值得记一笔，先别把官方榜分当成定论。
日常任务这边，Astra 领先也才 62.5%，前几名差不到 1 分，套件和验收往往比再换一个旗舰更要紧。
