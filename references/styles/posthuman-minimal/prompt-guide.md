# Posthuman Minimal 提示词构建指南

> **前置文件**: `aesthetic-dna.md`（18色+6材料逻辑）· `EMOTION-MAP.md`（速查表）· `composition.md`（构图规则）
>
> **本文件目标**: 把 PM 的美学 DNA 翻译成 GPT Image 2 能精准执行的视觉场景描述。

---

## 核心原则：场景化，不是参数化

GPT Image 2 是"视觉场景描述者"——它需要**看到一个具体画面**，而不是读取一组参数。

| 不要这样写 | 要这样写 |
|-----------|---------|
| "text 50-70% weight" | "the text dominates the frame — massive characters leaving only traces of image behind" |
| "coverage ≤ 8%" | "barely visible code texture creeping along the edges of text strokes" |
| "human figure reduced to extreme blur" | "a faint ghost-like silhouette visible only as the faintest shadow behind the text, no face, no features, just a posture hint" |

---

## 一句话启动句（每张图必须以这句开头）

> **A dark, quiet poster where massive text is the entire visual. The background is a deep, almost-black field. Any image is reduced to the faintest trace — a ghost, a scan line, a data residue — barely visible behind or around the text. The poster feels like looking at a frozen terminal screen or an archived x-ray. No people, no objects, no photography, no 3D rendering. Pure flat graphic design.**

这句话告诉模型三件事：
1. **暗底大字** —— 视觉骨架
2. **痕迹而非图像** —— 元素处理方式
3. **终端/X光/档案** —— 氛围锚点

---

## 6种材料逻辑 → 6个场景模板

每种材料逻辑不再只是色板参数，而是一个**完整的视觉场景**，让模型"看见画面"。

### 1. 终端逻辑（Terminal）—— "深夜终端"

**场景描述**（选一句放入 prompt）：

> "Imagine a CRT computer terminal from the 1980s, turned on in a completely dark room. The screen glows with dim green phosphor light. On this screen, large characters are displayed as if they are data being read by a machine. The green text is the only source of light. Around the text, the faintest scan lines flicker. Everything outside the text area is deep dark green-black."

**关键视觉词**: CRT terminal glow · phosphor green text · dark room · scan lines · data readout

**色板锚定**: ground #1A2A20 (dark green-black) · primary #5A8A6A (phosphor green) · accent #4A6A4A (surveillance green)

**文字侵蚀补充**: "ultra-fine horizontal scan lines crossing through the text, as if the text is being displayed on a screen that is slowly degrading"

### 2. X光逻辑（X-Ray）—— "被穿透的身体"

**场景描述**：

> "Imagine an x-ray image pinned to a light box in a dark hospital corridor. The film shows bone-white structures on deep blue-black background. Now imagine the text characters are printed on this x-ray film — they appear as bone-white shapes, part of the scan itself. The text IS what is being examined. Behind the text, the faintest outline of a human ribcage or skull is barely visible, almost dissolved into the scan."

**关键视觉词**: x-ray film on light box · bone-white text · deep blue-black · clinical coldness · being examined

**色板锚定**: ground #1A1A2A (x-ray dark blue) · primary #7A8AAA (bone blue-white) · accent #4A5A7A (data stream blue)

**文字侵蚀补充**: "text edges have the slightly fuzzy quality of medical imaging — not sharp, as if the text is made of tissue being scanned"

### 3. 硅片逻辑（Silicon）—— "俯视电路板"

**场景描述**：

> "Imagine looking straight down at a printed circuit board under dim light. Copper traces form geometric paths across a dark brown-green substrate. Now imagine the text characters are etched into this circuit board — the strokes of each character ARE copper traces, part of the circuit. The text is functional, not decorative. Tiny solder points and component pads are barely visible at stroke intersections."

**关键视觉词**: PCB aerial view · copper trace text · dark brown substrate · solder points · etched not printed

**色板锚定**: ground #2A2420 (silicon brown) · primary #8A7A6A (copper grey) · accent #5A7A6A (patina green)

**文字侵蚀补充**: "text strokes have the quality of copper traces — slightly uneven, with tiny breaks and bridges where components would connect"

### 4. 真空逻辑（Vacuum）—— "绝对零度的表面"

**场景描述**：

> "Imagine the interior of a cryogenic storage chamber — absolute darkness at near-absolute-zero temperature. On the surface of something frozen solid, frost crystals have formed. The text characters appear as if written in frost on this dark surface — white, crystalline, impossibly cold. The frost is beginning to sublimate at the edges, creating tiny wisps."

**关键视觉词**: cryogenic chamber · frost text on dark surface · sublimating edges · absolute cold · preserved

**色板锚定**: ground #1A1824 (vacuum deep violet) · primary #B0B8C0 (frost white) · accent #C0C8D0 (interface highlight)

**文字侵蚀补充**: "frost crystals forming along text edges, slightly sublimating at the tips — the text is slowly disappearing into vacuum"

### 5. 磁带逻辑（Tape）—— "冷存储中降解的档案"

**场景描述**：

