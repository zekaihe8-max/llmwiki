[/xiaomovps](/xiaomovps)
[小墨同学](/xiaomovps)
[@xiaomovps](/xiaomovps)

Show translation
Pi 只留 4 个工具已经够狠，微软 Freehand 直接砍到 1 个 bash🔥

刚翻完微软研究院开源的 Agent Harness 项目 Freehand 和论文，他们把极简路线直接推到了底

用过 Pi Agent 的都知道，Pi 已经够克制了，约 1.2K tokens 提示词、4 个工具（read、write、edit、bash），快满自动压缩。但是这次微软把 Pi、OpenCode、DeepSeek Harness 和三家官方 Harness 拉上 5 个主流基准同台对测，Freehand 在顶模上场场最高分、最低成本

对比官方 Claude Code、Codex 和 Gemini CLI，用 GPT-6-astra、Claude Opus 5.5 和 Gemini 4 Carbon 跑了 11 组全胜，均分高 5.1 个百分点、成本砍掉 49%。正面对比 Pi 也是 10 组全赢，均分高 3.9 个百分点、成本再省 28.2%、耗时短 13.2%

它跟 Pi 最大的区别不只是又删了 3 个工具，而是把控制权全交还给了模型：

1、提示词砍到约 200 词，只留 1 个 bash

约 0.35K tokens 纯环境说明，不写流程规则，也不像 Pi 规定读用 read、改用 edit，连命令超时都由模型自己定。同为纯 bash 的 mini-swe-agent 因为写死 30 秒超时，一次等待轮询 334 次花了 70.77 美元，Freehand 同题只花 2.28 美元

2、上下文不靠固定阈值压缩，让模型自己改记录

对话历史直接暴露成可编辑的 transcript.json，模型自己删旧记录、看截图、清输出。它代码里其实从 Pi 改了一套可选自动压缩，但是默认直接关掉了

3、每轮给模型看一份实时账单

每轮末尾附一行状态栏，亮出轮次、上下文占用、缓存、开销和耗时，让模型自己权衡策略

不过换上 GPT-6 Sol、Claude Sonnet 5.5、DeepSeek V4.1 Flash 这些中低档模型跑 Terminal-Bench 4，官方 Harness 立刻反赢 5 到 7 分。强模型嫌规矩多是束缚，弱模型没脚手架反倒跑不稳

对 Pi 玩家来说启发很直接，配顶模别再硬堆一堆插件和冗长规则，也可以试试 Pi 自带的 --tools 精简工具，守住干净上下文比什么都管用

最后提醒两个真门槛：Freehand 目前还是 Alpha 阶段，完全没沙盒也不弹确认，直接拿本机权限跑命令，碰不信任代码必须套容器或虚拟机，另外暂只支持 macOS、Linux 和 WSL2，原生 Windows 还没出

后面找时间拉个容器实测一遍，看看它和精简工具后的 Pi 体感差多少

GitHub：[github.com/microsoft/Free…](https://t.co/8SSQ2YT3zA)

00:00

[/xiaomovps/status/2109089837097853220](/xiaomovps/status/2109089837097853220)[/xiaomovps](/xiaomovps)[小墨同学](/xiaomovps)
[@xiaomovps](/xiaomovps)

[Oct 11](/xiaomovps/status/2109089837097853220)

[Article Pi Durable 从入门到精通：从一个开源小助手，到你自己的 Hermes 你有没有遇到过这种情况：让 Agent 去办一件稍微长一点的事，它查了资料、列了步骤，正等着一个结果，这时候电脑合上了，或者服务器重启了。](/xiaomovps/status/2109089837097853220)
