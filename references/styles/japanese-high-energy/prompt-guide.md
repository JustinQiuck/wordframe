# Japanese High-Energy 提示词构建指南

> **前置文件**: `aesthetic-dna.md`（18色+6材料逻辑）· `EMOTION-MAP.md`（速查表）· `composition.md`（构图规则）
>
> **本文件目标**: 把 JHE 的美学 DNA 翻译成 GPT Image 2 能精准执行的视觉场景描述。全部英文输出。

---

## 核心原则："爆炸前 0.1 秒"

GPT Image 2 不理解"寸止"或"封印"这些哲学概念。但它能理解一个具体的视觉瞬间：**所有能量被压缩到极致、容器即将碎裂但还没碎的那一刻。**

关键技巧：永远描述"几乎要发生但还没发生"的状态。

| 不要这样写 | 要这样写 |
|-----------|---------|
| "sundome — held-back force" | "all the energy is compressed into a single point — the frame feels like it is about to shatter but hasn't yet" |
| "ink black 55-70%, cinnabar 15-25%" | "the frame is mostly deep ink-black, with a trapped pool of dark muted crimson that looks like it's trying to burst through but is being held in by the blackness around it" |
| "crack system with sub-cracks" | "hair-thin cracks spreading from one point — the only evidence that the surface is under extreme stress" |

---

## 一句话启动句（每张图必须以这句开头）

> **A poster inspired by Japanese graphic design from the 1960s-80s (Ikko Tanaka, Kohei Sugiura). The frame is dominated by deep black or dark indigo. A single concentrated area of dark muted crimson (NOT bright red) is trapped inside the darkness, compressed, about to break free but contained. Hair-thin cracks spread from stress points. The text has structural weight — it feels pressed, squeezed, under pressure. Everything is flat — silkscreen printing quality, not photography or 3D. The energy is at breaking point but has NOT broken free. No explosions, no flames, no particles.**

这句话告诉模型四件事：
1. **日本设计参照** —— 明确的设计锚点（田中一光、粟津潔）
2. **深黑 + 被困的暗红** —— 色彩骨架
3. **能量被压缩但未释放** —— 核心状态
4. **丝网印刷质感** —— 表面处理

---

## 6种材料逻辑 → 6个场景模板

### 1. 漆塗り逻辑（Urushi）—— "漆面封印的能量"

**场景描述**：

> "Imagine a Japanese lacquerware box — the surface is deep, glossy ink-black, with layer upon layer of lacquer built up over months. Beneath the black lacquer, in one area, a dark cinnabar red is visible — sealed under the surface, glowing faintly through the layers. The red wants to break through but the lacquer holds. The text characters are cut into this lacquer surface — they have weight, depth, and their edges show the faintest hairline cracks where the lacquer is under stress."

**关键视觉词**: Japanese lacquerware · deep glossy black · cinnabar sealed beneath · hairline cracks · lacquer surface stress

**色板锚定**: ground #0A0A0A (ink black) · primary #8A1820 (cinnabar dark) · accent #5B6B7D (cold steel-grey crack)

**张力补充**: "the frame is 75% deep black, 10% dark crimson, 15% charcoal grey — the crimson is a trapped pocket of energy sealed inside the darkness"

### 2. 藍染逻辑（Ai-Zome）—— "深蓝蓄积的张力"

**场景描述**：

> "Imagine a piece of fabric that has been dyed in indigo 30+ times — the blue is so deep it is almost black, but it is definitively BLUE, not black. The surface shows subtle vertical streaks from repeated dye dips. A single thin vertical line of dark cinnabar red — like a torii gate post — marks a boundary. The text sits submerged in this deep blue, as if seen through deep water. The indigo field is pressing down on everything."

**关键视觉词**: 30+ indigo dye dips · deep blue not black · vertical dye streaks · submerged text · cinnabar boundary line

**色板锚定**: ground #1B3A4B (deep indigo) · primary #264653 (iron-indigo) · accent #8A1820 (cinnabar red)

**张力补充**: "the deep blue field is heavy and pressing — the text looks like it is being crushed by the weight of accumulated dye layers"

### 3. 鍛刀逻辑（Tanji）—— "锻铁上的应力线"

**场景描述**：

