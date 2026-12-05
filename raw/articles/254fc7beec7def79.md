[/xiaomovps](/xiaomovps)
[小墨同学](/xiaomovps)
[@xiaomovps](/xiaomovps)

Show translation
Grok Bot 团队的土豆姐，简直就是掌管 AI 编程的神🔥

Lauren [@poteto](/poteto) 太懂怎么管 Coding Agent、怎么让 AI 写出靠谱的生产代码了，随着模型越来越强，AI 写代码的速度呈指数级暴增，但是真正拉开差距的，从来不是你开多少个并发，而是你懂不懂怎么给它立规矩和做验证

会管 Agent 的人，单月能往生产环境稳稳交出 2500 个 PR，不会管的，开再多窗口也只是批量制造越改越烂的垃圾山

翻完她这几个月在 X 上热度最高的演讲、长文和刚更新的 pstack 技能库，以下是我整理出她最硬核的 6 套 AI 编程方式：

1、先扎深再并行，拒绝盲目多开造垃圾

她自己拆过那 2500 个 PR，新功能不到 20%，大头全是修 Bug、提性能和清理代码库

如果单个 Agent 在你离线睡觉时都交不出放心代码，开十个并发只是批量产垃圾，先把单条链路跑稳再谈并发

2、验证大于 Code Review，拿运行证据别信“构建绿了”

编译和单测绿灯只证明能跑，不证明 Bug 真修了

她的做法是给项目建本地验证 Skill，要求 Agent 先复现、改完跑真实应用、交截图或脚本实证才算完，并发和状态机死角直接上 TLA+ 或 Lean 4 找反例

3、提示词加“实证”和“狂想目标”，少让 AI 打补丁

她 11 月底两条爆帖合计超 4.6 万赞，一条提极端目标（提速 100 倍、不改坏删掉一半代码），另一条在提示词里加 be empirical 或 prove empirically

前者逼模型做结构重构而不是打创可贴补丁，后者专治模型凭感觉猜根因、嘴上说修好了的毛病

4、别在聊天里反复纠错，把教训焊进代码结构里

只要你手动打断纠正了 Agent 一次，别光在对话框里叮嘱下次注意

按她的优先级永久堵死：能改架构和类型让错代码写不出来最好，其次写成自定义 Lint 和 CI 拦截，最后才补进 AGENTS.md 或 Skill

5、专门派子 Agent 删注释，堵死 AI 糊弄过关的后门

AI 写烂代码或绕规则时，最爱在旁边写一堆漂亮注释或塞个 lint-disable 蒙混过关

她专门做了个叫 Comment Sicko 的子 Agent（/no-comments），提 PR 前先把借口注释全清掉，逼模型正面修根因

6、护住上下文窗口，重要评审拉多模型互相挑刺

长日志和脏活全扔给子 Agent，主上下文只留关键信息，动手前先让 AI 用大白话复述目标对齐理解

日常编码单个主力模型设好上限不盲目拉满，同一任务失败两次再换更强模型，关键代码拉多模型评审团交叉挑刺

这套技能已经开源成 pstack，用 npx skills add backnotprop/pstack 就能装进 Claude Code、Codex、Pi 和 OpenCode：

[github.com/backnotprop/ps…](https://t.co/cupYKUkKUY)

但是按她自己的提醒，上手别一口气把几十个 Skill 全装上，先裸跑看清自己项目里 AI 最爱在哪翻车，把“先验证再交活”和“错一次就写进 Lint”两条落地就够用

[View media](/xiaomovps/status/2129090073253826888/photo/1)

[View media](/xiaomovps/status/2129090073253826888/photo/2)

[/poteto/status/2128595523787431957](/poteto/status/2128595523787431957)[/poteto](/poteto)[lauren](/poteto)[/SpaceXSI](/SpaceXSI)
[@poteto](/poteto)

[Dec 3](/poteto/status/2128595523787431957)

Replying to [@poteto](/poteto)
here's a prompt you can try

Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually
