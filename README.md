# make-knowledge-cards

一个开源的 Agent Skill，把文章、博客、笔记或本地 Markdown/TXT 文件转换成 5～8 张结构化知识卡片，用于快速复习。

## 1. 项目解决什么问题

读文章时最怕两件事：一篇几千字读完只记住零散片段，或者收藏了一堆好文却从没回顾过。这个 Skill 解决的就是「读完留不下、回顾没抓手」的问题——它把一篇文章真正值得记住的知识点提取出来，每张卡片只讲一个知识点，让你可以在 30 秒内复盘一篇文章的核心。

它适用于任何兼容 Agent Skill 标准的 AI 助手（Codex、Claude、Cursor 等）。AI 读到文章后自动按本 Skill 的指令生成卡片，无需用户手动整理。

## 2. 主要功能

- **提取关键知识**：从文章中挑选真正重要的知识点（定义、原理、方法、区别、证据），按对主旨的重要性排序，而非按出现顺序。
- **生成结构化卡片**：每张卡片包含四个固定字段：
  - **标题** — 3～10 个词，命名知识点本身
  - **核心知识** — 一句话陈述这个知识点
  - **简明解释** — 2～4 句话用大白话展开核心知识，引用原文证据
  - **例子/自测** — 原文中的具体例子，或一个自测问题（答案就是核心知识）
- **自动去重**：合并意思重复的点，删除过渡句和填充内容，不凑数。
- **数量自适应**：目标 5～8 张，文章太短或重复点多时输出更少，宁可 3 张强卡片也不要 8 张半数重复的卡片。
- **不编造**：每条陈述都能在原文中找到依据，禁止发明原文没有的事实、数字、人名或例子。

## 3. 安装方法

### 前置依赖

- Python 3.9+（运行项目自带的脚本工具时需要）
- PyYAML（脚本校验 YAML frontmatter 时需要）

安装 PyYAML：

```bash
python -m pip install pyyaml
```

### 把 Skill 装进你的 AI 助手

将 `skills/make-knowledge-cards` 整个文件夹复制到你 AI 助手的 Skill 目录下。不同助手的目录不同，常见位置：

| 助手 | Skill 目录 |
|------|-----------|
| Codex | `.agents/skills/` |
| Claude Code | `.claude/skills/` |
| 其他兼容标准的产品 | 参见各自文档 |

装好后，AI 在每次对话开始时会扫描所有已安装 Skill 的 frontmatter（`name` + `description`），根据 `description` 判断是否激活本 Skill。

### 从源码重新生成（可选）

如果想从模板重新初始化这个 Skill，或修改后重新生成 UI 元数据：

```bash
# 重新初始化（注意：目标目录不能已存在）
python scripts/init_skill.py make-knowledge-cards --path skills \
  --interface display_name="Make Knowledge Cards" \
  --interface short_description="Turn articles into 5-8 concise knowledge cards"

# 修改 SKILL.md 后重新生成 agents/openai.yaml
python scripts/generate_openai_yaml.py skills/make-knowledge-cards
```

## 4. 使用方法

### 输入

两种方式任选其一：

1. **直接粘贴文章** — 把文章正文粘贴到对话里，说一句「做成知识卡片」即可。
2. **给本地文件路径** — 提供 `.md` 或 `.txt` 文件的路径，AI 读取后生成卡片。

**不支持**：网页抓取、PDF、Anki 导出、图形界面。如果给了 URL 或 PDF，AI 会停下来提示只支持粘贴文本和本地 `.md`/`.txt` 文件。

### 输出格式

每张卡片严格按下面的结构输出，所有卡片在一条 Markdown 回复中依次列出，开头一行写明来源（标题、主题、字数），结尾给出卡片总数：

```
## Card N: <标题>

**核心知识:** <一句话陈述>

**简明解释:** <2～4 句话展开>

**例子/自测:** <具体例子或自测题，用 例子: 或 自测: 标明>
```

## 5. 输入输出示例

### 示例 A：英文短文（输出少于 5 张）

**输入：**

```
请把下面这段文章做成知识卡片：

> The spacing effect shows that distributing study sessions across time
> produces stronger memory than massed practice. Cramming feels
> productive because it creates short-term fluency, but that fluency
> fades within hours. In a 2008 study, students who reviewed material
> at one-day intervals recalled 35% more after a week than those who
> studied everything in one session.
```

