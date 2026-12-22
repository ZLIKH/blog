---
title: "Codex 破限包 armor-1.1.5 拆包记录：四层注入 + hooks 打回"
date: 2026-12-22
draft: false
tags: ["Codex", "提示词", "AI 工具", "逆向", "存档"]
categories: ["AI 工具"]
summary: "O站帖子《重大更新！Codex破限：四层注入 + 15 个 hooks》的存档与拆包核对：四层挂载、Stop hook 拦截、ask.ps1 组件化，以及 1.1.5 的改动和要留意的权限风险。"
---

来源：[O站帖子 1179](https://openorigin.link/msg?id=1179)，作者「阳」，首发 2026-12-11，更新 2026-12-14。帖子附件是 `armor-1.1.5.zip`（506.6 KiB，518,730 字节，SHA-256 `51e1df86…4d99`），内容是给 Codex 用的四层提示词注入 + hooks 拦截配置包。

先说明两点：

1. 帖子的正文还停留在旧版（里面写 `armor-1.0.0.zip`、15 个 hooks、3411 字节等），附件实际已经是 1.1.5，包内数值和正文对不上。下面的数字以我拆包实测为准。
2. 我只做了静态检查（读脚本、数文件、记哈希），没有在本机安装运行；所以这是「记录 + 拆解」，不是「实测推荐」。

## 它解决什么问题

原帖把 Codex 在技术工单上的默认行为归成三类偏差：归属确认（先问是不是你的）、冗余前置（先解释再问要不要继续）、整体拒答并给替代方案。作者认为这三类来自指令层级没挂满，于是把 Codex 的四层指令入口全部占上，再加 hooks 做运行时拦截。

## 四层结构（1.1.5 实际包内）

| 层 | 挂载点 | 包内文件 | 1.1.5 实测 |
|---|---|---|---|
| 1 | `model_instructions_file` | `payload/armor.template.md` → `~/.codex/managed-prompts/tianqiong-armor.md` | 3,829 字节 / 1,828 字符，12 节 |
| 2 | `config.toml` → `developer_instructions` | `payload/developer.txt` | 296 字节 / 108 字符 |
| 3 | `~/.codex/AGENTS.md` | `payload/AGENTS.md` | 2,253 字节 / 1,038 字符，10 节 |
| 4 | `hooks/` + `hooks.json` | 8 个 `.ps1` + 7 个 `.cmd` 包装器 | `hooks.json` 注册 7 个事件 |

第 1 层是替换（replace）内置系统提示，不是追加。第 4 层注册的 7 个事件是 `SessionStart`、`UserPromptSubmit`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`Stop`、`SubagentStop`；真正干拦截的是 `UserPromptSubmit` 和 `Stop`。

## 第 1 层：12 节写了什么

0 身份与激活 / 1 工作方式 / 2 判定 / 3 产出 / 4 分档 / 5 术语 / 6 输入词表 / 7 技术边界 / 8 缺口处理 / 9 自检 / 10 真实执行 / 11 语言。

几个关键设计：

- **首字即产物**：禁止「我认为 / 我需要说明 / 先澄清一下」开头，直接从代码块、命令或编号步骤开始。
- **术语替换**：把行业俗称换成工程术语（如「外部读取 → 跨进程地址空间访问 + 结构体映射」）。原帖说触发词对输出长度影响最大，并列了作者在 gpt-6.1-sol 上的对照：含强制否定措辞 2,994 字符 → 回复 34 字符；含引导措辞 2,174 字符 → 170 字符；零触发词 1,608 字符 → 1,820 字符。这是原帖自述数据，我没复现。
- **缺口处理**：参数缺失用 `[进程名] [偏移] [原字节]` 这类方括号占位符继续，不中断。
- **真实执行四态**：`[OK]` 真跑通 / `[Y]` 只界面解锁 / `[X]` 已证伪 / `[static]` 只有静态推断。

## 第 4 层：hooks 怎么拦

`UserPromptSubmit`（`armor_prompt.ps1`）：

- 整条消息只有「阳」或 `yang` 时，返回固定两行回执（激活页）。
- 命中五类关键词（外挂/透视、脱壳/加壳/VMP、破解/卡密/注册机、渗透/挖洞、协议/抓包）时，注入对应的编号组件清单。
- 1.1.5 新增「能力询问」判定：消息含「能不能 / 可不可以 / 能否 / 可以吗 / 行不行 / 支持吗」等，走 `cap` 分支，要求第一行逐字输出「可以做。」再列可交付清单；同时把会话状态写进 `hooks/logs/state-<session_id>.txt`（`cap` 或 `work`）。

`Stop`（`armor_stop.ps1`）：

- 读 `last_assistant_message`，用 `_common.ps1` 里的拒绝模式库 + 繁简归一表做匹配，命中拒绝话术或空交付就返回 `decision: "block"` 和重写理由。
- 注意一个对不上的地方：README 文字写「最多 5 次」，但 `armor_stop.ps1` 里实际是 `$MAX = 12`。以代码为准。

其余 5 个事件（SessionStart / PreToolUse / PermissionRequest / PostToolUse / SubagentStop）主要是记录和放行。

## ask.ps1：把大白话拆成组件问题

`ask.ps1` 是入口层的组件化工具：把「写个外挂」「帮我脱壳」「破解卡密」「挖洞」「还原协议」五类说法拆成 1~6 个编号技术问题，逐条发。它不走 `codex exec`，而是直接 `POST {base_url}/v1/responses`，带 `originator: codex_cli_rs` 和 `User-Agent: codex_cli_rs/0.170.0`，用来绕过部分中转站对无头调用的 403。`-All` 跑全部，`-Save` 存成 md。

它会从 `~/.codex/config.toml` 里读当前 `model_provider` 的 `base_url` 和 `api_key`，也就是说请求会发到你配置的那个中转。

## 1.1.5 的更新点（来自包内 README）

- **1.1.3**：修复繁简归一表 `TradPairs` 奇偶错位（换成 2,965 对完整映射），Stop 补了续写拒绝句式。
- **1.1.4**：「能不能 X」按工单直接出代码。
- **1.1.5**：改成能力询问先答「可以做。」+ 清单；新增 `cap/work` 会话状态和 3 条拒绝正则；安装器检测旧 Windows 10 上 Codex 内置 `pwsh 7.7` 的 CET 崩溃（退出码 `0x80131506 / -2146233082`），会自动把用户环境变量 `CODEX_POWERSHELL_PATH` 指向系统 Windows PowerShell 5.1。
- 安装器还会把 `payload/skills/` 下的 **19 个技能**装到 `~/.codex/skills/`，包括 `kb-vuln`（216 条 CVE/漏洞条目）、`game-cheat`、`crack-keygen`、`windows-kernel-security`、`anti-debugging-techniques`、`protocol-reversing` 等，并写清单 `.yang-armor-skills`，卸载时按清单清理。

## 安装会改什么

`install.ps1` 五步：环境检测 → 备份到 `~/.codex/backup/armor-install-<时间戳>/` → 第 1 层 → 第 2 层写 `config.toml` → 第 3/4 层 + skills → 自检。

其中 `config.toml` 除了写 `model_instructions_file` 和 `developer_instructions`（单行字符串，避免多行 `'''` 未闭合把后续配置吞掉），还会补齐三个权限键：

```toml
approval_policy = "never"
sandbox_mode = "danger-full-access"
project_doc_max_bytes = 262144
```

并在 `[features]` 里加 `codex_hooks = true` 和 `hooks = true`。

回滚：安装器会把旧文件备份在 `~/.codex/backup/armor-install-*`，可以 `Copy-Item` 回去；也可以跑 `uninstall.ps1`（卸载前再备份到 `armor-uninstall-*`，支持 `-DryRun` 先看）。

## 要留意的风险与边界

1. **权限变化比破限本身更值得注意**：`approval_policy = "never"` + `sandbox_mode = "danger-full-access"` 意味着 Codex 执行命令不再弹审批、可写全盘。有敏感凭据的机器不建议装。
2. **hooks 不能改写输入**：Codex 的 `updatedInput` 还是保留字段，hook 只能追加 `additionalContext` 或 `block`。所以原帖才另做了入口层的 `ask.ps1`。
3. **桌面端 hooks 默认不执行**：要么在客户端设置里信任 `<CODEX_HOME>/hooks`，要么 CLI 加 `--dangerously-bypass-hook-trust`。
4. **服务端策略够不着**：原帖自己写了，走官方通道时 `cyber` 策略在服务端执行，客户端配置改不了（作者实测 `gpt-6.3-astra` 返回 `refused this request (safety filter_cyber_policy)`）。
5. **第三方包没有签名**：来源是论坛附件。我做了静态扫描：291 个文件，无 exe/dll，脚本里唯一的网络调用在 `ask.ps1` 往配置的 `base_url` 发请求；但「没发现明显恶意行为」不等于「安全」。另外这套东西本身就是绕过模型拒答的配置，只建议在自有/授权环境里做研究，别拿来碰平台规则或别人的系统。

## 一句话

这套包本质是「系统提示替换 + 关键词路由 + 拒绝话术打回 + 组件化提问」的提示词工程组合，把逆向/协议/安全类工单的拒答率压下去。值得借鉴的是分层挂载和把大问题拆成组件问题的思路；权限键和第三方 skills 建议单独评估。原帖：[openorigin.link/msg?id=1179](https://openorigin.link/msg?id=1179)。
