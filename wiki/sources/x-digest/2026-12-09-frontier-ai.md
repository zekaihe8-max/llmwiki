---
title: "2026-12-09 · 前沿 AI"
title_en: "2026-12-09 · Frontier AI"
description: "当日前沿 AI 动态与实践者方法简报。"
description_en: "Daily frontier AI news and practitioner notes."
date: 2026-12-09
type: frontier-ai
lang: zh-CN
---
覆盖北京时间 12 月 8 日早上到 12 月 9 日早上

## 一、前沿动态

- **Google DeepMind** 发布图像模型 Nano Banana 3，重点不是重新出图，而是精确改图：点一下或用文字只改画面里的一个物体，能拆成可编辑图层，直接出透明背景，多轮编辑保持角色一致，还能指定色号和字体。Sundar Pichai 说正在推到 Gemini App 和搜索，Pro 和 Ultra 可在 AI Studio、Flow 使用 https://x.com/GoogleDeepMind/status/2130347348953845824 https://x.com/sundarpichai/status/2130354457565421885
- **宝玉** 整理了规格：Gemini App 免费用户也能用，只是额度更少；开发者 API 价格和上一代 Nano Banana 2.1 相同，新增 8K，模型名 gemini-nano-banana-3。同一代还把视觉感知做进去，用提示词就能做分割、深度和表面法线，分割测试多项领先 SAM 系列，但更慢、单张更贵 https://x.com/dotey/status/2130369392919900410 https://x.com/dotey/status/2130438265517830420
- **OpenAI** 说微软修补了 Windows 上 .NET Framework 的一个严重漏洞，发现方 Searchlight Cyber 用的是 Codex 和 OpenAI 的 Daybreak 模型，由 OpenAI 协调响应。双方还用 Codex 追踪这个漏洞在 Exchange 和 SharePoint 里能造成什么影响，实验室验证后报告给微软 https://x.com/OpenAI/status/2130429982266843333
- **Dario Amodei** 说本周开始出现州一级 AI 安全法案，预计下个月国会会有认真推进。加州公布了 ASSURE Act、Keep Human Control of AI Act 等，他表示现在对具体法案表态还早，但会尽量和他文章里的五项原则一致。他点到的正面点包括：多项法案把前沿算力门槛从 10^26 降到 10^25，堵住像 Opus 5.5 不受监管的漏洞，同时配有每年 10 亿美元的支出或收入门槛，多数创业公司仍豁免；有的写入派驻评估员、加强吹哨人保护、不替 AI 公司免除责任、给用 AI 改进 AI 设等待期，以及可以阻止发布并要求公开脱敏风险报告。他也担心有些条款会带来不当激励 https://x.com/DarioAmodei/status/2130409054237298715
- **Anthropic** 说研究星系的博士生 Nolan Koblischke 用 Claude，在公开望远镜数据里找到一颗新的矮行星候选体。海王星以外，太阳系里已知的大型天体只有几十个 https://x.com/AnthropicAI/status/2130380794904317956

## 二、AI 原生工作方式

- **Aaron Levie** 认为企业能不能从 agent 拿到真实杠杆，取决于上下文。过去知识管理维护重、收益小，员工最多省一点找资料的时间。Agent 能按机器速度、几乎无限规模去读信息，找对信息的收益被放大，用错信息的损失也被放大，所以企业怎么整理、治理信息，并把它接到人和 agent 之间，会决定 AI 能推进多快 https://x.com/levie/status/2130181274728046692
- **meng shao** 整理了 Anthropic FDE 团队的企业 Agent 落地手册，5 个阶段、13 个步骤：先筛用例是否适合 agent、开工条件够不够，再和业务专家定需求、架构和验收标准，然后做原型、用生产快照建黄金评测集、用影子模式并行但不让结果生效，最后签字上线并持续维护。他们的经验是原型几天就能跑起来，拖慢上生产的往往是权限、专家时间、范围和签字，构建本身很少是最长的一环 https://x.com/shao__meng/status/2130278112940429620
- **meng shao** 记录 SGLang Summit 开场：Ying Sheng 宣布 v1.0，更大的意义是从人驱动开发转向 AI 驱动。自 10 月起约 95% 的合并 PR 由 Agent 产出，仓库里沉淀了 36 个可复用的 coding Agent Skills，还有自动 review 和追踪失败的 CI，约 20 万行代码由 Agent 完成重构。她同时说，Agent 能写大部分合并代码，不等于人的品味和优先级可以外包 https://x.com/shao__meng/status/2130144705665237039
- **Harrison Chase** 转发 LangChain 白皮书，认为 persistent agents 是接下来每个 agent 都会变成的形态：目标导向、一直在线、会随时间改进、多人多界面。白皮书讲怎么搭 harness 和 runtime，以及怎么做评测和治理，并点名 Grok Bot、Dots、Muse 是早期例子 https://x.com/hwchase17/status/2130361119625879797

