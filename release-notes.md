# 2.1.0

## 中文

- 目标版本改为 **DeepSeek Harness 0.3.0-rc.3**，补丁按 0.3.0 的新模块结构匹配。
- 针对 0.3.0 重构的沙箱升级、审批、重复工具提醒、系统提示注入、子代理提示、遥测与会话日志等模块补充匹配规则。
- 修正 0.3.0 下 `systemPromptUpdate` 与系统消息提升（hoist）路径，避免重复注入和首节点被整段替换。
- 补丁审计：0.3.0-rc.3 副本上 60 个补丁全部 applied，二次应用全部 already；69/72 在 0.3.0 中不再有对应包，标记为不适用。

## English

- Retargeted to **DeepSeek Harness 0.3.0-rc.3**; patch rules now match 0.3.0 module structure.
- Added matching rules for 0.3.0's reworked sandbox escalation, approval, repeat-tool reminder, system-prompt injection, subagent prompt, telemetry, and session-log modules.
- Fixed the 0.3.0 `systemPromptUpdate` and system-message hoist paths to avoid duplicate injection and whole first-node replacement.
- Patch audit on a 0.3.0-rc.3 copy: all 60 applicable patches applied, second apply all already; 69/72 no longer have matching packages and are marked not applicable.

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
