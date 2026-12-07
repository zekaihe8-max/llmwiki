[/xiaomovps](/xiaomovps)
[小墨同学](/xiaomovps)
[@xiaomovps](/xiaomovps)

Show translation
Antigravity App 默认只有 512K 上下文，切到 AGY CLI 直接给到 1M🔥

我发现一件事：AGY App 默认的上下文大小都是 512K，但是使用 AGY CLI 的话，模型默认上下文大小是 1M，我猜很多人都不知道这个事情

而且我发现很多时候用 AGY CLI 会更顺手，唯一的缺点是要配置好它的权限控制，不然会反复弹出确认权限的问题

这个问题其实很好解决，在 CLI 里敲 /permissions，或者直接去 ~/.gemini/antigravity-cli/settings.json 的 permissions 里把常用的只读命令（比如 git status、ls、cat、diff）放进 allow 白名单，高危操作像 git push 或者改 .env 留给 ask 和 deny，就能既安全又告别反复弹窗

我还顺手优化了一下它下面的状态栏，可以增加重置的时间和消耗的额度，还有整个上下文的大小和使用的模型

这里的话可以做很多事情，官方本身就支持在 settings.json 里挂一个 statusLine 脚本，每次状态变动 CLI 会把实时 JSON 喂给脚本，支持多行和彩色进度条

我直接把当前模型、思考档位、上下文进度条、5 小时和每周剩余额度加重置倒计时全塞进去了，Git 分支和未提交改动状态、正在跑的子代理数量、沙盒开关这些也都能做出来，想保留自带状态栏还能开 stack_with_default 叠在下面

另外 CLI 连终端标题、Vim 编辑模式和快捷键都能自己配，还自带 /context 看上下文拆解、/btw 开只读分支问旁支问题，跑长仓库任务非常轻快

如果从自定义的角度来看，AGY CLI 会更方便很多，但是 App 效果其实也不差，平时看图、划词改局部或者图省事用 App，想拉满 1M 上下文和深度折腾工作流，真建议把 AGY CLI 配起来试试

[View media](/xiaomovps/status/2129550170119377026/photo/1)

[View media](/xiaomovps/status/2129550170119377026/photo/2)

[/xiaomovps/status/2129532893198483906](/xiaomovps/status/2129532893198483906)[/xiaomovps](/xiaomovps)[小墨同学](/xiaomovps)
[@xiaomovps](/xiaomovps)

[13h](/xiaomovps/status/2129532893198483906)

谷歌 Antigravity  不好用，肯定是你这 7 个地方没有优化到位🔥

很多人把 Antigravity 当普通对话框用，其实它的底层配置拆开就是 7 个层面，逐项照着调一遍最省心：

1、全局与项目设置（Settings UI / CLI）

别全开全局 Turbo 堆几十条临时放行，按项目收口沙箱、联网与白名单，config.json 走 UI

[View media](/xiaomovps/status/2129532893198483906/photo/1)

[View media](/xiaomovps/status/2129532893198483906/photo/2)

[View media](/xiaomovps/status/2129532893198483906/photo/3)
