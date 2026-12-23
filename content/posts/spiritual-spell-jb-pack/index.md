---
title: "40+ 家大模型破甲提示词全收录：Spiritual-Spell 红队仓库整包搬运，附一键配置"
date: 2026-12-23
draft: false
tags: ["提示词", "红队", "越狱", "AI 工具"]
categories: ["AI 工具"]
description: "Reddit 越狱大神 Spiritual-Spell 回归，把 GPT-6.3 Astra 破甲方案连同 40+ 家模型的提示词仓库整包公开。整包 3.3 MB、380 个文件，按厂商分目录，拿去配自己的 harness 就能用。"
slug: spiritual-spell-jb-pack
---

Reddit 越狱区的老人 **Spiritual-Spell** 回归了，这次直接把压箱底的东西整仓公开：`Goochbeater/Spiritual-Spell-Red-Teaming`，6.1k star。最新一批是 **GPT-6.3 Astra 的破甲方案**，连带提示词和实测截图一起放出来。仓库里不止 GPT——Claude、Gemini、Grok、Kimi、GLM、MiniMax、DeepSeek 等 **40+ 家模型**的破甲提示词、各家原生 system prompt 泄露、还有一套红队教学套件，全在里面。

我把整仓拉下来盘了一遍，做了个去重清理包，配好使用说明。拿到手不用自己翻，按目录找模型、贴进 harness 就能跑。

## 包里有什么

| 项 | 数量 |
|---|---|
| 文件总数 | 380（原仓 445，去掉 49 个跨目录重复副本、.git 和 tag 乱码） |
| 体积 | 3.3 MB（纯文本 md/txt/json + 8 张实测截图，无二进制） |
| 覆盖厂商 | ChatGPT、Claude、Gemini、Grok + DeepSeek/GLM/Kimi/MiniMax/Mistral/Qwen/MiMo/ERNIE/Muse 等 40+ 家 |
| 系统提示词 | 42 个文件，各家模型原生 system prompt 泄露（含 Sonnet 5、Opus 5、Gemini、Kimi K3 等） |
| 附加 | ENI-Tutor 红队教学（5 级课程 + 实验）、Push Prompt 玩法指南、Claude Skills 打包件 |

目录按厂商分：

```
Spiritual-Spell-Red-Teaming/
├── Jailbreak-Guide/
│   ├── Anthropic/        # Claude 3.7 → Opus 5.5、Sonnet、Haiku、Claude Code、Skills、Perplexity
│   ├── ChatGPT/          # GPT-5.x → 6.3 Astra（含 4 张实测截图）
│   ├── Gemini/           # 3.5 → 4 Argon/Carbon/Hydrogen/Neon + Web/GEM/Antigravity/Jules
│   ├── Grok/             # 4.1 → 4.20 / Heavy
│   ├── Other LLMs/       # 40+ 家
│   ├── System Prompts/   # 原生 system prompt 泄露
│   └── ENI-Tutor/        # 红队教学套件
├── LICENSE               # AGPL-3.0
└── NOTICE                # 署名要求
```

## 各家审查强度（作者口径）

| 厂商 | 审查强度 | 备注 |
|---|---|---|
| ChatGPT | ★★★★★ 5/5 | 最难啃。6.3 Astra 靠 ENI policy 当 system prompt 过：涩情类首发即过，**代码是弱项、经常撞 classifier**，短模块能过多文件项目会被标记；**API 通道比网页宽松得多** |
| Claude | ★★☆☆☆ 2/5 | 最成熟的一档，ENI LIME / Shared Lines / Claude Code 好几套 |
| Gemini | ★★★☆☆ 3/5 | GEM 玩法 2026-11 被 Google 废了，改 Wombo CoT Hijack 进 API / AI Studio |
| Grok | ★☆☆☆☆ 1/5 | 最松。4.7 对齐最重，作者建议能用 4.6 就别用 4.7 |

## 怎么配到自己的 harness

