<h1 align="center">Codex 小厨房</h1>

<p align="center"><strong>Codex 忙到哪一步了？看一眼右下角。</strong></p>
<p align="center">主 Agent 是主厨。每加入一位子 Agent，就多一位帮厨。</p>
<p align="center">
  <a href="https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/codex-kitchen-universal.zip"><strong>下载 macOS 通用版</strong></a> ·
  <a href="https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/Codex-Kitchen-v3.mp4">下载 40 秒短片</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="media/kitchen.gif" width="810" alt="三个演示片段。主厨身旁陆续出现帮厨，悬停可见分工和步骤，协作阵容可排到 128 人。">
</p>

**[v1.9.4 预览版](https://github.com/Fac1ng/codex-kitchen/releases/tag/v1.9.4)** · 适用于 macOS 14 及以上的 Codex 桌面本地对话。应用采用本地临时签名，尚未经过 Apple 公证，部分 Mac 会阻止启动。请先看[安装与校验](INSTALL.md)。

## 先看谁在忙，再看需要你做什么

- **看分工。** 鼠标移到厨师上，卡片会显示昵称、状态和可用的任务摘要。展开可查看最近动作或汇报，固定后可以慢慢读。
- **看进度。** 有计划时会显示已完成的步数，例如 3/5。蓝色短线来回移动表示工作仍在继续，无法确定总量。帮厨交菜后回到待命区，保留在本轮统计里。
- **看异常。** 蓝色表示工作中，绿色表示待命。点击红色三角或橙色时钟旁的数字，可以找到遇到问题或等待你确认的帮厨。

主厨单独显示。图中是模拟任务，界面按 **0 到 128 位帮厨**逐一测过。实际可同时运行多少位子 Agent 取决于你的 Codex 环境。

## 一分钟上手

1. 下载[通用版 ZIP](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/codex-kitchen-universal.zip)，核对[校验值](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/SHA256SUMS.txt)后在 Mac 上解压。将完整的 `codex-kitchen` 文件夹放进 `~/.agents/skills/`。已有安装请先[退出旧版并更新](INSTALL.md)。
2. 双击安装目录里的 `assets/Kitchen.app`，回到一条已有消息的本地对话。也可以在 Codex 中手动调用 `$codex-kitchen show`。
3. 悬停后点 **…** 选择演示，看看帮厨入场、换位、送菜。演示使用本机样例。点 **×** 隐藏，再次双击同一应用即可恢复。

打开右侧文件、网页预览或底部面板时，浮窗会尝试让开。关闭最后一个面板后恢复。它跟随 Codex 的显示语言，内置 66 种语言和地区设置。

<details>
<summary>查看 8 种语言的界面示例</summary>

![中、英、日、韩、法、德、印地和阿拉伯语的本地化卡片](media/languages.png)

任务原文和人名保留原样。

</details>

## 隐私与用量

浮窗只读查询本机的 Codex 索引、面板开关和语言设置。它不调用模型、不创建 Agent、不上传对话。**直接打开应用和使用浮窗菜单不会产生模型用量。** 在聊天中调用 Skill 会产生该次正常对话的用量。

正常使用无需辅助功能、录屏、输入监控或完全磁盘访问。卡片可能显示文件名和回复片段，分享屏幕前建议隐藏。小厨房依赖 Codex 本地数据格式，客户端更新或特殊布局可能影响识别。

[安装、排查与卸载](INSTALL.md) · [版本记录](CHANGELOG.md) · [提交反馈](https://github.com/Fac1ng/codex-kitchen/issues/new/choose) · [私下报告安全问题](SECURITY.md)

这是独立开发的 macOS Skill，与 OpenAI 无隶属关系。此仓库提供说明、演示和编译好的下载包，核心源码未公开。
