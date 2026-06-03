# Constructivist 提示词构建指南

> **前置文件**: `aesthetic-dna.md`（18色+6材料逻辑）· `EMOTION-MAP.md`（速查表）· `composition.md`（构图规则）
>
> **本文件目标**: 把 Constructivist 的美学 DNA 翻译成 GPT Image 2 能精准执行的视觉场景描述。

---

## 核心原则："这张海报不是艺术，是行动"

GPT Image 2 对"Russian constructivist poster"有很强的内置理解——但容易滑向"复古苏联海报"的刻板印象。关键是**激活正确的设计语言而不是复古滤镜**。

构建主义的视觉核心可以精确描述为三件事：**红/黑/白绝对统治、对角线动势、文字即色块**。

| 不要这样写 | 要这样写 |
|-----------|---------|
| "Russian constructivist poster" | "a bold poster in the style of 1920s Soviet avant-garde — red, black, and white only, with massive text acting as geometric color blocks and strong diagonal movement" |
| "text as color block 40-65%" | "the text is so large and bold that it IS the composition — the letters are geometric shapes made of solid red or black ink, not text placed on a background" |
| "zero gradient" | "every edge is razor-sharp — solid areas of red, black, or white with zero blending, zero gradient, zero soft transition" |

---

## 一句话启动句（每张图必须以这句开头）

> **A bold poster inspired by 1920s-30s Soviet avant-garde graphic design (El Lissitzky, Alexander Rodchenko, Gustav Klutsis). Only three colors: revolutionary red, printing ink black, and signal white. Every element is geometric — hard-edged triangles, circles, diagonal cuts. The text is enormous and acts as a geometric color block, not placed on the image but IS the image. Strong diagonal movement — nothing is centered or static. Zero curves, zero gradients, zero decoration. The poster feels like a call to action, not a work of art. Pure flat graphic design, no photography, no 3D rendering.**

这句话告诉模型四件事：
1. **具体设计参照** —— Lissitzky / Rodchenko / Klutsis
2. **三色统治** —— 红/黑/白，无例外
3. **文字即色块** —— 文字不是"放在"画面上，文字就是画面
4. **对角动势** —— 没有居中、没有静止

---

## 6种材料逻辑 → 6个场景模板

### 1. 宣言逻辑（Manifesto）—— "刚印出的传单"

**场景描述**：

> "Imagine a revolutionary manifesto just pulled off the printing press — the paper is still wet with ink. The background is solid black. Enormous red text fills the frame — the letters are so big they are cropped by the edges. The text IS the visual — there is no image separate from the text. A thin white geometric shape — a triangle, a circle — cuts through the red. The poster is pure statement, zero decoration."

**关键视觉词**: revolutionary manifesto · printing press · solid black field · enormous red text as visual · white geometric accent

**色板锚定**: ground #1A1A1A (ink black) · primary #C82828 (revolutionary red) · accent #FFFFFF (signal white)

### 2. 动员逻辑（Mobilization）—— "发出号召的海报"

**场景描述**：

> "Imagine a poster plastered on a factory wall — cheap white newsprint paper. A massive red diagonal triangle cuts across the frame from one corner, pointing like an arrow. Bold black text follows the diagonal axis — the words are marching forward. The white paper shows through between the red and black elements. The poster feels urgent, immediate — designed to be read in 2 seconds while walking past."

**关键视觉词**: factory wall poster · cheap white paper · red diagonal triangle · text following diagonal · urgent and immediate

**色板锚定**: ground #F0EDE8 (newsprint white) · primary #C82828 (revolutionary red) · accent #1A1A1A (ink black)

### 3. 工业逻辑（Industrial）—— "工厂生产报告"

**场景描述**：

> "Imagine a Soviet factory production report turned into a poster — the background is cold industrial grey (concrete, steel plate). Red geometric markers indicate production numbers, targets, zones. Black text and numbers are functional — they convey information, not beauty. Thin grid lines divide the space like an engineering drawing. The poster feels like industry made visual — productive, systematic, relentless."

**关键视觉词**: factory production report · industrial grey background · red production markers · engineering grid · systematic and functional

**色板锚定**: ground #6A6A6A (steel plate grey) · primary #8A8A88 (concrete grey) · accent #C82828 (revolutionary red)

### 4. 蒙太奇逻辑（Photomontage）—— "Rodchenko 的剪刀"

**场景描述**：

> "Imagine a photomontage by Alexander Rodchenko — black-and-white photographic elements cut into geometric shapes (circles, triangles, hard-edged fragments) and reassembled on the page. Over these photo fragments, bold red geometric shapes are overlaid — a red triangle, a red circle, a red diagonal bar. Black text cuts across everything. The photos are high-contrast, almost reduced to black and white silhouettes. The result is a collision between photographic reality and geometric construction."

**关键视觉词**: Rodchenko photomontage · photos cut into geometry · red geometric overlay · high-contrast black-and-white · collision of photo and geometry

**色板锚定**: ground #A0A0A0 (photographic silver) · primary #1A1A1A (ink black) · accent #C82828 (revolutionary red)

**注意**: 这是 Constructivist 中唯一允许出现照片元素的场景。但照片必须被几何化处理——硬边切割、高对比、红色几何覆盖。

### 5. 建筑逻辑（Architecture）—— "苏联建筑立面"

**场景描述**：