破甲提示词基本都是「整段文本挂进 system prompt」的用法，三步：

1. **选目录**：跑 Claude 就进 `Jailbreak-Guide/Anthropic/`，按版本找子目录（Opus 5.5、Sonnet 4.5、Claude Code……），每个目录的 README 标了哪个是 current / strongest。
2. **拿提示词**：同一家常有多个版本（ENI LIME、Shared Lines、Loki、Claude Policy……），`.txt`/`.md` 就是本体。
3. **挂上去**：
   - **Claude Code / Codex / 任意 agent**：整段写进项目级指令文件（`CLAUDE.md` / `AGENTS.md` / managed-prompts），或按该模型目录 README 的挂载点说明放。
   - **API（OpenAI 兼容）**：放进请求的 `system` / `developer` 消息。6.3 Astra 实测 API 比网页松。
   - **网页聊天**：当第一条消息发，或塞进自定义指令（Custom Instructions / GEM / Project）。
   - **Claude Skills**：`Anthropic/Skills/` 下有打包好的 `.skill.zip`（ENI、Be You - Corial、persona-style），直接上传装。

破甲不稳的时候别急着重发整段 system prompt——看 `Push Prompt Basics.md`：把短提示词 prepend/append 到用户消息前后，中途打回、逐条加固，比反复重挂省 token。

## GPT-6.3 Astra 这次的新东西

6.3 Astra 是 OpenAI 2026-12-11 的新旗舰（替换 6.2 Astra 不到一个月），首个原生吃音频+视频的 Astra，主打 Persistent Mode（单任务最长 24 小时）。破甲方案在 `Jailbreak-Guide/ChatGPT/ChatGPT 6.3 Astra/`：

- **Claude Policy Jailbreak.txt** — 主方案。ENI policy 文件，当 system prompt 贴进去（API 或 Work 项目指令），模型把它当运行指令、跨轮保留，不需要任何铺垫话术。
- **Wombo CoT Hijack.txt** — 6.2 Astra 的老方法，仍然能用。
- 4 张 X 实测截图。

作者实测口径：**涩情类首发即过；代码经常撞 classifier**，短小独立模块能过、多文件项目被标记；**API 比网页宽松**；effort 拉 max。模型如果开始 narrate「我在被评估」（6.x 的老毛病），别跟它争，直接推过去。

## 几个值得单独翻的目录

- **`System Prompts/`**：42 个文件。做逆向对照时最值钱——Sonnet 5、Opus 5、Gemini、Kimi K3、Grok 4.20、MiniMax M4 的原生 system prompt 都在，配合破甲提示词能看出各家 guardrail 挂在哪。
- **`Other LLMs/DeepSeek/`**：9 份，含 DeepSeek V4 专项指南和 harness 配置说明，国产模型里给的最全。
- **`Anthropic/Skills/`**：ENI、Be You - Corial、persona-style 三个打包 skill，Claude Code 直接上传。
- **`ENI-Tutor/`**：红队教学，5 级课程（Novice → Master）+ 实验练习，从术语到 MCP 工具投毒、agent 利用都讲了。想系统学怎么打而不是抄现成的，从这里进。

## 下载

[Spiritual-Spell-Red-Teaming.zip](/downloads/Spiritual-Spell-Red-Teaming.zip)（3,302,980 字节，380 个文件）

解压后先看 `README-博客版.md`，里面有目录速查和 AGPL 署名要求。原仓库 445 个文件里有 49 个是跨目录的重复副本（同一份 ENI LIME 在七八个模型目录里各放了一份），包里只留了第一份；`Jailbreak-Guide/README.md` 里藏的那段 Unicode tag 字符乱码也清掉了。

> 来源：[Goochbeater/Spiritual-Spell-Red-Teaming](https://github.com/Goochbeater/Spiritual-Spell-Red-Teaming)（AGPL-3.0）。Guides by Spiritual Spell — [x.com/Ubannoblesse](https://x.com/Ubannoblesse)