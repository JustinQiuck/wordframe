# Posthuman Minimal v2.0 差异化验证

4个关键词 × 4种材料逻辑 → 4张视觉上完全不同的暗场封面。

---

## 验证1：「编码」→ 终端逻辑（磷光绿暗场）

```json
{
  "meta": {
    "style": "posthuman-minimal",
    "input": "编码",
    "spirit": "To be encoded is to be translated into a language not your own. The terminal glows green in the dark — not with warmth, but with the cold phosphor of data being read. Every human gesture reduced to a sequence, every identity compressed into characters on a dark screen.",
    "platform": "极简概念海报",
    "ratio": "3:4",
    "poster_type": "pure"
  },
  "composition": {
    "layout": "Two Chinese characters 编码 dominate the center of a dark green-tinted field. Their strokes are rendered in phosphor green, subtly glowing as if displayed on a CRT terminal. Ultra-fine code erosion texture grows from inside the strokes outward (≤8% coverage), making the character edges feel alive with data. Behind the text, barely visible, an extremely blurred standing human silhouette in surveillance IR green — only posture detectable, no features. Faint horizontal terminal scan lines cross the entire frame at regular intervals. The dark green ambient suggests a room lit only by screen glow.",
    "negative_space": "45% cold storage darkness — not empty but data-saturated dark, the space between read/write cycles",
    "subject_position": "Text centered, vertically centered. Human trace behind text, 15% opacity, standing posture.",
    "text_zone": "Main text dead center. Scan lines cross all zones. No secondary text — the terminal IS the message."
  },
  "palette": {
    "ground":   {"hex": "#1A2A20", "role": "terminal dark green ambient, CRT room darkness", "coverage": "50%"},
    "primary":  {"hex": "#5A8A6A", "role": "phosphor green, terminal text glow", "coverage": "30%"},
    "accent":   {"hex": "#4A6A4A", "role": "surveillance IR green, human trace", "coverage": "8%"},
    "deepest":  {"hex": "#1A1A1A", "role": "deep charcoal, void between elements", "coverage": "12%"}
  },
  "texture": {
    "primary": "CRT scan line texture across entire frame — horizontal lines at regular intervals suggesting screen refresh. Code erosion texture on text strokes — ultra-fine data patterns growing from inside outward.",
    "secondary": null
  },
  "light": {
    "type": "terminal phosphor glow",
    "description": "Faint green phosphor emission from text strokes, as if characters are self-luminous on a dark screen. No external light source. The glow barely reaches the surrounding darkness, creating a narrow halo around each stroke. Cold, functional, data-driven light.",
    "no_volume_light": true,
    "no_external_source": true
  },
  "subject": {
    "type": "abstract",
    "description": "Extremely blurred standing human silhouette behind the text. Rendered in surveillance IR green at 15% opacity — only a vertical posture line and the faintest shoulder curve detectable. No head shape, no limbs, no features. Just the ghost of someone standing in front of a terminal, being read by the system.",
    "edge_treatment": "fog boundary — silhouette dissolves into the dark green field at all edges",
    "erosion_system": {
      "type": "code_texture",
      "coverage": "≤8% of text stroke area",
      "direction": "from inside strokes outward",
      "density": "ultra-fine, barely perceptible"
    }
  },
  "text_layer": {
    "style": "Geometric sans-serif with terminal phosphor glow quality — strokes emit faint green light in darkness",
    "title": {
      "content": "编码",
      "arrangement": "horizontal-single-row",
      "font": "Bold geometric sans-serif, terminal display quality — strokes have faint phosphor glow halo, suggesting screen-rendered text",
      "size": "occupies 60% of visual weight",
      "color": "#5A8A6A",
      "position": "dead center",
      "direction": "horizontal"
    },
    "subtitle": {
      "content": "ENCODED :: SUBJ-047",
      "font": "monospaced terminal font",
      "size": "1/15 of main text",
      "color": "#4A6A4A",
      "position": "bottom-left, horizontal"
    },
    "seal": {
      "enabled": false
    },
    "layout_notes": "Text glows in terminal darkness. The human trace behind it is barely there — a ghost being read by the machine. Scan lines unify the frame as screen surface. The monospaced subtitle reinforces the data-entry aesthetic. Everything says: this is a system reading a person."
  },
  "negative": [
    "figurative humans, faces, body parts, clothing",
    "warm tones, ivory, beige, brown",
    "high saturation, bright colors, neon",
    "3D render, shadow, depth, gloss",
    "cyberpunk aesthetic, particles, explosions",
    "natural light, sunlight, warm ambient",
    "handwriting, brush strokes, organic texture"
  ],
  "style_anchor": "Minimal posthuman dark-field poster — terminal material logic, green-tinted dark ambient with phosphor green text glow, CRT scan lines, data reading a human trace"
}
```

