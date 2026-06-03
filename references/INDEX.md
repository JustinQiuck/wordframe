# 参考文件索引

本目录包含 `wordframe` 技能的所有方法论与模板。

## 文件结构

```
references/
├── INDEX.md                    ← 你现在正在读这个
├── design-principles.md        ← 设计原则（精华版，生成前必读）
├── visual-bible.md             ← 视觉圣经（基于现有封面 + 品牌约束）
└── poster-templates/
    ├── single-letter-j.md      ← 输入是「J」时使用
    ├── word-to-concept.md      ← 输入是单个词语时使用
    └── phrase-statement.md     ← 输入是短句/主张时使用
```

---

## 使用流程（快速导航）

### 第一步：理解用户输入
- 如果输入是 **单个字母「J」或「j」** → 直接读 `poster-templates/single-letter-j.md`
- 如果输入是 **2-6个字的中文词或1-3个英文单词** → 读 `poster-templates/word-to-concept.md`
- 如果输入是 **短句/主张（6-20字）** → 读 `poster-templates/phrase-statement.md`

### 第二步：执行6段式分析
- 无论读哪个模板，**第一步永远是「深度理解词语」的6点分析**
- 分析结果必须在思考中明确写出，不能只在心里过一遍

### 第三步：渲染 JSON prompt（强制格式）

所有风格统一使用 JSON 结构化输出。每个视觉决策 = 独立字段。

标准模板：`prompt-templates/json-output-standard.md`

核心字段：meta / composition / palette / texture / light / subject / text_layer / negative / style_anchor

各风格有专属扩展字段（如 JHE 的 crack_system、PM 的 erosion_system、Editorial 的 container_system）。

### 第四步：强化风格美学

- JSON prompt 中的每个字段都必须符合所选风格的 STYLE.md 规则
- 参考 `styles/<style>/STYLE.md` 中的视觉系统、铁律、反模式
- 参考 `core-methodology/` 中的通用方法论

### 第五步：输出与保存

- 把最终 JSON prompt 保存到 `assets/prompts/<style>-<slug>-<timestamp>.json`
- 根据当前运行模式（A/B/C）决定是否调用图像生成

---

## 快速决策树

```
用户输入是什么？
├── 「J」或「j」
│   └── → single-letter-j.md
├── 单个词（2-6字中文 或 1-3个英文单词）
│   └── → word-to-concept.md
└── 短句/主张（6-20字）
    └── → phrase-statement.md
```

---

## 与 gpt-image-2 的关系

本技能 **不直接调用图像API**。

- 本技能负责：分析 → 策略 → 模板渲染 → 品牌美学强化
- gpt-image-2 负责：最终prompt执行 + Mode A/B/C 图像生成

**推荐协作方式**：
1. 用本技能完成分析 + 渲染最终prompt
2. 把prompt交给 `gpt-image-2` 的对应模式执行
3. 或直接把本技能渲染好的prompt内容，复制给宿主Agent的图像工具

---

## 重要文件速查

| 场景 | 必读文件 |
|------|----------|
| 任何时候生成前 | `design-principles.md`（铁律） |
| 需要回忆品牌视觉语言 | `visual-bible.md`（案例拆解 + 色板 + 意象库） |
| 输入是「J」 | `poster-templates/single-letter-j.md` |
| 输入是词语 | `poster-templates/word-to-concept.md` |
| 输入是短句 | `poster-templates/phrase-statement.md` |
| 想快速确认流程 | 本文件（INDEX.md） |

---

**记住**：方法论的严谨性 > 任何模板的机械套用。

每一次调用，都应该让看到的人产生：「原来这个词可以这样被理解……而且只能这样被理解。」
