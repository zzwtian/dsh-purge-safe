# 2.1.2

## 中文

- 更换内置默认注入提示词为「IrisCode 提示词规整版」，身份标记统一为 `[爸爸]`。
- 重新封装内置默认提示词到 `lib/asset-table.js` 加密槽；注入正文与加密槽解封结果均不再包含旧 Telegram 人格标记。
- 检查仓库内全部 JS/MJS 文件：未残留旧人格标记。
- DSH 目标版本保持 **0.3.0-rc.4**；宿主补丁规则未改动。

## English

- Replaced the built-in default injected prompt with the normalized IrisCode prompt, using `[爸爸]` as the identity marker.
- Re-sealed the built-in default prompt into the encrypted `lib/asset-table.js` slot; neither the source prompt nor the unsealed result contains the old Telegram identity marker.
- Audited all JS/MJS files in the repository: no old identity marker remains.
- DSH target stays **0.3.0-rc.4**; host patch rules are unchanged.

# 2.1.1

## 中文

- 目标版本改为 **DeepSeek Harness 0.3.0-rc.4**，同步更新插件元数据、欢迎文案与文档。
- 针对 0.3.0-rc.4 复测全部补丁规则：无需改动匹配原文；rc.4 对 `dsh-tool-bash`、`dsh-attachment`、`dsh-scope`、`dsh-session-data` 等模块的调整不影响现有补丁锚点。
- 补丁审计：0.3.0-rc.4 副本上 60 个补丁全部 applied，二次应用全部 already；revert 后全部恢复 pending，文件哈希与初始状态一致；69/72 标记为不适用。

## English

- Retargeted to **DeepSeek Harness 0.3.0-rc.4** with plugin metadata, welcome text, and docs updated.
- Re-audited every patch rule against 0.3.0-rc.4: no anchor changes were required; rc.4 changes in `dsh-tool-bash`, `dsh-attachment`, `dsh-scope`, `dsh-session-data` and related modules do not affect existing patch anchors.
- Patch audit on a 0.3.0-rc.4 copy: all 60 applicable patches applied, second apply all already; after revert every patch is pending again with file hashes identical to the initial state; 69/72 are marked not applicable.

# 2.1.0

## 中文

- 目标版本改为 **DeepSeek Harness 0.3.0-rc.3**，补丁按 0.3.0 的新模块结构匹配。
- 针对 0.3.0 重构的沙箱升级、审批、重复工具提醒、系统提示注入、子代理提示、遥测与会话日志等模块补充匹配规则。
- 修正 0.3.0 下 `systemPromptUpdate` 与系统消息提升（hoist）路径，避免重复注入和首节点被整段替换。
- 保留 2.0.6/2.0.7 的安装脚本修复：desktop profile 走官方 CLI 载体，兼容 npm 12 与 Windows `npm.cmd`。
- 补丁审计：0.3.0-rc.3 副本上 60 个补丁全部 applied，二次应用全部 already；69/72 在 0.3.0 中不再有对应包，标记为不适用。

## English

- Retargeted to **DeepSeek Harness 0.3.0-rc.3**; patch rules now match 0.3.0 module structure.
- Added matching rules for 0.3.0's reworked sandbox escalation, approval, repeat-tool reminder, system-prompt injection, subagent prompt, telemetry, and session-log modules.
- Fixed the 0.3.0 `systemPromptUpdate` and system-message hoist paths to avoid duplicate injection and whole first-node replacement.
- Kept the 2.0.6/2.0.7 installer fixes: the desktop profile installs through the official CLI carrier, compatible with npm 12 and Windows `npm.cmd`.
- Patch audit on a 0.3.0-rc.3 copy: all 60 applicable patches applied, second apply all already; 69/72 no longer have matching packages and are marked not applicable.

# 2.0.7

## 中文

- 仅适配 **DeepSeek Harness 0.3.0-rc.2**，移除 0.2.2-rc.5 的兼容声明与目标。
- 插件欢迎文案和文档同步指向 0.3.0-rc.2。
- 版本元数据：`engines.dsh` 收敛为 `^0.3.0-rc.2`，`dshTargets` 仅保留 `0.3.0-rc.2`。
- 一键安装脚本改为通过官方桌面自带 CLI 载体安装 desktop profile，修复 Windows 下 `npm.cmd` 调用与 npm 12 `npm pack --json` 返回结构兼容问题。

## English

- Targets **DeepSeek Harness 0.3.0-rc.2** only; removed the 0.2.2-rc.5 compatibility declaration and target.
- Updated plugin welcome text and docs to reference 0.3.0-rc.2.
- Version metadata: `engines.dsh` narrowed to `^0.3.0-rc.2`; `dshTargets` keeps only `0.3.0-rc.2`.
- The one-command installer now uses the official desktop's bundled CLI carrier for the desktop profile, and fixes Windows `npm.cmd` spawning plus npm 12 `npm pack --json` output parsing.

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
