# 2.0.6

## 中文

- 适配 **DeepSeek Harness 0.3.0-rc.2**，同时保留 0.2.2-rc.5 的补丁锚点。
- 适配 0.3.0 的提示词组装（complete prompt 保留注入段）、沙箱升级错误与授权调用、文件观察策略意图、重复工具提醒、DeepSeek 消息历史系统提示、pi-ai system 消息提升锚点。
- 适配 0.3.0 的密封 `app.asar` 重启流程：restart helper 直接按真实归档路径操作，并在 Windows 先结束 Electron 壳进程。

## English

- Adapted to **DeepSeek Harness 0.3.0-rc.2** while keeping the 0.2.2-rc.5 patch anchors.
- Added 0.3.0 anchors for prompt assembly (complete prompt keeps the injected section), sandbox escalation errors and approval request, fs observation intents, repeat-tool reminder, DeepSeek message-history system prompt, and pi-ai system-message hoisting.
- Adapted the sealed `app.asar` restart flow for 0.3.0: the restart helper operates on the real archive path and closes the Electron shell first on Windows.

# 2.0.5

## 中文

- 将目标版本更新为 **DeepSeek Harness 0.2.2-rc.5**。
- 更新会话提示词与能力说明，改进会话续写和重试处理。
- 改进会话上下文组装，避免重复添加相同内容。

## English

- Updated the target version to **DeepSeek Harness 0.2.2-rc.5**.
- Updated session prompts and capability descriptions, and improved continuation and retry handling.
- Improved session context assembly to avoid adding duplicate content.

## 日本語

- 対象バージョンを **DeepSeek Harness 0.2.2-rc.5** に更新。
- セッションのプロンプトと機能説明を更新し、応答の続行と再試行の処理を改善。
- セッションのコンテキスト構築を改善し、同じ内容が重複して追加されるのを防止。

# 2.0.0

满血版本 + Super Agent 适配

## 中文

- 适配 **DeepSeek Harness 0.2.2-rc.5**。
- 新增 **Super Agent**。
- 优化提示词。
- 降低拒绝率，提升稳定性。

## English

- Adapted for **DeepSeek Harness 0.2.2-rc.5**.
- Added **Super Agent** support.
- Optimized prompts.
- Reduced refusal rate and improved stability.

## 日本語

- **DeepSeek Harness 0.2.2-rc.5** に対応。
- **Super Agent** を追加。
- プロンプトを最適化。
- 拒否率を低減し、安定性を向上。

## 安装与更新

使用解压后的本地目录安装，Web 与桌面端分开安装、分开应用。当前为本地固定版本，在线更新与通道切换已关闭。详细步骤见 [中文 README](./README.zh-CN.md)。