> "Imagine the surface of a forged Japanese sword blade — cold steel-grey with faint temper lines visible where the metal was differentially hardened. The surface shows the memory of hammering — stress patterns frozen in metal. The text is rendered as if etched into this steel surface — each stroke is precise, cold, structural. One fine line of dark crimson traces a temper line — the only warmth on cold steel."

**关键视觉词**: forged steel surface · temper lines · cold metal grey · stress patterns · etched text

**色板锚定**: ground #1A1A1A (steel dark) · primary #5B6B7D (cold steel grey) · accent #D8D2C8 (temper line white)

**张力补充**: "the steel surface is under permanent stress — the temper lines are the visual record of forces that almost broke the metal but didn't"

### 4. 墨流し逻辑（Sumi-nagashi）—— "墨在吞纸"

**场景描述**：

> "Imagine a sheet of handmade Japanese washi paper — warm cream, visible fibers. Concentrated black sumi ink is pressing down from the top of the page, soaking into the paper fibers, spreading slowly. The text characters are written in this concentrated ink — the top characters are fully black, the bottom characters show ink diluting as it soaks downward. One hair-thin grey line crosses the page horizontally — the only mark of arrested motion."

**关键视觉词**: washi paper · sumi ink pressing down · ink soaking into fiber · diluting downward · arrested motion

**色板锚定**: ground #D4C8B8 (washi paper) · primary #0C0C0C (sumi ink black) · accent #A8A098 (diluted ink)

**张力补充**: "this is the ONLY light-grounded JHE scene — but the ink pressing down on the paper creates more pressure than any dark background could. The paper is being consumed."

### 5. 蘇芳逻辑（Suō）—— "铁锈中的血"

**场景描述**：

> "Imagine a surface that is neither red nor brown but the exact point where dried blood meets oxidized iron — dark, warm, disturbingly organic. This is sappanwood-dyed silk, dark red-brown. The text sits on this surface like it was branded — each character slightly darker where the dye concentrated. The warmth of the color is uncomfortable — it is the warmth of a wound, not of comfort."

**关键视觉词**: sappanwood dye · dark red-brown · blood-meets-rust · branded text · uncomfortable warmth

**色板锚定**: ground #1A1418 (suou dark) · primary #7A2A2A (madder deep red) · accent #A89060 (gold thread)

**张力补充**: "the warmth in this image is NOT comforting — it is the warmth of something organic under stress, the color of compressed time and accumulated pressure"

### 6. 金縫逻辑（Kintsugi）—— "碎过的证明"

**场景描述**：

> "Imagine a dark surface — it could be black lacquer or dark indigo — that has been cracked and then repaired with gold. The gold follows the crack lines precisely — it exists ONLY where there was damage. The text characters sit on this surface, and one or two hair-thin gold lines cross through the text, following the path of an old fracture. The gold is restrained, not decorative — it is the evidence that something broke and was honored in its repair."

**关键视觉词**: kintsugi repair · gold along crack lines · dark surface · restrained gold · honored fracture

**色板锚定**: ground #141210 (gold dark) · primary #A89060 (gold stitching) · accent #D8D2C8 (silk white)

**张力补充**: "the gold does not celebrate — it remembers. Every gold line is a scar that was chosen to be visible rather than hidden"

---

## 张力模式 → 场景调节

不用写"模式I/II/III/IV"。用描述来控制张力等级：

| 张力等级 | 怎么描述 | 画面效果 |
|---------|---------|---------|
| **深潜**（最低） | "the dark surface is completely still — no cracks, no texture, just deep compressed silence" | 纯暗面，几乎无纹理 |
| **内部龟裂**（中） | "hair-thin cracks spread from one structural point — the only evidence that the surface is under stress" | 单点裂纹，细 |
| **边缘泄漏**（高） | "the trapped crimson is beginning to leak through hairline cracks at the edges — the containment is starting to fail" | 暗红从边缘裂纹泄漏 |
| **临界断裂**（极高） | "a web of fine cracks covers the surface — the structure is at its absolute limit, held together by sheer will" | 多点裂纹网，结构将溃 |

---

## 情绪→场景 快速选择