---

## 验证2：「穿透」→ X光逻辑（蓝白暗场）

```json
{
  "meta": {
    "style": "posthuman-minimal",
    "input": "穿透",
    "spirit": "To penetrate is to see through the surface — not with eyes but with technology. X-ray vision is not power; it is the clinical reduction of a body to its structural truth. Bone white on deep blue dark. The body does not hide; it is simply transparent to the machine.",
    "platform": "极简概念海报",
    "ratio": "3:4",
    "poster_type": "pure"
  },
  "composition": {
    "layout": "Two Chinese characters 穿透 occupy the center of a deep blue-tinted dark field. Their strokes are rendered in bone blue-white, as if the text itself has been X-rayed — the strokes look like skeletal structures, with varying opacity suggesting tissue density. Behind the text, an extremely blurred seated human silhouette in data stream cold blue — seated posture, knees drawn up, head down. The silhouette is so blurred it reads as a shape, not a person. Interface cut lines (thin geometric lines suggesting scan boundaries) frame the text from top and bottom. The overall feel is clinical — a scan, not a portrait.",
    "negative_space": "40% surveilled void — the emptiness around a body on a scanning table, space defined by clinical observation",
    "subject_position": "Text centered. Human trace behind and slightly below text, seated posture, 12% opacity.",
    "text_zone": "Main text center. Interface cut lines at 20% and 80% height. Secondary text at bottom edge."
  },
  "palette": {
    "ground":   {"hex": "#1A1A2A", "role": "x-ray dark blue, clinical imaging background", "coverage": "45%"},
    "primary":  {"hex": "#7A8AAA", "role": "bone blue-white, X-ray text rendering", "coverage": "35%"},
    "accent":   {"hex": "#4A5A7A", "role": "data stream cold blue, scan lines and trace", "coverage": "10%"},
    "deepest":  {"hex": "#1A1A1A", "role": "deep charcoal, scan boundary void", "coverage": "10%"}
  },
  "texture": {
    "primary": "X-ray scan grain — subtle noise pattern across the entire frame suggesting medical imaging sensor grain. Text strokes have varying internal opacity as if revealing tissue density differences.",
    "secondary": null
  },
  "light": {
    "type": "x-ray clinical light",
    "description": "Cold white light from behind the subject — not illuminating but penetrating. No shadow, no warmth. The light comes through the text as if the characters are semi-transparent tissue on a light box. Clinical, diagnostic, impersonal.",
    "no_shadow": true,
    "no_warmth": true
  },
  "subject": {
    "type": "abstract",
    "description": "Extremely blurred seated human silhouette — knees drawn up, head down, in a compact seated posture. Rendered in data stream cold blue at 12% opacity. So blurred it reads as a rounded geometric mass, not a body. Positioned behind and slightly below the text, as if lying on a scanning table.",
    "edge_treatment": "fog boundary — all edges dissolve into the blue dark field",
    "erosion_system": {
      "type": "interface_cut",
      "coverage": "geometric lines at stroke boundaries only",
      "direction": "horizontal scan lines",
      "density": "two thin lines framing the composition"
    }
  },
  "text_layer": {
    "style": "Geometric sans-serif with X-ray transparency — strokes have internal opacity variation suggesting tissue density",
    "title": {
      "content": "穿透",
      "arrangement": "horizontal-single-row",
      "font": "Medium-weight geometric sans-serif, X-ray scan quality — strokes have varying internal opacity as if revealing structure beneath surface",
      "size": "occupies 55% of visual weight",
      "color": "#7A8AAA",
      "position": "center, slightly above vertical center",
      "direction": "horizontal"
    },
    "subtitle": {
      "content": "TRANSPARENCY IS NOT CONSENT",
      "font": "ultra-thin sans-serif, clinical spacing",
      "size": "1/14 of main text",
      "color": "#4A5A7A",
      "position": "bottom-right, horizontal"
    },
    "seal": {
      "enabled": false
    },
    "layout_notes": "The text looks like it has been scanned — internal opacity variations suggest structure. The human trace behind it is a patient on a table. Interface cut lines frame the scene like a medical viewport. Everything says: this is a clinical gaze, not an artistic one."
  },
  "negative": [
    "figurative humans, faces, body details",
    "warm tones, green, brown, red",
    "high saturation, bright highlights",
    "3D render, dramatic shadow, volume light",
    "organic texture, handmade quality",
    "cyberpunk, neon, particles",
    "romantic, poetic, warm light"
  ],
  "style_anchor": "Minimal posthuman dark-field poster — x-ray material logic, blue-tinted dark ambient with bone blue-white text, clinical scan grain, technology seeing through the human"
}
```

