# Personalized LLM Wiki

> 一个 Claude Code / Cherry Studio Skill，帮你一键初始化定制化的 LLM-Wiki 知识库。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 这是什么？

**LLM-Wiki** 是 [Andrej Karpathy](https://github.com/karpathy) 提出的一个知识库架构概念——不是传统的 RAG（检索增强生成），而是让 LLM **增量构建并持续维护**一个结构化的、互联的 Markdown 知识库。LLM 负责所有的摘要、交叉引用、索引维护和一致性检查，人类负责策展素材和提出问题。

这个 Skill 做的事情就是：**把 Karpathy 的抽象概念变成一个能直接用的、高度定制的知识库。**

它会访谈你——了解你的领域、素材类型、工具偏好、规模预期——然后生成：

- 适配的 **目录结构**
- 定制的 **CLAUDE.md**（Schema 层，内嵌 10 条防坑铁律）
- 各类型的 **页面模板**（含 frontmatter、章节规范、字数指导）
- 初始的 **index.md** 和 **log.md**
- 可选：配套的 **维护 Skills**（ingest、query、lint、deep-lint）

## 10 条核心铁律

这些铁律来自 LLM-Wiki 社区的真实使用经验——每一条背后都有一个被坑过的用户。生成的每一个知识库都会内嵌这些规则：

| # | 铁律 | 防止的问题 |
|---|------|-----------|
| 1 | **raw/ 绝对只读** — 原始资料 AI 永远不能修改 | AI 编辑了原始股东信，知识水源被污染 |
| 2 | **溯源到行号** — 数字/结论必须原文引用 + `(raw/xxx.md, L128)` | "47.2%" 被 AI 重述为"接近一半"，逐级漂移 |
| 3 | **不删除，标矛盾** — 新旧信息冲突时保留两者，标注演化 | 删除旧的决策记录后，再也找不到当初的判断依据 |
| 4 | **三不/三要** — 不修改原资料、不删内容、不建重复页；要加内链、要标注出处、要更新索引 | 规则模糊 → AI 自由发挥 |
| 5 | **双层日志** — 每页内嵌更新日志 + 集中操作日志 | 查一个页面的变更历史要大海捞针 |
| 6 | **≥3 入链** — 新页面必须被至少 3 个其他页面链接 | 新建了页面但没人能找到——孤岛 |
| 7 | **确定性检索 + 概率性推理** — 把"找"和"想"分开 | Wiki 超过 50 页后 AI 开始"忘记"早期内容 |
| 8 | **流程嵌入** — 每个工作流入口嵌入原则提醒 | AI 在长会话中"忘记"了规则 |
| 9 | **人类负责验证** — AI 维护，人类做判断 | AI 自信地输出错误内容，且 wiki 页面内部一致，难以发现 |
| 10 | **定期体检** — 常规 Lint（每周）+ 深度体检（每月随机抽 5 页 vs 原文） | 常规 Lint 只检查 wiki 内部一致性，检不出 wiki 和原文的漂移 |

## 快速开始

### 安装

**Claude Code / Cherry Studio：**

将此仓库克隆到本地，然后将 `SKILL.md` 所在目录注册为 skill：

```bash
git clone https://github.com/AtreideJZ/personalized-llm-wiki.git
```

在 Claude Code 中，将 skill 目录放入 `.claude/skills/` 下，或通过 Cherry Studio 的 skill 管理面板导入。

### 使用

对 AI 说：

```
帮我建一个 LLM-Wiki
```

Skill 激活后，AI 会通过 5-6 个问题了解你的需求：

1. **用途** — 研究 / 个人成长 / 读书 / 商业团队 / 自定义
2. **素材类型** — 论文、文章、会议记录、日记、书籍章节...
3. **输出格式** — Markdown / 幻灯片 (Marp) / 图表 / Dataview 查询
4. **工具环境** — Obsidian / Git / 搜索引擎 (qmd、grep)
5. **规模** — 小型 (<50 源) / 中型 (50-200) / 大型 (200+)
6. **起点** — 从零开始 / 已有素材

然后 AI 会生成一个完整可用的知识库，并告诉你怎么开始使用。

## 四大领域模板

```
研究 (Research)              个人 (Personal)
├── summaries/               ├── journal/
├── entities/                ├── goals/
├── concepts/                ├── habits/
├── hypotheses/              ├── insights/
├── experiments/             ├── books/
└── comparisons/             ├── podcasts/
                             └── projects/

读书 (Book)                  商业 (Business)
├── characters/              ├── projects/
├── themes/                  ├── meetings/
├── plots/                   ├── decisions/
├── chapters/                ├── knowledge/
├── quotes/                  ├── competitors/
├── timeline/                └── glossary/
└── analysis/
```

每个领域的模板都预定义了页面类型、frontmatter 字段和章节结构——但都会被你的访谈回答进一步定制。

## 生成的知识库结构

```
my-wiki/
├── raw/                      # 原始素材（AI 不可修改）
│   └── assets/               # 图片等附件
├── wiki/                     # AI 维护的知识页面
│   ├── .templates/           # 页面模板（隐藏目录）
│   ├── index.md              # 内容索引（AI 维护）
│   ├── overview.md           # 全局综述（AI 维护）
│   ├── summaries/            # 素材摘要页
│   ├── entities/             # 实体页
│   ├── concepts/             # 概念页
│   └── ...                   # 领域特定的其他目录
├── log.md                    # 操作日志
└── CLAUDE.md                 # Schema — 控制 AI 行为的核心文件
```

## 设计哲学

- **Schema 是最重要的产出物。** 目录结构谁都能建。真正决定知识库能不能长期健康的，是 CLAUDE.md 里写得好不好的规则和模板。这个 Skill 最大的价值，是把 LLM-Wiki 社区的踩坑经验预先编码进了 Schema。
- **铁律不可妥协。** 每一条铁律都是"绝对"的——用"永远不"而不是"尽量避免"。AI 只认规则。规则写得模糊，它就自由发挥；规则写得绝对，它就老老实实。
- **定制优先于预设。** 研究 wiki 和个人成长 wiki 长得完全不一样。访谈 + 领域模板 = 用起来顺手的知识库。

## 与其他实现的对比

Karpathy 的 Gist 发出后，社区长出了几十个实现：Obsidian 插件、macOS 桌面应用、Claude Code Skills、微信机器人等。与本 Skill 的区别：

- **obsidian-llm-wiki** 等插件：关注 Obsidian 内的 UI 交互。本 Skill 关注 Schema 层的初始化——你可以在 Obsidian 里用，但 Schema 是独立的。
- **OpenWiki** 等桌面应用：提供一体化的 GUI。本 Skill 是纯文件方案——wiki 就是 Markdown 文件，用 Git 管理版本，工具链你说了算。
- **其他 Claude Code Skills**：多数是单一操作的（如 ingest 或 lint）。本 Skill 是**初始化器**——它生成定制的 Schema 和配套 Skills，而不预设你用什么工作流。

## 参考来源

- [Karpathy — LLM Wiki (original Gist)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — 原始概念
- [LLM Wiki 养了三周，开始出毛病了](https://mp.weixin.qq.com/s/Zoqc9uizk6NsGgAW3ItOTw) — 知识漂移、孤岛、搜索问题的发现与解决
- [LLM WIKI 知识库 7 个避坑指南](https://mp.weixin.qq.com/s/lPFDirdrt2VWS6nLbQMasg) — 边界设定、模板细化、证据标注、审核流程、版本管理等
- [给你的 LLM Wiki 加上体检和防漂移](https://mp.weixin.qq.com/s/OTH9rIK7ZeBzK4yvtDvCjA) — Lint 工作流和防漂移实操
- [qmd](https://github.com/tobi/qmd) — 本地 Markdown 搜索引擎

## License

MIT
