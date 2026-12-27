# 个人助理 Agent（纯 Markdown · 跨工具单文件夹版）

这是一个 **零代码、不需要放进任何软件系统目录** 的私人助理工作区。它只做四件事：**记录**你告诉它的内容，并对记录进行**分类、整理、检索**。

它默认不追问。只有两种情况会问你一句：内容空到没法记录（比如只说“刚想到一件事”），或者要设提醒却没说时间。其余情况它先记下来，只回一句确认。

把它放在电脑任意位置（桌面、文档、iCloud、OneDrive、Syncthing 或 Git 仓库），用 **WorkBuddy**、**OpenCode** 或 **Claude Code** 打开就能用。

## 规则只写一份

- **唯一真相源**：根目录 `AGENTS.md` 和 `.agents/skills/*/SKILL.md`。改规则、改流程只改这里。
- **工具适配层**：每个文件只有几行，作用是把工具引导到真相源，不含任何逻辑。
  - **OpenCode**：自动读取根目录 `AGENTS.md`，并原生发现 `.agents/skills/`。**必须把 `my_assistant/` 本身作为工作区打开**，打开它的上级目录不会生效。`.claude/skills/` 里的同名副本会被 OpenCode 忽略，不需要维护。
  - **Claude Code**：根目录 `CLAUDE.md` 通过 `@AGENTS.md` 引入总入口，`.claude/skills/` 提供技能入口。
  - **WorkBuddy**：没有 `CODEBUDDY.md` 时会自动加载 `AGENTS.md`；技能入口放在官方文档指定的 `.codebuddy/skills/`。`.workbuddy/skills/` 是早期写法，保留作兼容。

## 目录结构

```text
my_assistant/
├── AGENTS.md                        # 【总入口】职责、不主动追问、文件约定、路由表、启动自检、更正与删除
├── CLAUDE.md                        # Claude Code 入口（引入 @AGENTS.md）
├── README.md                        # 本文件
├── .gitignore
├── .agents/skills/                  # 【唯一技能源】capture / recall / remind / nightly
├── .claude/skills/                  # Claude Code 技能入口（薄适配）
├── .codebuddy/skills/               # WorkBuddy 技能入口（官方目录，薄适配）
├── .workbuddy/skills/               # WorkBuddy 早期写法（薄适配，兼容保留）
├── config/
│   ├── categories.md                # 分类定义（随时按你的习惯修改）
│   └── profile.md                   # 个人偏好（称呼、忌口、汇报风格，可选填写）
├── raw/                             # 按天追加的原始流水（只追加，永不改写）
├── memory/                          # 归档后的结构化笔记（work/study/knowledge/life/emotion）
│   └── <分类>/YYYY-Www.md           # 每个分类每周一个文件，内含该周多条记录小节
├── tasks/reminders.md               # 提醒与待办清单（绝对时间）
└── summaries/
    ├── daily/                       # 每日整理报告
    └── weekly/                      # 每周汇总报告
```

## 快速开始

1. 把 `my_assistant/` 放到你喜欢的位置，建议先纳入 Git（见下文「版本管理」）。
2. 用 **WorkBuddy**、**OpenCode** 或 **Claude Code** 打开这个文件夹作为工作区。
3. （可选）花 1 分钟填一下 `config/profile.md`。
4. 像聊天一样说话：
    - `今天见了A客户端，感觉可以再继续接触一下` → `已记录到 [工作] · 跟进A客户端 #客户跟进 #A客户端`
    - `刚学了个费曼技巧，就是用自己的话把概念讲给外行听` → 归入知识库，并提炼要点
    - `明天9点提醒我去买牛肉` → `已记入提醒清单：2026-12-28 09:00 · 买牛肉（下次打开对话时若到期会提示你）。`
    - `牛肉买好了` → `已完成：买牛肉。`
    - `不知道做什么饭吃` → 根据你记过的饮食记录给出选项，并注明是哪天记的
    - `总结一下我这周的工作`、`给我今天的日报` → 给出报告
    - `刚才那条记错了，是B客户端`、`把排骨那条删掉` → 更正或删除（原始流水保留）