---

## 验证3：「保存」→ 真空逻辑（霜白暗场）

```json
{
  "meta": {
    "style": "posthuman-minimal",
    "input": "保存",
    "spirit": "To preserve is to suspend between states — not alive, not dead, but held. Cryogenic frost on a dark surface is the geometry of time stopped. Every crystal is a moment frozen mid-transition. The preserved do not wait; they simply exist in a temperature where waiting has no meaning.",
    "platform": "极简概念海报",
    "ratio": "3:4",
    "poster_type": "pure"
  },
  "composition": {
    "layout": "Two Chinese characters 保存 float in the center of a deep violet-tinted dark field. Their strokes are rendered in frost white — the color of ice crystals forming on a surface at near-absolute-zero. The stroke edges have a crystalline quality, as if frost is growing outward from each stroke. A single thin mirror fracture line runs diagonally from top-right to the text's edge — the text's reflection is slightly displaced, suggesting identity splitting under extreme cold. 50% of the frame is pure dark void. No human trace — this is the space of pure preservation, where even the human has been frozen out.",
    "negative_space": "50% cold storage darkness — the dark of a cryogenic chamber, space where time has been paused",
    "subject_position": "Text centered, slightly above vertical center. Fracture line from top-right edge to text.",
    "text_zone": "Main text center. No secondary text — silence is the message of preservation."
  },
  "palette": {
    "ground":   {"hex": "#1A1824", "role": "vacuum deep violet, cryogenic chamber darkness", "coverage": "50%"},
    "primary":  {"hex": "#B0B8C0", "role": "frost white, cryogenic surface crystallization", "coverage": "25%"},
    "accent":   {"hex": "#C0C8D0", "role": "interface highlight, frost edge gleam", "coverage": "10%"},
    "deepest":  {"hex": "#1A1A1A", "role": "absolute dark void", "coverage": "15%"}
  },
  "texture": {
    "primary": "Cryogenic frost crystallization on text strokes — edges grow crystalline frost patterns outward. The dark field has a slight violet tint suggesting extreme cold beyond human perception.",
    "secondary": "Mirror fracture line — a single thin diagonal suggesting glass cracking under temperature stress"
  },
  "light": {
    "type": "vacuum null light",
    "description": "No discernible light source. The frost-white strokes appear self-luminous — not glowing, but simply reflecting no light because there is no light to reflect. This is the light of absolute zero: no photons, no warmth, no movement. Only the frost itself is visible because it exists at a temperature where visibility is a residual property.",
    "no_light_source": true,
    "absolute_cold": true
  },
  "subject": {
    "type": "geometric",
    "description": "A single thin diagonal fracture line running from the top-right frame edge to the text's stroke edge. The fracture displaces a ghost reflection of the text by 3-4mm — a mirror split suggesting identity cracking under preservation pressure. Pure geometric line, no organic quality.",
    "edge_treatment": "crystalline frost — stroke edges grow frost crystal patterns outward",
    "erosion_system": {
      "type": "frost_crystallization",
      "coverage": "frost edges extend 2-3mm beyond stroke boundaries",
      "direction": "outward from all stroke edges",
      "density": "crystalline, geometric, ice-like"
    }
  },
  "text_layer": {
    "style": "Geometric sans-serif with cryogenic frost — strokes have crystalline frost growing at edges",
    "title": {
      "content": "保存",
      "arrangement": "horizontal-single-row",
      "font": "Medium-weight geometric sans-serif, cryogenic frost quality — stroke edges grow ice crystal patterns, suggesting text frozen mid-formation",
      "size": "occupies 50% of visual weight",
      "color": "#B0B8C0",
      "position": "center, slightly above vertical center",
      "direction": "horizontal"
    },
    "subtitle": {
      "content": "",
      "font": null,
      "size": null,
      "color": null,
      "position": null
    },
    "seal": {
      "enabled": false
    },
    "layout_notes": "The text is frozen — frost grows from its edges. The fracture line splits its reflection. There is no secondary text because preservation means silence. The void is not empty; it is the temperature where everything stops. The text preserves itself by being frozen in place."
  },
  "negative": [
    "figurative humans, bodies, faces",
    "warm tones, green, brown, amber",
    "high saturation, bright colors",
    "3D render, dramatic lighting",
    "organic texture, handwriting, brush",
    "noise, grain, particles, fog",
    "movement, dynamism, energy"
  ],
  "style_anchor": "Minimal posthuman dark-field poster — vacuum material logic, violet-tinted absolute dark with frost-white crystalline text, cryogenic preservation, time suspended"
}
```