## 三、大佬观点

- **Addy Osmani** 长文《Good writing, with or without an agent》说，好文章只能来自你自己的视角、经历和愿意公开辩护的判断，agent 再润色也补不上。他用 agent 做构思、列提纲和对抗编辑，觉得机械地改语气很容易，难的是你测到的数字、搞砸的事和个人信念。他的检查办法是问这段能不能原样贴进别人同主题的文章，能贴就是废话，宁可写短，但要有自己的东西 https://x.com/addyosmani/status/2130198795678015606
- **Ethan Mollick** 说实验室花了六个月研究让 AI 做游戏的脚手架，结果模型进步快到这套研究不再需要，他们把工具和经验公开，称为第一份「被提前淘汰的报告」 https://x.com/emollick/status/2130337565706420430
- **Ethan Mollick** 认为数学领域正在发生的事，既是加速到打破旧工作方式的冯诺依曼奇点，也像文奇奇点：证明可以验证，但人已经理解不了。他问下一个领域是什么、什么时候到 https://x.com/emollick/status/2130195896524836962
- **John Carmack** 好奇反 AI 的动机从哪来。他认为经济上感到受威胁的人会做动机性推理，但多数反对不完全来自这里，还有站队在放大。工具进步总会贬低一部分旧技能，他称之为进步的代价，总体上划算，并拿摄影举例：人人都有相机之后，视觉世界更丰富了，并没有被毁掉 https://x.com/ID_AA_Carmack/status/2130364067005251907

## 四、实践干货

- **Vox** 给了一句可直接贴的提示：「Use Nano Banana 3 through the Gemini API to reimagine this page, then implement it.」他说 Nano Banana 3 能出透明背景的图标、Logo，以及带可编辑文字的分层 SVG，Opus 5.5 就不用再手画难看的 SVG。给 Claude Code 配一个 Gemini API key 就能调用，Google AI Pro 每月 10 美元的 API 额度可以覆盖，Antigravity 也能用 https://x.com/Voxyz_ai/status/2130377748552003651
- **宝玉** 介绍一个 Gemini Decisions API 的用法：原作者花 1.5 美分，让 gemini-decision-1 看完 160 段视频、完成 1440 次判断，挑出最合适的 7 段。这个模型按输入快速给出是或否、多选一或等级打分，视频和图片都能处理。宝玉给了可交给能操作文件的 agent 的提示：对文件夹里每个文件回答一组是否问题，结果放进表格，拿不准的标出来，先跑 20 个看成本 https://x.com/dotey/status/2130395451685851206
- **meng shao** 介绍 Google 开源的 Elephant-Goldfish：大象带着项目上下文和先前决策写设计规格，金鱼在没有更早对话的新上下文里做多阶段评审，人负责拍板。它坚持产出落成文件，评审必须新开子 agent，避免同一条长对话又访谈、又设计、又写码，最后自己证明自己是对的 https://x.com/shao__meng/status/2130110455905648913

## 小结

今天最大的产品新闻是 Nano Banana 3，改图从整张重画变成能单独改物体、拆图层，Vox 已经把它接进写页面的流程

落地这边反复出现同一件事，agent 写代码已经很快，真正慢的是上下文、验收、权限和人的判断
