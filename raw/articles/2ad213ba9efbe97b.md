[/shao__meng](/shao__meng)
[meng shao](/shao__meng)
[@shao__meng](/shao__meng)

Show translation
Anthropic 团队 Ado Kukic 的「Advent of Claude」2026 版回归：31 天覆盖 Claude 生态、Claude Code 与平台共 93 则实战技巧

去年 12 月 [@adocomplete](/adocomplete) 连续 31 天每天分享一则 Claude Code 技巧，并整理成「Advent of Claude: 31 Days of Claude Code」。今年他明显放大了分享量，按三条线每天各发一则、31 天合计 93 则。首日三则内容指向同一个核心思路：把循环和编排从模型上下文里搬出去，让对话里只留下最终答案。

# 今年三条线，范围明显放大

他给出的覆盖范围分成三条线：
1. Claude 生态：桌面应用、Duet、Artifacts 等。
2. Claude Code：终端、App、Remote 等。
3. Claude 平台：API、Managed Agents 等。
相比去年只聚焦 Claude Code，今年把桌面端、编码工具和底层 API 串成了一整套。对照着去年 31 则技巧的完整汇总来看，也能感受到 Claude Code 这一年的巨大提升。
[adocomplete.com/advent-of-clau…](https://t.co/lz4VNHRrv2)

# 去年的 31 则：先学会怎么握住杠杆

去年的汇总并不是按日历平铺展开的，是从上手梳理到进阶模式。入门强调先让 Claude 理解项目：用 /init 生成 CLAUDE.md，大型项目再配 .claude/rules/ 做分主题、可按路径生效的补充规则，用 @ 快速注入文件、目录或 MCP；常用操作还包括 ! 直接跑 bash 并把输出带入上下文，以及双击 Esc 回退对话或代码改动（已执行的 bash 无法撤销）。

更核心的是控制权。Ado 写自己约 90% 的时间默认走 Plan 模式，先读代码、出方案，确认后再动手；权限上用 /sandbox 一次划定边界，Hooks 在工具调用前后执行确定性的 shell 命令来拦截高风险操作。进阶部分把 subagent、Agent Skills、插件、LSP 和 Claude Agent SDK 放在一起：subagent 可并行且各有独立上下文，Skills 是可打包复用的指令、脚本与资源。他最后的一句话点明了基调：「AI 是一根杠杆，这些功能帮你找到正确的握法。」

# 首日三则：动态工作流、可安装应用、程序化工具调用

Day 1 连续放出三条内容，分别落在 Claude Code、Claude 生态和 Claude 平台上：

1. Claude Code 的动态工作流。对 Claude 说 use a workflow（或在提示词里写 ultracode），它会写出一份由运行时执行的 JavaScript 脚本来调度整组 subagent，默认最多同时跑 16 个 Agent，后台执行完后只有最终答案回到主上下文。脚本原语是 agent()、pipeline() 和 parallel()。他举了自己的几个用法：逐条审计 src/routes/ 下是否缺少认证与权限、排查不稳定测试并在连续两轮稳定后停止，以及需要交叉核对时调用内置的 /deep-research。官方说明 Pro 计划需先在 /config 中开启。

2. Artifacts 可安装为桌面应用（测试版）。向 Claude 描述一个应用并点击「Install as app」，它就会变成 Mac 或 Windows 上的独立窗口和图标；经用户授权后，还可加菜单栏项、全局快捷键、通知或运行本地程序。安装后它仍和原 Artifact 联动，让 Claude 修改就会同步更新。该功能要求 Claude Desktop 6.28899.0 及以上版本，企业版需管理员开启，Docs/Slides 类模板 Artifact 暂不支持；官方文档也明确提醒，开启完整电脑访问权限前要确认信任来源，Anthropic 不会在安装前审查这些应用。

3. Claude 平台的程序化工具调用。只需在工具定义里加上 allowed_callers: ["code_execution_20260120"]，Claude 就不再每调一次工具就往返一轮，而是写出 Python 脚本在代码执行容器里用循环、分支或 asyncio.gather 并行调用工具、过滤中间结果，只把最终打印内容送回模型上下文。每次工具调用会暂停脚本并交出常规的 tool_use 块，结果返回给运行中的脚本；他提醒两点：续跑时务必带回容器 ID，并在工具描述里写清返回结构。

[View media](/shao__meng/status/2128117872950157731/photo/1)

[/adocomplete/status/2127494546796003784](/adocomplete/status/2127494546796003784)[/adocomplete](/adocomplete)[Ado](/adocomplete)
[@adocomplete](/adocomplete)

[Nov 30](/adocomplete/status/2127494546796003784)

Ado's Advent of Claude is back.

Last year I covered Claude Code. This year I'm going bigger:

- Claude ecosystem: desktop app, Duet, Artifacts, etc.
- Claude Code: Terminal, App, Remote, etc.
- Claude Platform: API, Managed Agents, etc.

31 days starts tomorrow!

00:00
