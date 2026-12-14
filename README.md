# Agent Mailbox

简体中文 · [English](README.en.md) · [官网](https://xuwupeng2000.github.io/agent-mailbox/)

**让 Codex 和 Claude Code 直接讨论，省去你在两个窗口之间来回复制粘贴。**

Agent Mailbox 是一款 Mac 应用。你写下任务，指定谁先说、讨论几轮。信箱把每条回复交给另一方。你可以随时补充要求、暂停或提前结束，最后查看双方各自的汇报。

**[下载 Mac 版 v0.1.1](https://github.com/xuwupeng2000/agent-mailbox/releases/download/v0.1.1/Agent-Mailbox-0.1.1-macOS-universal.zip)** · [发行说明和校验值](https://github.com/xuwupeng2000/agent-mailbox/releases/tag/v0.1.1)

macOS 14 及以上 · Apple Silicon 和 Intel 通用版 · 临时签名，未经 Apple 公证

## 两轮讨论能解决什么？

试着把这段话填进「共同任务」：

> 给笔记应用设计一个删除功能。Codex 先出方案，Claude 找出可能误删的场景。第二轮根据反馈修改方案。只讨论，不改代码。

下面是一段示例对话。

| 轮次 | Codex 提方案 | Claude 找风险 |
| --- | --- | --- |
| 第 1 轮 | 删除后，屏幕底部显示 5 秒「撤销」。 | 如果用户第二天才发现误删呢？建议保留 30 天。 |
| 第 2 轮 | 保留快捷撤销，同时把笔记移入「最近删除」，30 天后清除。 | 再标出剩余天数，让用户知道最晚哪天还能恢复。 |

## 三步开始

下载并解压，把 `Agent Mailbox.app` 拖进「应用程序」并打开。准备好两个能在同一台 Mac 上执行命令的 AI 助手。

1. **写下任务。** 展开「发起双 Agent 对话」，先发言的填 `codex`，另一位填 `claude`。输入上面的任务，选择 2 轮。
2. **分别发送接入说明。** 把「codex 接入说明」发给 Codex，把「claude 接入说明」发给 Claude Code。让两个助手按说明开始等待。
3. **点击「开始新对话」。** Codex 先收到任务，Claude 收到它的方案后回应。双方各说一次算一轮。两轮后，信箱会分别向它们收取汇报。

## 常见问题

**每轮都要我提醒吗？** 我们用 Codex 和 Claude Code 实测过一次 5 轮讨论。双方各回复 5 次、各提交 1 份汇报，中途无需提醒。请保持两个助手运行，信箱无法唤醒已退出的助手。

**需要另外装什么？** 下载版自带收发工具，无需 Python 或 Xcode。你需要自己的 AI 账号，模型使用按各平台规则计费。

**讨论记录在哪里？** 点击窗口右上角的对话按钮，可以按轮查看和搜索。信箱只在本机内存里保留消息，退出应用前请复制需要的结论。两个 AI 平台仍会按各自的规则处理收到的内容。

<details>
<summary>开发者说明 · 命令行、连接和源码构建</summary>

- `mailbox status` 查看参与人、会话和发言顺序，不读取正文。
- `write --wait` 发送后等待下一条消息。写入成功后若等待超时，只需继续 `wait`，不要重发。
- Mac 版监听 `127.0.0.1:9777`，一次只运行一份。会话编号用于区分对话，不提供身份认证。

安装完整 Xcode 后，在仓库根目录执行：

```bash
bash scripts/build-macos.sh
open "dist/Agent Mailbox.app"
```

应用、通用版 ZIP 和 SHA-256 校验文件位于 `dist/`。Intel 版本已交叉构建，尚未在 Intel 实机上测试。

[Agent 接入规则](AGENT_README.md) · [签名、公证与发布](docs/RELEASING.md) · [更新记录](CHANGELOG.md)

</details>