---

## 验证4：「残余」→ 灰烬逻辑（暖灰+暗红暗场）

```json
{
  "meta": {
    "style": "posthuman-minimal",
    "input": "残余",
    "spirit": "What remains after the system has processed everything it wanted. The residue is not waste — it is the proof that something was here. Warm grey ash and the faintest dark red ember: the last detectable heat signature of a presence that has been almost entirely erased. The residual does not resist; it simply has not yet been deleted.",
    "platform": "极简概念海报",
    "ratio": "3:4",
    "poster_type": "pure"
  },
  "composition": {
    "layout": "Two Chinese characters 残余 sit in the lower-center of a deep charcoal dark field. Their strokes are rendered in ash warm grey — the color of matter after combustion, still holding faint warmth. At one point on the stroke edge of 残, a tiny ember dark red glow (5mm, barely perceptible) — the last detectable heat signature. Behind the text, an extremely blurred human silhouette in human trace warm grey — lying down, horizontal, as if fallen or resting. The posture is the only readable element. The overall field is deeply dark, with the text being the warmest element — warmer than the void but barely alive. Code erosion texture grows inward from stroke edges (≤5%), as if the text itself is being consumed from outside.",
    "negative_space": "55% entropy field — space that has already lost most of its information, slowly degrading toward uniformity",
    "subject_position": "Text in lower-center, leaving generous dark void above. Human trace horizontal behind text, 8% opacity.",
    "text_zone": "Main text lower-center. Tiny ember on one stroke edge. Small subtitle at bottom."
  },
  "palette": {
    "ground":   {"hex": "#1A1A1A", "role": "deep charcoal, post-combustion darkness", "coverage": "50%"},
    "primary":  {"hex": "#8A7A78", "role": "ash warm grey, residual matter after processing", "coverage": "25%"},
    "accent":   {"hex": "#6A4A44", "role": "ember dark red, last detectable heat signature", "coverage": "5%"},
    "deepest":  {"hex": "#A09088", "role": "human trace warm grey, faintest skin suggestion", "coverage": "8%"}
  },
  "texture": {
    "primary": "Ash texture on text strokes — matte, slightly rough, the surface of matter after heat has been removed. Code erosion growing inward from stroke edges at ≤5% coverage, as if the text is being consumed from outside by the dark.",
    "secondary": null
  },
  "light": {
    "type": "ember residual heat",
    "description": "No visible light. Only the faintest IR-detectable warmth at the ember point on the text stroke. The rest of the frame is dark — not cold, but heat-depleted. The warmth that remains is residual, not generated. It is the last evidence that fire was here.",
    "no_visible_light": true,
    "ir_warmth_only": true
  },
  "subject": {
    "type": "abstract",
    "description": "Extremely blurred horizontal human silhouette — lying down, as if fallen or at rest. Rendered in human trace warm grey at 8% opacity. Only the horizontal mass is readable — no head, no limbs, no features. Just the faintest warm mass behind the text, the residual evidence of a body that was here.",
    "edge_treatment": "fog boundary — all edges dissolve into the dark field, body merging with entropy",
    "erosion_system": {
      "type": "code_erosion",
      "coverage": "≤5% of text stroke area",
      "direction": "from stroke edges inward, consuming text",
      "density": "ultra-fine, slow consumption"
    }
  },
  "text_layer": {
    "style": "Geometric sans-serif with ash warmth — strokes hold residual heat in their grey tone",
    "title": {
      "content": "残余",
      "arrangement": "horizontal-single-row",
      "font": "Medium-weight geometric sans-serif, ash-rendered — strokes are matte warm grey, slightly rough as if heat-exposed, with one tiny ember glow point",
      "size": "occupies 50% of visual weight",
      "color": "#8A7A78",
      "position": "lower-center",
      "direction": "horizontal"
    },
    "subtitle": {
      "content": "NOT DELETED YET",
      "font": "ultra-thin sans-serif",
      "size": "1/16 of main text",
      "color": "#6A4A44",
      "position": "bottom-right, horizontal"
    },
    "seal": {
      "enabled": false
    },
    "layout_notes": "The text is the warmest thing in the frame — but only barely. The ember point is the last heat signature. The human trace is almost gone. The subtitle is not defiance but description: this has not been deleted yet. The erosion grows inward, consuming. The void above is generous — space where information has already been lost."
  },
  "negative": [
    "figurative humans, faces, body details",
    "bright colors, green, blue, white frost",
    "high saturation, vivid red, orange flame",
    "3D render, dramatic shadow, volume light",
    "cyberpunk, neon, particles, explosions",
    "energetic, dynamic, movement",
    "clinical, sterile, precise geometry"
  ],
  "style_anchor": "Minimal posthuman dark-field poster — ash material logic, charcoal dark with warm grey ash text and single ember dark red point, residual warmth after system processing, entropy field"
}
```

---

## 差异化确认

| 验证 | 关键词 | 材料逻辑 | 暗场色 | 信号色 | 画面基调 |
|------|--------|---------|--------|--------|---------|
| 1 | 编码 | 终端 | 深绿 #1A2A20 | 磷光绿 #5A8A6A | 深夜终端 |
| 2 | 穿透 | X光 | 深蓝 #1A1A2A | 蓝白 #7A8AAA | 临床扫描 |
| 3 | 保存 | 真空 | 深紫 #1A1824 | 霜白 #B0B8C0 | 绝对零度 |
| 4 | 残余 | 灰烬 | 炭黑 #1A1A1A | 暖灰 #8A7A78 + 暗红 #6A4A44 | 灾后余温 |

四张图的暗场色分别是：暗绿、暗蓝、暗紫、纯黑——信号色分别是：绿、蓝白、霜白、暖灰+暗红——视觉上不可能混淆。
