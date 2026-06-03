# Editorial Publishing 提示词构建指南

> **前置文件**: `aesthetic-dna.md`（18色+6材料逻辑）· `EMOTION-MAP.md`（速查表）· `composition.md`（构图规则）
>
> **本文件目标**: 把 Editorial 的美学 DNA 翻译成 GPT Image 2 能精准执行的视觉场景描述。

---

## 核心原则：先"看到纸"，再"看到字"

GPT Image 2 对"纸张质感"有很好的理解。Editorial 的所有差异化都可以从一个起点出发：**这张海报是在什么纸上、用什么印刷方式印的？**

先让模型"摸到纸"，再让它"看到字和图"。

| 不要这样写 | 要这样写 |
|-----------|---------|
| "text as architectural container" | "the text characters are so large and precisely placed that they frame and contain the image elements, like the walls of a building containing windows" |
| "offset printing feel" | "the poster looks like it was printed on a Heidelberg offset press — ink is flat and uniform, every shape has a crisp edge, the paper is smooth coated white" |
| "image abstracted to geometric traces" | "any visual element is reduced to a simple geometric shape — a rectangle of color, a few lines, a faint silhouette — as if the image is hiding behind the text" |

---

## 一句话启动句（每张图必须以这句开头）

> **A warm, refined poster printed on beautiful paper — ivory, cream, or natural white. Large, carefully placed text is the dominant visual element. Any image is abstracted to the simplest geometric trace — a color block, a posture line, a faint shape — contained within or framed by the text. The poster feels like the cover of a literary journal or a philosophy book published by a small European press. No figurative illustration, no photography, no 3D rendering. Pure flat typographic design with the tactile warmth of printed paper.**

这句话告诉模型三件事：
1. **暖纸 + 大字** —— 视觉骨架（与 PM 的暗底彻底区分）
2. **图像被收纳在文字中** —— 元素处理方式
3. **文学期刊/哲学书封面** —— 氛围锚点

---

## 6种材料逻辑 → 6个场景模板

### 1. 活字逻辑（Letterpress）—— "翻开一本老书"

**场景描述**：

> "Imagine the title page of a literary novel published in the 1960s by a small European press. The paper is warm ivory, uncoated, with visible fiber. The text is printed by letterpress — you can see where the ink has been pressed deep into the paper, leaving a physical impression. The text strokes have slight irregularity — this was printed by hand, not machine. A single small red seal stamp sits in one corner, like a publisher's mark."

**关键视觉词**: letterpress printed · warm ivory uncoated paper · ink pressed into fiber · slight irregularity · publisher seal

**色板锚定**: ground #F5F0E8 (warm ivory) · primary #2A2420 (letterpress black) · accent #B83030 (seal red)

### 2. 胶印逻辑（Offset）—— "瑞士排版的冷白"

**场景描述**：

> "Imagine a poster designed by Josef Müller-Brockmann — precise, rational, controlled. The paper is cool white coated stock. The text is printed in flat, uniform grey ink — no variation, no warmth, just mathematical precision. A thin red line crosses the page at exactly one point. Everything is placed on an invisible grid. The poster feels engineered, not created."

**关键视觉词**: Swiss grid precision · cool white coated paper · flat uniform grey ink · engineered placement · Josef Müller-Brockmann

**色板锚定**: ground #E8EAE8 (cool white) · primary #3A3A3A (offset grey) · accent #4A5A6A (carbon blue-grey)

### 3. 复写逻辑（Carbon Copy）—— "被盖章的文件"

**场景描述**：

> "Imagine a bureaucratic document from a government office — a form that has been filled out, stamped, and filed. The paper is slightly warm white. The text appears in blue-grey carbon copy tone, as if duplicated through carbon paper. In one corner, a single red stamp — a seal, a number, a date — the only mark of human authority on an otherwise mechanical document."

**关键视觉词**: bureaucratic document · carbon copy blue-grey · red authority stamp · filed and numbered · institutional

**色板锚定**: ground #F5F0E8 (warm ivory) · primary #4A5A6A (carbon blue-grey) · accent #B83030 (seal red stamp)

### 4. 手工纸逻辑（Handmade Paper）—— "墨在呼吸的纸"

**场景描述**：

> "Imagine a sheet of handmade kraft paper — rough, fibrous, natural brown. Ink has been brushed onto this paper and is bleeding into the fibers at the edges, spreading organically. The text characters sit on this paper like they were written with a broad brush — not typeset but painted. The ink bleeds are the only decoration — the paper itself is the texture."

**关键视觉词**: handmade kraft paper · ink bleeding into fiber · broad brush text · organic spread · natural brown

**色板锚定**: ground #C8B8A0 (kraft paper) · primary #2A2420 (letterpress black) · accent #8A8480 (ink wash)

### 5. 装帧逻辑（Binding）—— "精装书的封面"

