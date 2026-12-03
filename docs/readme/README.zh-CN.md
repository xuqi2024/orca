<h1 align="center">
  <a href="https://orca.dev"><img src="../../resources/build/icon.png" alt="Orca" width="64" valign="middle" /></a> Orca
</h1>

<p align="center">
  <a href="https://github.com/stablyai/orca"><img src="https://img.shields.io/github/stars/stablyai/orca?style=flat&amp;label=%E2%98%85&amp;color=08C" alt="GitHub Star 数" /></a>
  <a href="https://github.com/stablyai/orca/releases"><img src="../assets/readme-downloads.svg" alt="各版本总下载量" /></a>
  <img src="https://img.shields.io/badge/license-MIT-08C?style=flat" alt="MIT 许可证" />
  <a href="https://discord.gg/fzjDKHxv8Q"><img src="https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white" alt="加入 Orca Discord" /></a>
  <a href="https://x.com/orca_build"><img src="https://img.shields.io/badge/X-000000?logo=x&logoColor=white" alt="在 X 上关注 Orca" /></a>
  <img src="https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20Linux-4493F8?style=flat-square" alt="支持 macOS、Windows 和 Linux" />
</p>

<p align="center">
  <sub><a href="../../README.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ru.md">Русский</a></sub>
</p>

<h2 align="center">在开发环境中使用 Orca Bot</h2>

<p align="center">
  Orca 是开源的。你可以使用自己的 Claude Code 或 Codex，连接本机或远程主机，沿用手头的工具。在 Slack 或手机上发起任务，需要介入时，打开对应的工作区即可。
</p>

<h3 align="center"><a href="https://orca.dev/download"><ins>下载 Orca</ins></a> &nbsp;·&nbsp; <a href="https://orca.dev/bots"><ins>了解 Bot →</ins></a></h3>

<p align="center">
  <img src="../assets/readme-hero.jpg" alt="桌面端协调智能体在多个工作区分派任务，右下角为移动端" width="960" />
</p>

## 主要功能

<table>
<tr>
<td width="50%" valign="middle">

### Orca Bots

在 Slack、Linear 或 GitHub 里让 Bot 修复一个缺陷，它会用你的 Claude Code 或 Codex 工作，完成测试并提交 PR。你可以随时打开 Orca 查看改动或接手任务。