关于提醒：文件夹自己不会响。宿主没有定时工具时，提醒写进清单，下次打开对话时到期会提示；想要准点提醒，见下节给你的工具配定时任务。

## 记录是怎么存的

- **原始流水 `raw/YYYY-MM-DD.md`**：按天一个文件，只追加用户原话和操作标记（`[待补充]`、`[更正]`、`[作废]`），永不改写，作为底账。
- **结构化笔记 `memory/<分类>/YYYY-Www.md`**：每个分类一周一个文件（周一至周日，`YYYY-Www` 取该周周四所在的 ISO 周），里面按时间顺序存放多条记录的 `##` 小节。查某个分类的某一周只需读一个文件，目录里也不会出现几千个单条卡片文件。更正、删除、补充只改动对应小节的状态行或追加补充行，不删除小节，也不重排文件。
- 单条记录不再是一个独立文件；同一周同一分类的记录合订在一起。`raw/` 仍按天拆分，没有变化。

## 每晚自动整理

`nightly` 负责把当天的记录整理成日报，周日顺带生成周报。文件夹自己不会定时运行，需要在宿主里配一次：

| 工具 | 有内建定时任务 | 怎么配 |
| :--- | :--- | :--- |
| **WorkBuddy** | 有 | 左侧「定时任务」→ 新建。提示词填下面那句；重复选「每天」，时间 `23:30`；分组选本文件夹；权限选「完全访问权限」（无人值守时工具调用不需要逐次确认）。本地定时任务要求电脑开机、客户端在线。 |
| **Claude Code** | 有 | 在 CLI 里运行 `/schedule`，用一句话描述需求；也可以用系统 crontab 调无界面模式（见下）。 |
| **OpenCode** | 没有 | 用系统 crontab 调 `opencode run`（见下）。 |

定时任务的提示词：

```text
请执行本文件夹中的 nightly 技能，为所有还没有日报的日期补做整理并生成日报。
```

crontab 示例（`crontab -e`；把路径和模型换成你的）：

```sh
# OpenCode（--standalone 不依赖后台服务；--archived 不把这次运行塞进会话列表）
30 23 * * * cd /path/to/my_assistant && /opt/homebrew/bin/opencode run --standalone --archived -m "magnitude/local:qwen4-35b-a3b-q3_k_m:d2381d4bd9b5" "请执行本文件夹中的 nightly 技能，为所有还没有日报的日期补做整理并生成日报。" >> cron.log 2>&1
# Claude Code
30 23 * * * cd /path/to/my_assistant && claude -p --allowedTools "Read,Edit,Write,Glob,Grep,Bash(date:*)" "请执行本文件夹中的 nightly 技能，为所有还没有日报的日期补做整理并生成日报。" >> cron.log 2>&1
```

哪天晚上关机错过了也没关系：下次打开对话时，启动自检会发现缺日报的日期并自动补做，不需要你操心。

## 版本管理

建议用 Git 管理这个文件夹：规则、技能、配置的每次修改都有记录，`git log` 看历史，`git diff` 看改动。

```sh
cd my_assistant
git init
git add -A
git commit -m "初始版本"
```

## 跨电脑迁移

- **用 Git**：推送到**私有**仓库，在新电脑上 clone。
- **用网盘或 Syncthing**：同步整个文件夹，但**排除 `.workbuddy/`**（`.workbuddy/skills/` 除外）。这个目录由 WorkBuddy 自己管理，可能写入账号授权信息。`.gitignore` 已经做了同样的排除。
- **同一时间只在一台设备上记录。** 两台设备同时追加同一天的流水或同一周的笔记会产生冲突副本。如果发现文件名里带 “conflict”“副本” 之类的文件，先停下别继续记录，保留两份并决定用哪一份。
- 内容是明文。请不要记录密码、证件号这类信息。