**输出：**

```
Source: excerpt on the spacing effect · ~60 words

## Card 1: The Spacing Effect

核心知识: Distributing study sessions across time produces stronger
long-term memory than massed practice.

简明解释: Spacing out reviews beats cramming because the brain
consolidates memories during the gaps between sessions, not during
the sessions themselves. Total study time matters less than how that
time is distributed.

自测: What produces stronger long-term memory—massed practice or
spaced practice?

## Card 2: Cramming Feels Productive but Fades Fast

核心知识: Massed practice creates short-term fluency that fades
within hours.

简明解释: Repeated exposure in one sitting builds familiarity that
feels like mastery, but this fluency is shallow and decays quickly,
leaving little durable retention.

例子: Students who cram may perform well on an immediate quiz yet
forget most of the material within hours.

## Card 3: Spaced Study Outperforms by 35%

核心知识: In a 2008 study, one-day-spaced review led to 35% more
recall after a week than a single massed session.

简明解释: The advantage of spacing is large and durable, confirming
the effect is not just subjective—it is a quantifiable gain in
retention measurable after a full week.

自测: What recall advantage did spaced study show over massed study
after one week in the 2008 study?

3 cards.
```

> 文章只有约 60 词，真正独立的知识点只有 3 个，所以输出 3 张而非凑到 5 张。

### 示例 B：中文寓言（完整流程）

**输入：**

```
把下面这篇文章做成知识卡片：（粘贴龟兔赛跑全文）
```

**输出节选：**

```
Source: 龟兔赛跑 · ~700 字

## Card 1: 骄兵必败

核心知识: 即使天赋再好，骄傲自满也会导致失败。

简明解释: 兔子是森林里跑得最快的，却因为骄傲而嘲笑乌龟、
轻敌睡午觉，最后输掉比赛。天赋是优势，但骄傲会让人低估对手、
放松警惕，把优势变成劣势。

例子: 兔子跑到半路，觉得乌龟天黑了都还爬不到，就在树下躺下
睡午觉，结果被乌龟超越。

## Card 2: 轻敌的致命误判

核心知识: 轻视对手会让人做出致命的错误判断。

简明解释: 兔子跑到半路回头看不见乌龟，就认定对手天黑也到不了，
决定睡午觉。这个判断直接导致他输掉比赛。乌龟的速度从头到尾
没变，是兔子的轻敌改变了结果。

自测: 兔子在半路上做了什么致命的错误决定？

...（共 5 张）...

5 cards.
```

更多完整示例见 `tests/` 目录：

| 测试文章 | 期望输出 | 说明 |
|---------|---------|------|
| `tests/test_article_git.md` | `tests/output_git.md` | 技术文章，~400 词，5 张卡片 |
| `tests/test_article_short.md` | `tests/output_short.md` | 短文本，~50 词，2 张卡片（测试不凑数） |
| `tests/test_article_deep_work.md` | `tests/output_deep_work.md` | 中文文章，~600 字，6 张卡片 |

## 项目结构

```
make-knowledge-cards/
├── skills/
│   └── make-knowledge-cards/      # Skill 本体
│       ├── SKILL.md                # 入口文件：frontmatter + 工作流指令
│       └── agents/
│           └── openai.yaml         # UI 元数据（display_name / short_description）
├── scripts/                        # 官方 Skill 开发工具
│   ├── init_skill.py               # 从模板初始化新 Skill
│   ├── generate_openai_yaml.py     # 生成/更新 agents/openai.yaml
│   └── quick_validate.py           # 校验 Skill 结构是否合法
├── tests/                          # 测试文章与期望输出
│   ├── test_article_git.md
│   ├── test_article_short.md
│   ├── test_article_deep_work.md
│   ├── output_git.md
│   ├── output_short.md
│   └── output_deep_work.md
└── README.md
```

## 开发与校验

```bash
# 校验 Skill 结构是否合法（检查 frontmatter、命名规则等）
python scripts/quick_validate.py skills/make-knowledge-cards
```

## License

MIT — 详见 [LICENSE](LICENSE)