[概览](https://orca.dev/bots) · [安全说明](https://orca.dev/docs/bots/security) · [文档 →](https://orca.dev/docs/bots)

</td>
<td width="50%">
  <a href="https://orca.dev/bots"><picture><source srcset="docs/assets/readme-features/bots.webp" type="image/webp"><img src="../assets/readme-features/bots.poster.jpg" alt="Bot 与两个执行智能体修复结账问题，附上 PR 并等待用户答复" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 在聊天与终端之间切换

通过聊天界面或智能体原生 CLI 开展工作。两种界面共享会话，切换后可以接着之前的上下文继续。

[文档 →](https://orca.dev/docs/agents/native-chat)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/agents/native-chat"><picture><source srcset="docs/assets/readme-features/chat-or-terminal.webp" type="image/webp"><img src="../assets/readme-features/chat-or-terminal.poster.jpg" alt="聊天界面与终端并排展示同一段对话" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 编排多个智能体

把复杂任务交给一个协调智能体，由它拆分任务，为执行任务的智能体分配独立工作区，再汇总结果。

[文档 →](https://orca.dev/docs/cli/orchestration)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/cli/orchestration"><picture><source srcset="docs/assets/readme-features/orchestration.webp" type="image/webp"><img src="../assets/readme-features/orchestration.poster.jpg" alt="协调智能体分派任务并汇总两个执行智能体的结果" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 本地与远程运行

你可以配对远程 Orca Server、连接 SSH 主机，或为单个 Git 工作树分配独立的云虚拟机。笔记本进入休眠后，远程智能体仍能继续工作。

[文档 →](https://orca.dev/docs/ways-to-run)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/ways-to-run"><picture><source srcset="docs/assets/readme-features/remote.webp" type="image/webp"><img src="../assets/readme-features/remote.poster.jpg" alt="为新工作树选择本机、SSH 主机或独立环境" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 移动应用

配对手机后，智能体需要你时会推送通知。你可以直接在聊天中回复，继续推进任一已连接机器上的任务。

[iOS App Store](https://apps.apple.com/us/app/orca-ide/id6766130217) · [Google Play](https://play.google.com/store/apps/details?id=dev.orca.app) · [Android APK](https://orca.dev/download/android) · [文档 →](https://orca.dev/docs/mobile)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/mobile"><picture><source srcset="docs/assets/readme-features/mobile-companion.webp" type="image/webp"><img src="../assets/readme-features/mobile-companion.poster.jpg" alt="在手机上收到 Claude 的通知并回复，让它继续创建 PR" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 审查 AI 生成的改动

查看代码差异，在具体改动行上写下意见，再把反馈发给智能体。

[文档 →](https://orca.dev/docs/review/annotate-ai-diff)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/review/annotate-ai-diff"><picture><source srcset="docs/assets/readme-features/annotate-ai-diffs.webp" type="image/webp"><img src="../assets/readme-features/annotate-ai-diffs.poster.jpg" alt="把针对某行代码的评审意见发回智能体" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Git 集成

根据代码差异起草提交说明和 PR。如果检查失败或评审者提出修改意见，可以交给智能体继续处理。

[文档 →](https://orca.dev/docs/review/commit-push)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/review/commit-push"><picture><source srcset="docs/assets/readme-features/git-integration.webp" type="image/webp"><img src="../assets/readme-features/git-integration.poster.jpg" alt="起草提交和 PR，并将评审意见发回智能体" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 并行 Git 工作树

为不同任务创建隔离的工作环境，让多个智能体并行修改代码，互不干扰。

[文档 →](https://orca.dev/docs/model/worktrees)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/model/worktrees"><picture><source srcset="docs/assets/readme-features/parallel-worktrees.webp" type="image/webp"><img src="../assets/readme-features/parallel-worktrees.poster.jpg" alt="新工作树中的智能体与现有任务并行运行" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 设计模式

在 Orca 浏览器中点击页面元素，即可复制它的 HTML、样式和选择器，并粘贴到与智能体的对话中。

[文档 →](https://orca.dev/docs/browser/design-mode)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/browser/design-mode"><picture><source srcset="docs/assets/readme-features/design-mode.webp" type="image/webp"><img src="../assets/readme-features/design-mode.poster.jpg" alt="在浏览器中选中按钮并发送到智能体对话" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### GitHub 和 Linear 集成

在同一处查看 GitHub 和 Linear 任务，准备开发时直接为任务创建工作区。

[文档 →](https://orca.dev/docs/review/linear)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/review/linear"><picture><source srcset="docs/assets/readme-features/github-linear-tasks.webp" type="image/webp"><img src="../assets/readme-features/github-linear-tasks.poster.jpg" alt="从 Linear 问题创建工作区，并在 Orca 中查看 GitHub 和 Linear 任务" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Orca CLI

智能体可以通过 Orca CLI 创建工作树、启动执行任务的智能体、操控浏览器和桌面应用，也可以安排定时任务。

[文档 →](https://orca.dev/docs/cli/overview)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/cli/overview"><picture><source srcset="docs/assets/readme-features/orca-cli.webp" type="image/webp"><img src="../assets/readme-features/orca-cli.poster.jpg" alt="智能体运行 orca worktree create，在新工作树中启动执行智能体" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 插件

一键安装社区提供的主题、编辑器、语言支持和面板。

[浏览插件 →](https://orca.dev/plugins)

</td>
<td width="50%">
  <a href="https://orca.dev/plugins"><picture><source srcset="docs/assets/readme-features/plugins.webp" type="image/webp"><img src="../assets/readme-features/plugins.poster.jpg" alt="从插件目录安装 Orca Midnight 主题" width="100%" /></picture></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 自定义分屏

根据任务需要，把智能体、终端、浏览器和代码差异视图并排放在不同面板中。

[文档 →](https://orca.dev/docs/model/tabs-panes-splits)

</td>
<td width="50%">
  <a href="https://orca.dev/docs/model/tabs-panes-splits"><picture><source srcset="docs/assets/readme-features/split-anything.webp" type="image/webp"><img src="../assets/readme-features/split-anything.poster.jpg" alt="拖动标签页，将智能体、浏览器、终端和差异视图分屏显示" width="100%" /></picture></a>
</td>
</tr>
</table>

**其他功能**

- **[Bot 定时任务与触发器](https://orca.dev/docs/bots#put-it-on-a-schedule)**：可以安排 Bot 在每个工作日 9 点运行，也可以在新建 PR、检查失败或收到 Webhook 时触发。
- **[Markdown 格式的 Bot 记忆](https://orca.dev/docs/bots/security#what-you-can-review)**：Bot 的角色设定和记忆保存在 `SOUL.md` 和 `MEMORY.md` 两个纯文本文件中，可直接查看和编辑。
- **[拖入文件](https://orca.dev/docs/editing/file-explorer)**：把文件管理器中的文件或桌面上的图片直接拖入智能体的输入框。
- **[快速跳转](https://orca.dev/docs/model/quick-open)**：使用一个快捷键即可跨仓库、跨主机跳转到任意工作区或标签页。
- **[文件预览](https://orca.dev/docs/editing/viewers)**：在工作区内直接打开图片、PDF 和 Markdown，与生成它们的智能体并排查看。
- **[移动设备模拟器](https://orca.dev/docs/cli/overview#mobile-emulator)**：在智能体旁运行 iOS 或 Android 模拟器，让它通过点击和输入自行验证操作结果。
- **[语音输入](https://orca.dev/docs/settings#voice)**：按下快捷键开始说话，Orca 会将语音转成文本，输入到提示框或终端。
- **[用量与账号](https://orca.dev/docs/agents/usage-tracking)**：查看智能体的配额使用量和重置时间，也可以直接切换账号。
- **[自动化任务](https://orca.dev/docs/cli/automations)**：为任一仓库定时执行提示词，例如夜间更新依赖、每周梳理问题，或排查偶发失败的测试。
- **[操作桌面和浏览器](https://orca.dev/docs/cli/computer-use)**：遇到缺少 CLI 或 API 的工具时，智能体可以查看并操作桌面应用和外部浏览器。
- Orca 每天都有更新，完整的功能变化请参阅[更新日志](https://github.com/stablyai/orca/releases)。

---

## 支持的智能体

只要智能体能在终端中运行，就可以在 Orca 中使用。

<p>
  <a href="https://docs.anthropic.com/claude/docs/claude-code"><kbd><img src="../assets/claude-logo.svg" alt="Claude Code logo" width="16" valign="middle" /> Claude Code</kbd></a> &nbsp;
  <a href="https://github.com/openai/codex"><kbd><img src="https://www.google.com/s2/favicons?domain=openai.com&sz=64" alt="Codex logo" width="16" valign="middle" /> Codex</kbd></a> &nbsp;
  <a href="https://x.ai/cli"><kbd><img src="https://www.google.com/s2/favicons?domain=x.ai&sz=64" alt="Grok logo" width="16" valign="middle" /> Grok</kbd></a> &nbsp;
  <a href="https://cursor.com/cli"><kbd><img src="https://www.google.com/s2/favicons?domain=cursor.com&sz=64" alt="Cursor logo" width="16" valign="middle" /> Cursor</kbd></a> &nbsp;
  <a href="https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli"><kbd><img src="https://www.google.com/s2/favicons?domain=github.com&sz=64" alt="GitHub Copilot logo" width="16" valign="middle" /> GitHub Copilot</kbd></a> &nbsp;
  <a href="https://dev.meta.ai/docs/muse-code"><kbd><img src="../../src/shared/agent-icons/muse.png" alt="Muse logo" width="16" valign="middle" /> Muse</kbd></a> &nbsp;
  <a href="https://deepseek-harness.github.io/deepseek-harness/"><kbd><img src="../../src/shared/agent-icons/dsh.png" alt="DeepSeek Harness logo" width="16" valign="middle" /> DeepSeek Harness</kbd></a> &nbsp;
  <a href="https://zcode.z.ai/en/docs"><kbd><img src="../../src/shared/agent-icons/zcode.png" alt="ZCode logo" width="16" valign="middle" /> ZCode</kbd></a> &nbsp;
  <a href="https://opencode.ai/docs/cli/"><kbd><img src="https://www.google.com/s2/favicons?domain=opencode.ai&sz=64" alt="OpenCode logo" width="16" valign="middle" /> OpenCode</kbd></a> &nbsp;
  <a href="https://mimo.xiaomi.com/coder"><kbd><img src="https://www.google.com/s2/favicons?domain=mimo.xiaomi.com&sz=64" alt="MiMo Code logo" width="16" valign="middle" /> MiMo Code</kbd></a> &nbsp;
  <a href="https://ampcode.com/manual#install"><kbd><img src="https://www.google.com/s2/favicons?domain=ampcode.com&sz=64" alt="Amp logo" width="16" valign="middle" /> Amp</kbd></a> &nbsp;
  <a href="https://openclaude.gitlawb.com/"><kbd><img src="../../resources/openclaude-logo.png" alt="OpenClaude logo" width="16" valign="middle" /> OpenClaude</kbd></a> &nbsp;
  <a href="https://antigravity.google/docs/getting-started?tab=cli"><kbd><img src="https://www.google.com/s2/favicons?domain=antigravity.google&sz=64" alt="Antigravity logo" width="16" valign="middle" /> Antigravity</kbd></a> &nbsp;
  <a href="https://pi.dev"><kbd><img src="https://pi.dev/favicon.svg" alt="Pi logo" width="16" valign="middle" /> Pi</kbd></a> &nbsp;
  <a href="https://omp.sh"><kbd><img src="https://omp.sh/favicon.svg" alt="oh-my-pi logo" width="16" valign="middle" /> oh-my-pi</kbd></a> &nbsp;
  <a href="https://hermes-agent.nousresearch.com/docs/"><kbd><img src="https://www.google.com/s2/favicons?domain=nousresearch.com&sz=64" alt="Hermes Agent logo" width="16" valign="middle" /> Hermes Agent</kbd></a> &nbsp;
  <a href="https://devin.ai/cli"><kbd><img src="https://www.google.com/s2/favicons?domain=devin.ai&sz=64" alt="Devin logo" width="16" valign="middle" /> Devin</kbd></a> &nbsp;
  <a href="https://goose-docs.ai/docs/quickstart/"><kbd><img src="https://www.google.com/s2/favicons?domain=goose-docs.ai&sz=64" alt="Goose logo" width="16" valign="middle" /> Goose</kbd></a> &nbsp;
  <a href="https://docs.augmentcode.com/cli/overview"><kbd><img src="https://www.google.com/s2/favicons?domain=augmentcode.com&sz=64" alt="Auggie logo" width="16" valign="middle" /> Auggie</kbd></a> &nbsp;
  <a href="https://github.com/autohandai/code-cli"><kbd><img src="https://www.google.com/s2/favicons?domain=autohand.ai&sz=64" alt="Autohand Code logo" width="16" valign="middle" /> Autohand Code</kbd></a> &nbsp;
  <a href="https://github.com/charmbracelet/crush"><kbd><img src="https://www.google.com/s2/favicons?domain=charm.sh&sz=64" alt="Charm logo" width="16" valign="middle" /> Charm</kbd></a> &nbsp;
  <a href="https://docs.cline.bot/cline-cli/overview"><kbd><img src="https://www.google.com/s2/favicons?domain=cline.bot&sz=64" alt="Cline logo" width="16" valign="middle" /> Cline</kbd></a> &nbsp;
  <a href="https://www.codebuddy.ai/cli"><kbd><img src="https://www.google.com/s2/favicons?domain=codebuddy.ai&sz=64" alt="CodeBuddy logo" width="16" valign="middle" /> CodeBuddy</kbd></a> &nbsp;
  <a href="https://www.codebuff.com/docs/help/quick-start"><kbd><img src="https://www.google.com/s2/favicons?domain=codebuff.com&sz=64" alt="Codebuff logo" width="16" valign="middle" /> Codebuff</kbd></a> &nbsp;
  <a href="https://freebuff.com"><kbd><img src="../../src/shared/agent-icons/freebuff.png" alt="Freebuff logo" width="16" valign="middle" /> Freebuff</kbd></a> &nbsp;
  <a href="https://commandcode.ai/docs/quickstart"><kbd><img src="https://www.google.com/s2/favicons?domain=commandcode.ai&sz=64" alt="Command Code logo" width="16" valign="middle" /> Command Code</kbd></a> &nbsp;
  <a href="https://docs.continue.dev/cli/quickstart"><kbd><img src="https://www.google.com/s2/favicons?domain=continue.dev&sz=64" alt="Continue logo" width="16" valign="middle" /> Continue</kbd></a> &nbsp;
  <a href="https://docs.factory.ai/cli/getting-started/quickstart"><kbd><img src="../assets/droid-logo.svg" alt="Droid logo" width="16" valign="middle" /> Droid</kbd></a> &nbsp;
  <a href="https://kilo.ai/docs/cli"><kbd><img src="https://raw.githubusercontent.com/Kilo-Org/kilocode/main/packages/kilo-vscode/assets/icons/kilo-light.svg" alt="Kilocode logo" width="16" valign="middle" /> Kilocode</kbd></a> &nbsp;
  <a href="https://www.kimi.com/code/docs/en/kimi-code-cli/getting-started.html"><kbd><img src="https://www.google.com/s2/favicons?domain=moonshot.cn&sz=64" alt="Kimi logo" width="16" valign="middle" /> Kimi</kbd></a> &nbsp;
  <a href="https://kiro.dev/docs/cli/"><kbd><img src="https://www.google.com/s2/favicons?domain=kiro.dev&sz=64" alt="Kiro logo" width="16" valign="middle" /> Kiro</kbd></a> &nbsp;
  <a href="https://github.com/mistralai/mistral-vibe"><kbd><img src="https://www.google.com/s2/favicons?domain=mistral.ai&sz=64" alt="Mistral Vibe logo" width="16" valign="middle" /> Mistral Vibe</kbd></a> &nbsp;
  <a href="https://github.com/QwenLM/qwen-code"><kbd><img src="https://www.google.com/s2/favicons?domain=qwenlm.github.io&sz=64" alt="Qwen Code logo" width="16" valign="middle" /> Qwen Code</kbd></a> &nbsp;
  <a href="https://support.atlassian.com/rovo/docs/install-and-run-rovo-dev-cli-on-your-device/"><kbd><img src="https://www.google.com/s2/favicons?domain=atlassian.com&sz=64" alt="Rovo Dev logo" width="16" valign="middle" /> Rovo Dev</kbd></a> &nbsp;
  <kbd>以及其他 CLI 智能体</kbd>
</p>

---

## 安装

### 桌面端（macOS、Windows、Linux）

- **[从 orca.dev 下载](https://orca.dev/download)**
- 也可直接下载安装包： [macOS Apple Silicon](https://github.com/stablyai/orca/releases/latest/download/orca-macos-arm64.dmg) · [macOS Intel](https://github.com/stablyai/orca/releases/latest/download/orca-macos-x64.dmg) · [Windows (.exe)](https://github.com/stablyai/orca/releases/latest/download/orca-windows-setup.exe) · [Linux AppImage](https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage) · [所有构建版本](https://github.com/stablyai/orca/releases/latest)

也可以通过包管理器安装。

```bash
# macOS (Homebrew)
# 请使用完整名称。单独写 orca 会指向 Plotly 的另一个软件包。
brew install --cask stablyai/orca/orca
# 升级已安装的版本
brew upgrade --cask stablyai/orca/orca
# 安装候选版本前，请先卸载与它冲突的稳定版
brew install --cask stablyai/orca/orca@rc

# Arch Linux（AUR）。如需从源码构建，请使用 stably-orca-git
yay -S stably-orca-bin
```

### 移动端（iOS、Android）

与桌面应用配对后，即可在手机上查看智能体的进度并指导后续操作。

- **iOS:** [在 App Store 下载](https://apps.apple.com/us/app/orca-ide/id6766130217)
- **Android:** [Google Play](https://play.google.com/store/apps/details?id=dev.orca.app) · [下载 APK](https://orca.dev/download/android) · [安装指南](https://orca.dev/docs/android-apk)

---

## 社区与支持

- 加入 **[Discord](https://discord.gg/fzjDKHxv8Q)**，参与社区讨论。
- 在 X 上关注 **[@orca_build](https://x.com/orca_build)**，获取更新和公告。
- **微信**：扫描下方二维码加入 Orca 社区微信 21 群。

  <img src="../assets/wechat-qr.jpg" alt="Orca 社区微信 21 群二维码" width="160" />

- **反馈与建议**：有需要的功能，可以[提交功能请求](https://github.com/stablyai/orca/issues)。
- **隐私**：查看[隐私与遥测文档](https://orca.dev/docs/telemetry)，了解 Orca 收集哪些匿名使用数据，以及如何关闭收集。
- **支持项目**：为仓库[点 Star](https://github.com/stablyai/orca)，关注开发进展。

---

## 参与开发

如需参与贡献或在本地运行项目，请阅读[贡献指南](../../.github/CONTRIBUTING.md)。

<a href="https://github.com/stablyai/orca/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=stablyai/orca&max=500&columns=30" alt="Orca 贡献者" />
</a>

<p align="center">
  <img src="../assets/star-history.png" alt="stablyai/orca 的 GitHub Star 数变化" width="880" />
</p>

## 构建签名

Windows 代码签名由 [SignPath.io](https://signpath.io) 赞助并提供，证书由 [SignPath Foundation](https://signpath.org) 提供。

## 许可证

Orca 采用 [MIT 许可证](../../LICENSE)，免费开源。
