# Editorial Publishing v2.0 差异化验证

4个关键词 × 4种材料逻辑 → 4张视觉上完全不同的封面。

---

## 验证1：「记忆」→ 活字逻辑

**情绪**：温暖/文学/记忆  
**材料逻辑**：活字（暖纸+深墨压印）  
**精神气质**：克制的丰富

```json
{
  "style": "editorial-publishing",
  "material_logic": "letterpress",
  "input_text": "记忆",
  "canvas": { "width": 1024, "height": 1024 },
  "palette": {
    "primary": ["warm ivory book paper #F5F0E8", "letterpress warm black #2A2420"],
    "accent": ["diluted ink wash #8A8480", "seal red #B83030"],
    "forbidden": "no saturation above 25%, no pure black/white, no commercial colors"
  },
  "typography": {
    "main_text": "记忆",
    "weight": "55% visual weight",
    "role": "architectural container, strokes pressed into paper fiber",
    "secondary": "MEMORY AS SHELTER (vertical, left edge, 1/12 size)",
    "tertiary": "痕迹不是过去的残留，而是未来的地图 (bottom, 1/20 size)"
  },
  "composition": {
    "layout": "text pressed into warm ivory paper, ink sinks into fiber with physical depth",
    "motif": "text frame wrapping image",
    "whitespace": "50% considered void, page margins"
  },
  "elements": {
    "primary": "geometric trace of a hand reaching, abstracted to color block",
    "secondary": "single thin letterpress impression line",
    "max_elements": 2
  },
  "light": "paper diffused light, soft non-directional ambient of reading",
  "mood": "restrained richness, ink and paper in quiet conversation",
  "negative_prompt": "figurative humans, soft photography, cute illustration, high saturation, 3D render, floating text"
}
```

**预期视觉**：暖米白纸面上，深棕黑"记忆"二字压入纸纤维，字的框架内收纳一个极简的伸手几何色块，极小朱红印章点缀。温暖、文学、有物理印刷感。

---

## 验证2：「秩序」→ 胶印逻辑

**情绪**：理性/结构/精确  
**材料逻辑**：胶印（冷白纸+精确冷灰）  
**精神气质**：思想的建筑

```json
{
  "style": "editorial-publishing",
  "material_logic": "offset",
  "input_text": "秩序",
  "canvas": { "width": 1024, "height": 1024 },
  "palette": {
    "primary": ["cool white coated paper #E8EAE8", "offset grey #3A3A3A"],
    "accent": ["type metal grey #5A5A58", "carbon blue-grey #4A5A6A"],
    "forbidden": "no saturation above 25%, no warm tones, no ivory"
  },
  "typography": {
    "main_text": "秩序",
    "weight": "60% visual weight",
    "role": "Swiss grid structure, precise uniform placement",
    "secondary": "ORDER AS ARCHITECTURE (vertical, right edge, 1/12 size)",
    "tertiary": "网格不是限制，而是自由的前提 (bottom, 1/20 size)"
  },
  "composition": {
    "layout": "Swiss grid, text as mathematical division of cool white surface",
    "motif": "grid framework with cropped negative space",
    "whitespace": "45% interlinear breathing, grid-governed"
  },
  "elements": {
    "primary": "thin grid lines and number markers, archival precision",
    "secondary": "small geometric square cropped by text frame",
    "max_elements": 2
  },
  "light": "coated paper flat reflection, cold even precise",
  "mood": "architecture of thought, text as structure content as inhabitant",
  "negative_prompt": "figurative humans, soft photography, warm tones, organic textures, 3D render"
}
```

**预期视觉**：冷白铜版纸上，冷灰"秩序"二字精确均匀排列，瑞士网格线贯穿画面，蓝色编号点缀。理性、精确、现代印刷感。和验证1的暖纸深墨完全不同。

---

## 验证3：「呼吸」→ 手工纸逻辑

**情绪**：有机/自然/呼吸  
**材料逻辑**：手工纸（牛皮纸色+水墨渗透）  
**精神气质**：克制的丰富