**场景描述**：

> "Imagine the cover of a beautifully bound book — linen cloth in grey-brown, or aged leather in dark brown. The title is blind-embossed into the surface (pressed without ink, creating a subtle depression) or stamped in muted gold. The texture of the cover material — linen weave or leather grain — is visible and tactile. The design is austere, authoritative, like a classic academic monograph."

**关键视觉词**: linen book cloth · blind embossing · muted gold stamping · leather texture · academic monograph

**色板锚定**: ground #6A6050 (linen grey-brown) · primary #4A3A28 (leather brown) · accent #A89860 (stamping gold)

### 6. 新闻纸逻辑（Newsprint）—— "廉价纸上的头条"

**场景描述**：

> "Imagine a cheap newspaper from the 1940s — yellow-grey paper, bold black headlines, urgent. The text is the biggest element on the page, printed in rough ink on rough paper. A single red accent — a date, a price, a category marker. The paper shows through the ink in places. This is not elegant — it is immediate, functional, designed to be read today and discarded tomorrow."

**关键视觉词**: cheap newsprint · yellow-grey paper · bold black headline · urgent and rough · paper showing through ink

**色板锚定**: ground #D8D0B8 (newsprint yellow-grey) · primary #2A2420 (letterpress black) · accent #B83030 (seal red)

---

## 情绪→场景 快速选择

| 输入情绪 | 选这个场景 | 一句话画面 |
|---------|----------|----------|
| 温暖/文学/记忆 | **活字** | 暖纸上压印的深墨文字 |
| 理性/结构/精确 | **胶印** | 冷白纸上的瑞士网格灰字 |
| 制度/权力/文件 | **复写** | 蓝灰文件上的朱红印章 |
| 有机/呼吸/自然 | **手工纸** | 牛皮纸上渗透的墨文字 |
| 历史/权威/经典 | **装帧** | 亚麻布封面上的烫金盲压 |
| 紧迫/现场/即时 | **新闻纸** | 灰黄廉价纸上的粗黑标题 |

---

## 文字处理：给模型的三条铁律

1. **"The text is large enough to be a structural element — it frames, contains, and organizes everything else on the page."**
2. **"Any visual element is simplified to a geometric abstraction — a color block, a few lines, a faint silhouette — it lives inside or between the text, never floating independently."**
3. **"This is flat printed design on paper — not photography, not 3D rendering, not digital illustration. The surface should feel like ink on paper."**

---

## 主体图像处理（场景化）

| 输入涉及 | 怎么告诉模型 |
|---------|------------|
| 人物/身体 | "a figure reduced to its simplest geometric posture — a rectangle for the torso, a line for an arm, a half-circle for a head. Like a pictogram on a bathroom sign, but elegant and intentional. Contained within the text frame." |
| 手/局部 | "the faintest trace of a hand or body fragment — like a smudge of ink inside the counter-space of a letter. Barely there." |
| 书/档案/文件 | "thin overlapping rectangles suggesting stacked paper or archival layers, contained within the text structure" |
| 自然/植物 | "a single abstract geometric shape — a circle, a vertical rectangle — representing the natural element, not drawn but implied" |

---

## 负面提示词（Editorial 专属）

GPT Image 2 做 Editorial 最容易犯的 3 个错误：

```
"DO NOT show:
1. Any dark or black background — Editorial lives on warm/neutral paper backgrounds (ivory, cream, white, kraft, linen). If the background is dark, it is NOT Editorial.
2. Any figurative or realistic imagery — people, faces, photographs, illustrations. Every visual element must be abstracted to geometric simplicity.
3. Any digital/tech aesthetic — no screens, no code, no gradients, no glow effects. This is ink on paper, printed, tangible."
```

**完整排除列表**：

> avoid: dark or black background, figurative humans, realistic illustration, photography, 3D rendering, digital screen effects, code texture, glowing elements, neon, gradients, lens flare, particles, cute or whimsical style, floating text not grounded on paper, image competing with text for attention, warm cozy illustration style

---

## 与其他风格的差异化锚点

> "This is NOT a dark tech poster (no screens, no code, no dark backgrounds). This is NOT a Japanese poster (no red-black tension, no calligraphy, no brush strokes). This is NOT a propaganda poster (no bold red geometric shapes, no diagonal energy). This is a quiet, warm, paper-based printed poster — European literary publishing tradition."

---

## 系列化一致性

- 所有海报共享"暖纸底 + 文字做容器 + 几何化图像"的结构
- 差异来自印刷场景切换（活字→胶印→装帧等）
- 纸张质感和印刷感保持一致
- 用"ink on paper""printed""letterpress"等词强化物质感

---

## 版本

- v2.1（2026-06-03）：场景化重写，适配 GPT Image 2。核心变化：先"看到纸"再"看到字"、参数化→场景化、差异化负面词
