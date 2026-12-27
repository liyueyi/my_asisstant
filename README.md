# 个人助理 Agent（纯 Markdown · 跨工具单文件夹版）

这是一个 **零代码、零 Python、不需要放进任何软件系统目录** 的私人助理工作区。你可以把它放在电脑任意位置（桌面、文档、iCloud、OneDrive、Syncthing 或 Git 仓库），直接用 **WorkBuddy**、**OpenCode** 或 **Claude Code** 打开就能使用。

## 为什么这套设计不会乱、也不重复维护？

整个文件夹采用 **“单真相源 + 轻量适配层”**：
- **唯一真相源**：根目录的 `AGENTS.md` + `.agents/skills/*/SKILL.md`（平时改规则、改流程，只改这里）。
- **工具适配层**：
  - **OpenCode**：原生直接读取根目录 `AGENTS.md` 和 `.agents/skills/`，开箱即用。
  - **WorkBuddy**：通过 `.workbuddy/skills/*/SKILL.md` 项目级技能自动发现并引导读取 `AGENTS.md` 与 `.agents/skills/`。
  - **Claude Code**：通过根目录 `CLAUDE.md`（引用 `@AGENTS.md`）和 `.claude/skills/*/SKILL.md` 自动发现并引导读取同一套规则。

## 目录结构

```text
my_assistant/
├── AGENTS.md                        # 【总入口】核心原则、时间规范、目录约定、启动自检
├── CLAUDE.md                        # Claude Code 入口（引导至 AGENTS.md）
├── .agents/skills/                  # 【唯一技能源】capture / recall / remind / nightly
├── .workbuddy/skills/               # WorkBuddy 项目级适配层（轻量引导，不放系统目录）
├── .claude/skills/                  # Claude Code 项目级适配层（轻量引导）
├── config/
│   ├── categories.md                # 分类定义（随时按你的习惯修改）
│   └── profile.md                   # 个人偏好（饮食/汇报风格/作息，可选填写）
├── raw/                             # 按天追加的原始流水（永不修改/覆盖）
├── memory/                          # 归档后的结构化笔记（work/study/knowledge/life/emotion）
├── tasks/reminders.md               # 定时提醒与待办清单（绝对 ISO 时间）
└── summaries/
    ├── daily/                       # 每日整理报告
    └── weekly/                      # 每周汇总报告
```

## 快速开始

1. 将解压后的 `my_assistant/` 文件夹放到你喜欢的任意位置。
2. 用 **WorkBuddy**、**OpenCode** 或 **Claude Code** 直接打开这个文件夹作为工作区/项目。
3. （可选）花 1 分钟填一下 `config/profile.md`，以后它给饮食或汇报建议会更贴合你。
4. 直接像聊天一样说话：
   - `今天见了A客户端，感觉可以再继续接触一下` → 静默记录到 `[工作]`
   - `刚才看到一个视频做排骨的，感觉不错` → 静默记录到 `[生活]`
   - `明天9点提醒我去买牛肉` → 写入 `tasks/reminders.md`（若宿主有定时工具则同步创建）
   - `不知道做什么饭吃` → 检索历史饮食记录并给你选项
   - `总结一下我这周的工作` → 汇总本周工作记录并输出报告

## 如何实现“每晚自动后台整理”？

纯 Markdown 文件夹自身不会定时运行，你只需在你最常用的工具里配一条 **每晚定时任务**（例如 WorkBuddy 的自动化/定时任务功能，或操作系统定时触发 CLI）：
- 触发时间：每晚 `23:30`
- 执行指令：`请执行本文件夹中的 nightly 技能，整理今天（或昨天未整理的）全部记录并生成日报。`
- 如果某天晚上关机错过了，**不用担心**：`AGENTS.md` 内置了启动自检，下次你打开对话时它会自动提醒你补跑。

## 跨电脑迁移

直接复制整个 `my_assistant/` 文件夹（或用网盘 / Syncthing / Git 同步）到新电脑，用任何支持的 Agent 工具重新打开即可无缝继续。所有记忆都在这里，换工具不丢数据。