> "Imagine a reel of magnetic tape in a cold storage vault, slowly degrading over decades. The oxide coating is flaking off in places. Now imagine the text is recorded on this tape — the characters appear as magnetic signal, brownish against deep charcoal black. In some areas, the signal is degrading — text strokes fade or fragment where the oxide has worn away."

**关键视觉词**: cold storage vault · magnetic tape oxide · degrading signal · archiving decay · forgotten data

**色板锚定**: ground #1A1A1A (deep charcoal) · primary #7A6A58 (tape oxide brown) · accent #8A7A78 (ash grey)

**文字侵蚀补充**: "text strokes show signal degradation — tiny gaps and dropouts where the magnetic oxide has worn away, as if the text is slowly being forgotten by the storage medium"

### 6. 灰烬逻辑（Ash）—— "灾后的残余温度"

**场景描述**：

> "Imagine the aftermath of a fire in a concrete room — everything has been reduced to ash. In the ash on the dark floor, text characters are barely visible, traced in warm grey with the faintest ember-red glow in the deepest strokes. The text is what remains — not what was burned, but what survived. A faint silhouette of a human figure in the ash, barely distinguishable from the surrounding destruction."

**关键视觉词**: post-fire ash · surviving text in embers · warm grey on charcoal · residual heat · what remains

**色板锚定**: ground #1A1A1A (deep charcoal) · primary #8A7A78 (ash warm grey) · accent #6A4A44 (ember dark red)

**文字侵蚀补充**: "text strokes carry the faintest ember glow — not fire, but the memory of fire, warmth that is almost gone"

---

## 情绪→场景 快速选择

| 输入情绪 | 选这个场景 | 一句话画面 |
|---------|----------|----------|
| 数据/代码/读取 | **终端** | 深夜终端屏幕上的绿色数据 |
| 临床/凝视/穿透 | **X光** | 暗室灯箱上的骨骼色文字 |
| 硬件/电路/连接 | **硅片** | 电路板上的铜走线文字 |
| 冷冻/保存/暂停 | **真空** | 冷冻表面上霜写的文字 |
| 档案/存储/遗忘 | **磁带** | 磁带上正在降解的信号文字 |
| 残余/余温/抵抗 | **灰烬** | 灰烬中带余烬微光的文字 |

---

## 文字处理：给模型的三条铁律

这三条必须出现在每张图的 prompt 中（可以融入场景描述，不必逐字照抄）：

1. **"The text characters are enormous — they ARE the poster, not placed on it."**
2. **"Any human figure is reduced to the faintest ghost — a shadow, a blur, a heat signature — with zero facial features or body details."**
3. **"The image is flat graphic design, not photography, not 3D rendering, not illustration."**

---

## 主体图像处理（场景化）

| 输入涉及 | 怎么告诉模型 |
|---------|------------|
| 人物/身体 | "a faint human silhouette — like a heat signature on a security camera — visible only as the vaguest shape behind the text, zero features, zero details" |
| 手/局部 | "the faintest trace of a hand or body fragment — like a smudge on a scanner — barely visible inside the text's counter-spaces" |
| 机械/义肢 | "a prosthetic limb reduced to a few geometric rectangles and lines — purely abstract, like a technical diagram, not a drawn object" |
| 代码/数据 | "microscopic code-like texture growing from the edges of text strokes — like digital moss on an old terminal screen" |

---

## 负面提示词（PM 专属）

GPT Image 2 做 PM 最容易犯的 3 个错误：

```
"DO NOT show: 
1. Any recognizable human face, body, or figure — PM has people only as invisible traces, never as visible subjects
2. Any cyberpunk aesthetics — no neon, no glowing circuits, no holographic effects, no futuristic interfaces, no blue-purple gradients
3. Any photographic or 3D rendering look — this must look like a designed flat poster, not a photo of something"
```

**完整排除列表**（合并为一行，直接粘贴）：

> avoid: recognizable human figure, face, body details, cyberpunk neon, glowing circuits, holographic, futuristic UI, blue-purple gradients, particles, explosions, 3D render, photography, lens flare, cute illustration, warm healing light, anything cute or friendly, high saturation colors, figurative illustration

---

## 与其他风格的差异化锚点

在 prompt 末尾加一句，确保模型不会滑向其他风格：

> "This is NOT a Japanese poster (no red, no calligraphy, no brush strokes). This is NOT a Soviet poster (no bold red geometric shapes). This is NOT a book cover (no paper texture, no warm ivory). This is a cold, dark, technological poster — screen-like, archival, posthuman."

---

## 系列化一致性

- 所有海报共享"暗底 + 大字 + 痕迹图像"的结构
- 差异来自场景切换（终端→X光→真空等）
- 文字虚化程度保持一致（永远是"最淡的痕迹"）
- 不需要明确写百分比——用"enormous""massive""dominant"等词控制比例

---

## 版本

- v2.1（2026-06-03）：场景化重写，适配 GPT Image 2。核心变化：参数化→场景化、哲学句式→视觉场景、统一英文、差异化负面词