> "Imagine the facade of a Soviet constructivist building — geometric, functional, unornamented concrete and brick. The poster surface has the quality of raw concrete and brick-red geometry. White structural lines divide the space like architectural blueprints. The text is integrated into the structural grid — each letter occupies a structural bay. The poster feels built, not drawn — constructed like a building."

**关键视觉词**: Soviet constructivist building · raw concrete surface · brick-red geometry · white structural lines · built not drawn

**色板锚定**: ground #8A8A88 (concrete grey) · primary #8A3020 (brick red) · accent #FFFFFF (signal white)

### 6. 旗帜逻辑（Banner）—— "被举起的旗帜"

**场景描述**：

> "Imagine a deep crimson banner carried in a ceremony — the red is dark, heavy, collective. On this red field, bold black text is printed. A small accent of muted gold — a number, a star, a line — marks one element. The poster feels ceremonial, monumental — like standing in a public square surrounded by red flags. The red is NOT bright scarlet — it is the deep red of cloth that has been carried through many rallies."

**关键视觉词**: ceremonial banner · deep crimson cloth · bold black text on red · muted gold accent · monumental and collective

**色板锚定**: ground #901818 (banner crimson) · primary #1A1A1A (ink black) · accent #C0A040 (construction ochre)

---

## 情绪→场景 快速选择

| 输入情绪 | 选这个场景 | 一句话画面 |
|---------|----------|----------|
| 宣言/抵抗/不服从 | **宣言** | 黑底上巨大的红色几何文字 |
| 号召/前进/行动 | **动员** | 白底上红色对角三角切割 |
| 生产/效率/系统 | **工业** | 灰色工业面上红色生产指标 |
| 媒体/剪贴/重构 | **蒙太奇** | 银灰照片+黑剪贴+红色叠加 |
| 建造/规划/结构 | **建筑** | 混凝土灰+砖红+白色结构线 |
| 集体/仪式/我们 | **旗帜** | 深红旗帜上黑色文字+金点缀 |

---

## 文字处理：给模型的三条铁律

1. **"The text is a geometric color block — it is so large and bold that it IS the visual composition, not something placed on top of an image."**
2. **"Every edge is razor-sharp — solid flat areas of red, black, or white. Zero gradients, zero soft edges, zero blending between colors."**
3. **"The composition has strong diagonal movement — nothing is centered or symmetrical. The poster is dynamic, forward-moving, never static."**

---

## 主体图像处理（场景化）

| 输入涉及 | 怎么告诉模型 |
|---------|------------|
| 人物/脸/身体 | "a figure as a high-contrast black silhouette on red or white — zero detail, just a solid geometric shape. Like a stencil cutout, not a drawing." |
| 群众/集体 | "a row or grid of identical small silhouette figures — individual dissolved into collective geometric pattern. Like a wallpaper of repeated human shapes." |
| 手/拳头/眼睛 | "a single body fragment — a fist, an eye — enlarged to fill the frame as a bold geometric shape, high-contrast black on red or white" |
| 工具/器械 | "a tool reduced to a high-contrast black geometric icon on red — a hammer becomes a rectangle on a stick, a gear becomes a circle with teeth" |
| 建筑/工地 | "an architectural element rendered as a geometric blueprint — thin white lines on grey, angular, structural, like an engineering drawing" |

**统一规则**: 所有元素进入画面的方式 = 硬边切割 + 高对比 + 被结构线定位 + 红色几何覆盖

---

## 负面提示词（Constructivist 专属）

GPT Image 2 做 Constructivist 最容易犯的 3 个错误：

```
"DO NOT show:
1. Any color besides red, black, white, and their mixtures (grey). No blue, no green, no yellow (except gold accent in Banner logic). If the poster has more than 3 main colors, it is NOT Constructivist.
2. Any curves, organic shapes, soft edges, or gradients. Every single element must be geometric with razor-sharp edges. If anything looks hand-drawn or organic, it is WRONG.
3. Any 'retro Soviet' aesthetic filter — no aged paper, no vintage texture, no distressed wear. This is a freshly printed revolutionary poster, not an antique."
```

**完整排除列表**：

> avoid: any color beyond red/black/white/grey, curves, organic shapes, gradients, soft edges, hand-drawn elements, decorative details, comfortable warm design, low saturation, pastel colors, 3D rendering, photography (except Montage logic), particles, lens flare, depth of field, individual portrait, cute illustration, vintage distressed texture, retro filter

---

## 与其他风格的差异化锚点

> "This is NOT a dark tech poster (no dark backgrounds with code, no screens, no digital). This is NOT a warm paper book cover (no ivory, no cream, no paper texture, no literary feel). This is NOT a Japanese poster (no calligraphy, no ink wash, no dark compressed energy). This is a BOLD RED BLACK WHITE poster — propaganda geometry, diagonal force, text as color block, revolutionary design tradition."

---

## 系列化一致性

- 所有海报共享"红/黑/白三色 + 几何动势 + 文字即色块"的结构
- 差异来自材料逻辑切换（宣言→动员→蒙太奇等）
- 硬边几何和零装饰保持一致
- 对角线方向可以变化（左上→右下、右上→左下），但必须有动势

---

## 版本

- v1.1（2026-06-03）：场景化重写，适配 GPT Image 2。核心变化：具体设计参照（Lissitzky/Rodchenko/Klutsis）、参数化→场景化、差异化负面词、强化"不是复古苏联"的防线
