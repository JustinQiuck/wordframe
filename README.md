# Wordframe

**One word. One conceptual poster. Not image generation — thought translation.**

一个词，一张概念海报。不是生成图片，是翻译思想。

---

**English** | [中文](#中文文档)

---

## What is Wordframe?

Wordframe is an AI-powered **minimalist conceptual poster generation framework**. Feed it any character, word, phrase, or short sentence — it deeply analyzes the meaning first, then translates it into a minimalist, high-concept, visually striking graphic poster.

It is **not** "yet another image generation tool." It is a **text → visual translation system** designed as an AI agent skill.

### The Problem It Solves

Most AI image generators produce "pretty but hollow" visuals. Wordframe enforces a rigorous **6-step analytical process** — understanding core meaning, emotional tone, semantic tension, cultural associations, and carrier mapping — **before** any visual decision is made. Every pixel serves the word.

## 4 Built-in Style Presets

Each style differs in at least 2 dimensions (color temperature, whitespace, text role, texture, energy):

| Style | Vibe | Energy |
|-------|------|--------|
| **Posthuman Minimal** | Cold restraint, detachment, archival | Very Low |
| **Editorial Publishing** | Cultural, literary, publishing texture | Medium |
| **Japanese High-Energy** | Suppressed explosion, critical tension | High |
| **Constructivist** | Geometric, dynamic, revolutionary | High |

Every style passes a **6-module quality contract** (philosophy → visual system → iron laws → case studies → prompt guide → reference assets) before being marked production-ready.

## Core Workflow: 6-Step Rigorous Translation

**No skipping. No shortcuts.**

1. **Deep Word Understanding** — 6-point mandatory analysis (literal meaning, emotional tone, semantic tension, visual logic, abstract→concrete carrier mapping, cultural associations)
2. **Composition Logic** — Universal composition principles + style-specific motif injection
3. **Image Expression Logic** — Metaphor that's understandable yet deep; every element serves the word
4. **Typography Logic** — Text as the absolute first visual layer; growth, not decoration
5. **Output Quality Check** — Strong graphic design feel + minimalism + concept + recognizability
6. **Style Consistency Check** — Does this style genuinely serve the word's emotional core?

## Key Features

- **Forced Thinking** — 6-step analysis must be completed before generation begins
- **Styles as Translation** — Styles are not decoration; they're the chosen language for expressing meaning
- **Structured Prompts** — JSON-standardized output; every visual decision is an independent field, reproducible and iterable
- **Quality Contract** — Every style preset must pass 6 modules to be marked as production-ready
- **Agent-Native** — Designed as a skill for AI coding agents (Claude Code, OpenCode, etc.)

## Project Structure

```
wordframe/
├── SKILL.md                              # Main skill entry point
├── assets/
│   └── prompts/                          # Generated prompt examples
├── references/
│   ├── INDEX.md                          # Reference file navigation
│   ├── STYLE-CONTRACT.md                 # 6-module quality contract for all styles
│   ├── design-principles.md              # Core design principles (quick reference)
│   ├── visual-bible.md                   # Visual identity guide (example)
│   ├── core-methodology/                 # Style-agnostic methodology
│   │   ├── 6-step-analysis.md            # Deep word analysis framework
│   │   ├── composition-principles.md     # Universal composition rules
│   │   └── expression-rules.md           # Image expression rules
│   ├── poster-templates/                 # Templates by input type
│   │   ├── single-letter-j.md           # Single letter input template
│   │   ├── word-to-concept.md            # Word input template
│   │   └── phrase-statement.md           # Phrase/statement input template
│   ├── prompt-templates/
│   │   └── json-output-standard.md       # JSON prompt output standard
│   └── styles/                           # Style preset system
│       ├── INDEX.md                      # Style selection decision tree
│       ├── posthuman-minimal/            # Posthuman Minimal style
│       ├── editorial-publishing/         # Editorial Publishing style
│       ├── japanese-high-energy/         # Japanese High-Energy style
│       └── constructivist/               # Constructivist style
```

Each style directory follows a unified structure:

```
styles/<style-name>/
├── STYLE.md           # (~80 lines: manifesto + iron laws + file index)
├── aesthetic-dna.md   # (18 colors + 6 material logics + 6-dimension DNA)
├── EMOTION-MAP.md     # (Emotion → material logic lookup table)
├── composition.md     # (Typography + composition motifs + element rules)
├── prompt-guide.md    # (Prompt quick reference + enhancer phrases + negative prompts)
└── cases/             # (Case studies + differentiation validation)
```

## How to Use

### As an AI Agent Skill

1. Install this skill to your agent's skill directory (e.g., `~/.config/opencode/skills/wordframe/`)
2. Tell your agent: *"Make a poster for the word 'silence', use posthuman-minimal style"*
3. The agent will read `SKILL.md`, execute the 6-step analysis, select a style, and render a structured JSON prompt
4. Use the output prompt with your preferred image generation tool (GPT Image 2, Midjourney, Flux, etc.)

### Standalone Use

1. Read `references/core-methodology/6-step-analysis.md` to understand the analytical framework
2. Choose a style from `references/styles/INDEX.md`
3. Read the style's `STYLE.md` and `prompt-guide.md`
4. Follow the 6-step process to build your own structured prompt
5. Use `references/prompt-templates/json-output-standard.md` for output formatting

## Extending Wordframe

You can create your own style presets. Each new style must fulfill the [6-module quality contract](references/STYLE-CONTRACT.md):

1. **Philosophy & Ethos** — Roots, core vibe, emotional spectrum
2. **Visual System** — Color, typography, composition motifs, element rules
3. **Iron Laws & Anti-Patterns** — Hard rules + common failure modes
4. **Case Studies** — Real examples with deep retrospectives
5. **Prompt Injection Guide** — How to inject the style's soul into prompts
6. **Reference Assets** — Visual references with rationale

## Relationship with Image Generation Tools

Wordframe handles: **Analysis → Strategy → Style Selection → Prompt Rendering**

Your image generation tool handles: **Prompt Execution → Image Generation**

Think of Wordframe as a **vertical domain expert plugin** for minimalist conceptual posters.

## Red Lines

- Skipping the 6-step word analysis
- Adding unnecessary elements for "beauty"
- Treating styles as decoration instead of translation tools
- Generating images that look "like AI art" (excessive lighting, particles, cheap cyberpunk)
- Using more than 2 font families in a single poster

## Current Status (2026-06-03)

| Style | Version | Status |
|-------|---------|--------|
| Posthuman Minimal | v2.1 | Production-Ready |
| Editorial Publishing | v2.1 | Production-Ready |
| Japanese High-Energy | v3.1 | Production-Ready |
| Constructivist | v1.1 | Production-Ready |

All 4 styles have passed cross-style differentiation validation (same word "sea wind train" tested across all styles, showing clear visual differentiation).

## License

MIT

---

> Every generation should make the viewer feel:
> **"So this word can be understood this way... and only this way."**

---

<a id="中文文档"></a>

# Wordframe 中文文档

**一个词，一张概念海报。不是生成图片，是翻译思想。**

[English](#what-is-wordframe) | **中文**

---

## Wordframe 是什么？

Wordframe 是一个 AI 驱动的**极简强概念海报生成框架**。给它任意一个字、词、词组或短句，它会先深度理解词语的内核，再将其转译为一张极简、强概念、强视觉记忆点的平面艺术海报。

它不是一个"出图工具"。它是一个**文字 → 视觉转译系统**，以 AI Agent Skill 的形式存在。

### 解决什么问题？

大多数 AI 图像生成器产出的是"好看但空洞"的图。Wordframe 强制执行一套**6 段式严谨分析流程**——先理解核心含义、情绪气质、语义张力、文化联想、载体映射，**然后**才做视觉决策。每个像素都为词语服务。

## 4 种内置风格预设

每种风格在色温、留白、文字角色、质感、构图上至少有 2 个维度拉开差距：

| 风格 | 核心气质 | 能量 |
|------|----------|------|
| **Posthuman Minimal** | 冷静克制、疏离、档案感 | 极低 |
| **Editorial Publishing** | 文化、文学、出版物质感 | 中 |
| **Japanese High-Energy** | 压抑中的爆发，极限临界张力 | 高 |
| **Constructivist** | 几何、动态、革命性 | 高 |

每种风格通过**6 模块质量契约**（宣言 → 视觉系统 → 铁律 → 案例 → Prompt 指南 → 参考资产）验证后，才标记为正式可用。

## 核心工作流：6 段式严谨转译法

**绝不跳步。没有捷径。**

1. **深度理解词语** — 6 点必做分析（核心含义、情绪气质、语义张力、视觉逻辑、抽象→具体载体映射、文化心理联想）
2. **画面构图逻辑** — 通用构图铁律 + 风格专属构图母题注入
3. **图像表达逻辑** — 隐喻可懂但有深度，所有元素服务于词义
4. **文字排版逻辑** — 文字是绝对第一视觉层，生长感而非装饰
5. **成图质量检查** — 强平面设计感 + 极简 + 概念化 + 强识别度
6. **风格一致性检查** — 这个风格是否真正服务于词语的情绪内核？

## 核心特点

- **强制思考** — 6 段式分析必须完成后才能进入生成
- **风格即翻译** — 风格不是装饰，是理解词义后选择的表达语言
- **结构化 Prompt** — JSON 标准化输出，每个视觉决策是独立字段，可复现、可迭代
- **质量契约** — 每个风格预设必须通过 6 模块验证才能标记为正式可用
- **Agent 原生** — 专为 AI 编码助手设计（Claude Code、OpenCode 等）

## 项目结构

```
wordframe/
├── SKILL.md                              # 主入口（Skill 定义文件）
├── assets/
│   └── prompts/                          # 生成的 Prompt 示例
├── references/
│   ├── INDEX.md                          # 参考文件导航
│   ├── STYLE-CONTRACT.md                 # 风格质量契约（6 模块标准）
│   ├── design-principles.md              # 设计原则（精华速查版）
│   ├── visual-bible.md                   # 视觉圣经（示例）
│   ├── core-methodology/                 # 核心方法论（风格无关）
│   │   ├── 6-step-analysis.md            # 深度词语分析框架
│   │   ├── composition-principles.md     # 通用构图原则
│   │   └── expression-rules.md           # 图像表达规则
│   ├── poster-templates/                 # 输入类型模板
│   │   ├── single-letter-j.md           # 单字母输入模板
│   │   ├── word-to-concept.md            # 词语输入模板
│   │   └── phrase-statement.md           # 短句/主张输入模板
│   ├── prompt-templates/
│   │   └── json-output-standard.md       # JSON Prompt 输出标准
│   └── styles/                           # 风格预设系统
│       ├── INDEX.md                      # 风格选择决策树
│       ├── posthuman-minimal/            # 后人类极简
│       ├── editorial-publishing/         # 编辑出版
│       ├── japanese-high-energy/         # 日式高能量
│       └── constructivist/               # 构成主义
```

每个风格目录遵循统一结构：

```
styles/<style-name>/
├── STYLE.md           # （~80 行：宣言 + 铁律 + 文件索引）
├── aesthetic-dna.md   # （18 色 + 6 材料逻辑 + 6 维 DNA）
├── EMOTION-MAP.md     # （情感→材料逻辑速查表）
├── composition.md     # （排版 + 构图母题 + 元素规则）
├── prompt-guide.md    # （提示词速查 + 强化句式 + 负面词）
└── cases/             # （案例复盘 + 差异化验证）
```

## 如何使用

### 作为 AI Agent Skill 使用

1. 将本 skill 安装到你的 Agent skill 目录（如 `~/.config/opencode/skills/wordframe/`）
2. 告诉你的 Agent："做一个'沉默'的海报，用 posthuman-minimal 风格"
3. Agent 会读取 `SKILL.md`，执行 6 段式分析，选择风格，渲染结构化 JSON prompt
4. 用输出 prompt 配合你喜欢的图像生成工具（GPT Image 2、Midjourney、Flux 等）

### 独立使用

1. 阅读 `references/core-methodology/6-step-analysis.md` 理解分析框架
2. 从 `references/styles/INDEX.md` 选择一个风格
3. 阅读该风格的 `STYLE.md` 和 `prompt-guide.md`
4. 按照 6 段式流程构建你自己的结构化 prompt
5. 使用 `references/prompt-templates/json-output-standard.md` 做输出格式化

## 扩展 Wordframe

你可以创建自己的风格预设。每个新风格必须满足[6 模块质量契约](references/STYLE-CONTRACT.md)：

1. **风格宣言** — 哲学根源、核心气质、情绪光谱
2. **视觉系统** — 色彩、排版、构图母题、元素规则
3. **铁律与反模式** — 硬性规则 + 常见失败模式
4. **案例拆解** — 真实案例 + 深度复盘
5. **Prompt 注入指南** — 如何将风格灵魂注入 prompt
6. **参考资产** — 带说明的视觉参考

## 与图像生成工具的关系

Wordframe 负责：**分析 → 策略 → 风格选择 → Prompt 渲染**

你的图像生成工具负责：**Prompt 执行 → 图像生成**

可以把 Wordframe 理解为极简强概念海报方向的**垂直领域专家插件**。

## 红线

- 跳过第一步 6 点分析直接生成
- 为了"好看"增加不必要的元素
- 把风格当成装饰而不是翻译工具
- 生成"像 AI 图"的 AI 图（过度光影、粒子、廉价赛博风）
- 在同一张海报里使用超过 2 种主要字体家族

## 当前状态（2026-06-03）

| 风格 | 版本 | 状态 |
|------|------|------|
| Posthuman Minimal | v2.1 | Production-Ready |
| Editorial Publishing | v2.1 | Production-Ready |
| Japanese High-Energy | v3.1 | Production-Ready |
| Constructivist | v1.1 | Production-Ready |

4 种风格均已通过「海风列车」同词差异化验证——同一词语在 4 种风格下产出视觉差异显著。

## 许可

MIT

---

> 每一次生成，都应该让看到的人产生：
> **「原来这个词可以这样被理解……而且只能这样被理解。」**
