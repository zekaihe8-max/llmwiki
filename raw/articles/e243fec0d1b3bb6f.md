[/vista8](/vista8)
[向阳乔木](/vista8)
[@vista8](/vista8)

Show translation
这个有点厉害， M5 Pro 上测试， 1 小时音频 9 秒转完。

就是把词级时间戳去掉了...

好像也没看到热词注入

等社区继续迭代完善，感觉可以用上。

有人说中文识别还是 Qwen 0.6B 稳当。
[/Neuralithic/status/2130133357598065100](/Neuralithic/status/2130133357598065100)[/Neuralithic](/Neuralithic)[Bradley](/Neuralithic)
[@Neuralithic](/Neuralithic)

[Dec 8](/Neuralithic/status/2130133357598065100)

Cohere released Transcribe 2.0 Nano today. Claude and I rewrote it from scratch in Metal, so it runs on a Mac's GPU with no PyTorch or Core ML.

On an M5 Pro:

- 397x real time
- 1.77% WER, same as Cohere's own code
- 5.9x faster than their PyTorch version

An hour of audio