```json
{
  "style": "editorial-publishing",
  "material_logic": "handmade_paper",
  "input_text": "呼吸",
  "canvas": { "width": 1024, "height": 1024 },
  "palette": {
    "primary": ["kraft paper #C8B8A0", "letterpress black #2A2420"],
    "accent": ["aged paper oxidized #D4C8A8", "diluted ink wash #8A8480"],
    "forbidden": "no saturation above 25%, no blue, no red, no cool whites"
  },
  "typography": {
    "main_text": "呼吸",
    "weight": "50% visual weight",
    "role": "ink bleeding into handmade paper fiber, organic edge",
    "secondary": "BREATH AS RESISTANCE (vertical, left edge, 1/12 size)",
    "tertiary": "每一次呼吸都是一次微小的抵抗 (bottom, 1/20 size)"
  },
  "composition": {
    "layout": "ink bleeds into handmade paper fiber, organic irregular edges",
    "motif": "large void with structural counterpoint",
    "whitespace": "55% considered void, breathing space between elements"
  },
  "elements": {
    "primary": "organic ink wash trace expanding from text strokes",
    "secondary": "single thin vertical line like a plant stem",
    "max_elements": 2
  },
  "light": "paper diffused light, warm natural reading ambient",
  "mood": "ink and fiber breathing together, organic resistance",
  "negative_prompt": "figurative humans, geometric precision, cold tones, high saturation, 3D render, digital feel"
}
```

**预期视觉**：牛皮纸色底上，墨黑"呼吸"二字的笔画边缘不规则渗透，像墨在纸纤维中扩散。有机、自然、手写感。和验证1的精确压印、验证2的冷白网格完全不同。

---

## 验证4：「紧急状态」→ 新闻纸逻辑

**情绪**：紧迫/现场/即时  
**材料逻辑**：新闻纸（灰黄纸+粗黑标题）  
**精神气质**：时间的层次

```json
{
  "style": "editorial-publishing",
  "material_logic": "newsprint",
  "input_text": "紧急状态",
  "canvas": { "width": 1024, "height": 1024 },
  "palette": {
    "primary": ["newsprint yellow-grey #D8D0B8", "letterpress black #2A2420"],
    "accent": ["seal red #B83030"],
    "forbidden": "no saturation above 25%, no blue, no green, no warm ivory, no cool white"
  },
  "typography": {
    "main_text": "紧急状态",
    "weight": "65% visual weight",
    "role": "bold headline on cheap paper, urgent and raw",
    "secondary": "STATE OF EMERGENCY NO.47 (vertical, right edge, 1/10 size)",
    "tertiary": "所有日常都可能是前紧急状态 (bottom, 1/18 size)"
  },
  "composition": {
    "layout": "bold headline on cheap yellow-grey paper, urgent raw immediate",
    "motif": "layered archive with trim marks",
    "whitespace": "35% gutter space only, dense and compressed"
  },
  "elements": {
    "primary": "thick black headline text filling the frame",
    "secondary": "small red stamp mark, thin trim lines at edges",
    "max_elements": 2
  },
  "light": "matte print surface, no reflection, ink simply exists",
  "mood": "time layers, urgency of information before aesthetics",
  "negative_prompt": "figurative humans, soft photography, elegant layout, warm tones, breathing space, 3D render"
}
```

**预期视觉**：灰黄新闻纸上，粗黑"紧急状态"四字占满画面，一个朱红小印章，细裁切线。廉价、紧迫、信息密度高。和前三张完全不同。

---

## 差异化确认

| 验证 | 关键词 | 材料逻辑 | 主色 | 墨色 | 画面基调 |
|------|--------|---------|------|------|---------|
| 1 | 记忆 | 活字 | 暖米白 #F5F0E8 | 深棕黑 #2A2420 | 温暖印刷 |
| 2 | 秩序 | 胶印 | 冷白 #E8EAE8 | 冷灰 #3A3A3A | 理性精确 |
| 3 | 呼吸 | 手工纸 | 牛皮纸 #C8B8A0 | 墨黑渗透 #2A2420 | 有机自然 |
| 4 | 紧急状态 | 新闻纸 | 灰黄 #D8D0B8 | 粗黑 #2A2420 | 紧迫粗粝 |

四张图的主色分别是：暖白、冷白、牛皮色、灰黄色——视觉上不可能混淆。
