# 在 Mac 上安装小厨房

[返回首页](README.md) · [English](INSTALL.en.md) · [v1.9.4 发布页](https://github.com/Fac1ng/codex-kitchen/releases/tag/v1.9.4)

## 选一个包

需要 macOS 14 或以上、支持 Metal 的 Mac，以及 Codex 桌面应用里有消息的本地对话。当前版本仅提供 macOS 组件。

| 你的 Mac | 下载 |
| --- | --- |
| 不确定型号、Intel 或多台不同型号的 Mac | [通用版 · 709 KB](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/codex-kitchen-universal.zip) |
| Apple 芯片，例如 M 系列 | [轻量版 · 410 KB](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/codex-kitchen.zip) |

上面两份都包含完整 Skill，选一份即可。GitHub 自动生成的 **Source code** 压缩包只包含主页和演示资料。通用版已检查 arm64 和 x86_64 架构，实机测试在 Apple 芯片 Mac 上完成。

**这是未获 Apple 公证的体验版。** 本地临时签名可以检查应用内部是否完整，无法证明发布者身份。请确认信任来源。若 macOS 阻止启动，请保留系统保护，停止安装并查阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)。无需关闭安全检查或授予完全磁盘访问。

## 校验并安装

1. 在下载的 ZIP 所在文件夹打开终端。以通用版为例，运行 `shasum -a 256 codex-kitchen-universal.zip`。轻量版请将文件名换成 `codex-kitchen.zip`。逐字比对[校验清单](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/SHA256SUMS.txt)中的同名条目。结果不同请停止。
2. 在访达中解压。按 **⇧⌘G**，输入 `~/.agents/skills/`。若它还不存在，可在终端执行 `mkdir -p ~/.agents/skills`，再用访达打开。
3. 把整个 `codex-kitchen` 文件夹移进去。检查 `~/.agents/skills/codex-kitchen/SKILL.md` 和同目录下的 `assets/Kitchen.app` 都在。不要把外层下载目录一起套进去。
4. 双击 `assets/Kitchen.app`，回到 Codex 的一条本地对话。如果想从聊天里控制浮窗，可以手动调用 `$codex-kitchen show`。技能列表未刷新时可重启 Codex。
5. 把鼠标移到主厨上，点 **…** 选择演示。它使用模拟任务，不会启动真实的子 Agent。演示结束后自动回到当前对话。

## 常用操作

| 我想做什么 | 操作 |
| --- | --- |
| 看完整分工 | 悬停厨师，点开卡片，点图钉固定 |
| 给内容腾地方 | 选择临时收起，点餐具按钮展开 |
| 暂时隐藏或恢复 | 点 **×** 隐藏，重新打开同一份应用恢复 |
| 彻底退出 | 在 **…** 菜单选择退出 |
| 确认是否还在工作 | 蓝色短线往返代表总量未知。计划步数和明确的历史汇报可能滞后，无法据此预测剩余时间 |

<details>
<summary>使用本地命令，不经过聊天</summary>

在安装好的 `codex-kitchen` 目录运行以下任一命令。如果安装路径不同，请将第一行换成实际路径。

```sh
cd ~/.agents/skills/codex-kitchen
/bin/bash ./scripts/kitchen doctor
```

将 `doctor` 换成 `show`、`hide`、`quit`、`status`、`layout`、`demo`、`quiet` 或 `motion`。使用自定义 `CODEX_HOME` 时，请从设置了同一绝对路径的环境中运行脚本。

</details>

## 没有看到厨师

- 先确认 Codex 在前台、窗口足够大，并打开一条已有消息的本地对话。首页、新建空对话、云端任务或多个账号的索引可能无法识别。
- 当前对话的右侧文件、浏览器或底部面板打开时，厨师会隐藏。关闭最后一个面板后再查看。若手动隐藏过，双击同一份组件恢复。
- 切换页面时依赖 Codex 写入状态。窗口布局、侧栏宽度和写入延迟都可能影响识别。若 Codex 更新后读不到状态，保留原有数据，记录 `doctor` 的故障类别并[提交反馈](https://github.com/Fac1ng/codex-kitchen/issues/new/choose)。

## 数据与权限

小厨房以只读方式查询本地对话索引、面板是否打开以及语言设置。它根据前台窗口范围、侧栏附近的指针位置和鼠标主键状态预判切页，不记录点击、不读取输入草稿或预览正文、不截图，不上传对话。卡片可能含昵称、文件名和回复摘要，录屏或共享前可先隐藏。

不需要辅助功能、录屏、输入监控、完全磁盘访问或 API 密钥。若系统意外要求文件访问，可以拒绝，请检查安装路径和数据目录。反馈时不要附上对话数据库、完整日志、私人路径或凭证。

## 更新、回退与移除

先用旧版的 **… → 退出**，把原文件夹移到技能目录之外备份。把新文件夹完整放回原位置，仅保留一份。早期内测版本和 GitHub 版的应用标识不同，请务必先退出旧版。若原来装在 `~/.codex/skills/`，沿用原位置即可。

要回退，退出新版后换回整份备份。要移除，退出后移走 `codex-kitchen` 文件夹。请保留 Codex 的其他技能和对话数据。