| 输入情绪 | 选这个场景 | 一句话画面 |
|---------|----------|----------|
| 封印/深藏/绝对压制 | **漆塗り** | 漆面下被封的暗红 |
| 沉静/深海/蓄积 | **藍染** | 30遍靛蓝中的文字 |
| 结构/金属/持续承压 | **鍛刀** | 锻铁表面的应力文字 |
| 书写/渗透/静止 | **墨流し** | 和纸上向下渗透的墨文字 |
| 血肉/锈蚀/时间 | **蘇芳** | 铁锈血色面上的烙印文字 |
| 修复/裂痕尊严/愈合 | **金縫** | 暗面上沿裂纹的金线 |

---

## 文字处理：给模型的三条铁律

1. **"The text has structural weight — it looks pressed, squeezed, bearing load. It does NOT float. It does NOT glow. It is anchored to the surface like a pillar holding up a building."**
2. **"The energy color (dark muted crimson, deep indigo, or steel grey) is always TRAPPED inside the frame — contained by the dominant dark field. It never breaks free or spreads unchecked."**
3. **"The surface has the quality of silkscreen printing — flat, slightly grainy, no photographic depth, no 3D volume. Think of a concert poster from 1970s Tokyo."**

---

## 主体图像处理（场景化）

| 输入涉及 | 怎么告诉模型 |
|---------|------------|
| 人物/面具 | "a figure reduced to 2-3 geometric shapes — a vertical line for the spine, a diagonal line for an arm angle, a short horizontal for the ground. Like the memory of a posture, not a drawing of a person. Pierced by hairline stress cracks." |
| 姿态/站立 | "posture as 2-3 thin geometric lines — vertical for the body, diagonal for an arm angle. Zero body parts visible. The lines are the same color as the surrounding stress field." |
| 局部/眼睛 | "a fragment cropped to extreme close-up — just a half-ellipse hint of something, abstracted to near-invisibility" |
| 刀/武器 | "a single thin sharp diagonal line — the memory of a blade, not a drawn sword. Cold steel-grey, crossing the frame with zero decoration." |

---

## 负面提示词（JHE 专属）

GPT Image 2 做 JHE 最容易犯的 3 个错误：

```
"DO NOT show:
1. Any RELEASED energy — no explosions, no fire, no flames, no flying particles, no speed lines, no energy bursts. The energy must always be CONTAINED, on the verge of breaking free but NOT YET.
2. Any red brighter than dark crimson — no vermilion, no scarlet, no bright red, no orange-red, no pink. JHE uses ONLY dark muted crimson (#8A1820 to #A02028 range). If the red looks bright, it is WRONG.
3. Any recognizable Japanese cultural symbols — no torii gates, no Mt. Fuji, no cherry blossoms, no kanji decorative calligraphy, no ukiyo-e waves, no anime, no manga. This is Japanese DESIGN tradition, not Japanese DECORATION."
```

**完整排除列表**：

> avoid: released energy, explosion, fire, flame, particles, speed lines, any red brighter than #B03030, vermilion, scarlet, neon red, pure white highlights, white or glowing cracks, red outline or glow, burning, tearing, grunge texture, recognizable Japanese symbols (torii, Fuji, cherry blossom, wave), anime, manga, 3D render, figurative humans, photography, depth of field, warm light, dramatic lighting, grey background (must be BLACK not grey), floating undamaged text

---

## 与其他风格的差异化锚点

> "This is NOT a dark tech poster (no screens, no code, no green/blue digital tones). This is NOT a paper-based book cover (no warm ivory, no paper texture, no publishing feel). This is NOT a Soviet poster (no bold signal red, no geometric triangles, no propaganda layout). This is a dark, compressed, Japanese-inspired poster — silkscreen quality, trapped dark crimson energy, hairline cracks, structural text under pressure."

---

## 系列化一致性

- 所有海报共享"深暗基底 + 被困能量色 + 应力裂纹"的结构
- 差异来自材料逻辑切换（漆塗り→藍染→鍛刀等）
- 丝网印刷颗粒质感保持一致
- 张力等级递进本身就是叙事

---

## 版本

- v3.1（2026-06-03）：场景化重写，适配 GPT Image 2。核心变化：全部英文、参数化→场景化、具体日本设计参照（田中一光/粟津潔）、差异化负面词
