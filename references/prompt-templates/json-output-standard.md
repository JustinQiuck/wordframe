# 极简强概念海报 · JSON Prompt 输出标准 v1.0

> **本文件定义了 `wordframe` skill 的唯一标准输出格式。**
>
> 所有风格（PM / Editorial / JHE / Constructivist）统一使用此 JSON 结构。
> 不再接受自由文本 prompt 作为最终输出。

---

## 为什么用 JSON

| 自由文本 prompt | JSON 结构化 prompt |
|---|---|
| 色彩描述散落在各段，模型容易遗漏 | 每个色 = 独立字段（hex + role + coverage%） |
| 构图、留白、主体位置混在一起 | composition 拆分为 4 个子字段 |
| 文字处理一笔带过 | 每个文字层级 = 独立对象（font / size / color / position / direction） |
| 质感、光影笼统描述 | texture / light 各有专属字段和特殊规则 |
| 负面提示一长串文字 | 结构化数组，分类明确 |
| 风格锚点缺失 | style_anchor 一句话总纲 |

**核心原则**：每个视觉决策 = 一个独立字段。模型不会遗漏，人类可以逐项检查。

---

## JSON Schema（标准模板）

以下是完整的字段定义。**标记为 [必须] 的是每次输出都必须包含的字段，[可选] 可以为空但必须存在键。**

```json
{
  "meta": {
    "style": "[必须] 风格 slug，如 posthuman-minimal / editorial-publishing / japanese-high-energy / constructivist",
    "input": "[必须] 用户输入的文字（字/词/短句）",
    "spirit": "[必须] 一段英文的精神性描述——这张海报的灵魂是什么。30-60词。这段话是整个 prompt 的概念锚点，模型在生成时会反复回到这里",
    "platform": "[可选] 输出场景，如 极简概念海报 / 书籍封面 / 品牌主视觉",
    "ratio": "[必须] 画幅比例，如 3:4 / 4:5 / 2:3",
    "poster_type": "[必须] 固定为 pure（本 skill 只做纯平面海报）"
  },

  "composition": {
    "layout": "[必须] 用英文描述完整的构图方案。150-300词。这是给模型看的'画面说明书'——读完这段应该能脑补出完整的构图",
    "negative_space": "[必须] 用英文描述留白的性质和占比。不仅要说'多少%'，更要说'这是什么性质的空'（呼吸/真空/被挤压的残余/被思考过的空间）",
    "subject_position": "[必须] 主体的位置、大小、与画面的关系",
    "text_zone": "[必须] 文字所在的区域、方向、与主体的空间关系"
  },

  "palette": {
    "ground":   {"hex": "#XXXXXX", "role": "[英文] 这个颜色的角色和含义", "coverage": "XX%"},
    "primary":  {"hex": "#XXXXXX", "role": "[英文]", "coverage": "XX%"},
    "accent":   {"hex": "#XXXXXX", "role": "[英文]", "coverage": "XX%"},
    "deepest":  {"hex": "#XXXXXX", "role": "[英文]", "coverage": "XX%"}
  },

  "texture": {
    "primary": "[必须] 用英文描述主要质感。说明质感类型（丝网印刷/纸感/磨砂/金属冷光等）、分布区域、透明度范围",
    "secondary": "[可选] 用英文描述次要质感。如果只用一种质感，写 null"
  },

  "light": {
    "type": "[必须] 简短的英文光型描述",
    "description": "[必须] 50-100词英文描述光源、方向、温度、强度",
    "[自定义规则]": "如 no_shadow / no_glow / no_volume_light 等，键名自定，值为 true"
  },

  "subject": {
    "type": "[必须] abstract / abstract_figure_symbol / geometric",
    "description": "[必须] 100-200词英文描述主体的视觉形态。这是最核心的视觉描述字段",
    "edge_treatment": "[必须] 主体边缘的处理方式（razor-sharp / soft-blend / erosion 等）",
    "[风格专属字段]": "各风格可在此添加自定义子对象，如 JHE 的 crack_system、PM 的 erosion_system、Editorial 的 container_system"
  },

  "text_layer": {
    "style": "[必须] 字体风格总描述",
    "title": {
      "content": "[必须] 核心文字内容",
      "arrangement": "[必须] 排列方式：vertical-single-column / horizontal-single-row / grid 等",
      "font": "[必须] 字体特征描述（不需要具体字体名，而是描述字重、风格、气质）",
      "size": "[必须] 相对于画面的尺寸",
      "color": "[必须] HEX 色值",
      "position": "[必须] 在画面中的位置",
      "direction": "[必须] 排列方向：vertical / horizontal",
      "[风格专属字段]": "如 PM 的 erosion_note、JHE 的 energy_gradient、Editorial 的 container_note"
    },
    "subtitle": {
      "content": "[可选] 辅助文字内容",
      "font": "[可选]",
      "size": "[可选]",
      "color": "[可选] HEX",
      "position": "[可选]"
    },
    "seal": {
      "enabled": "[可选] true/false",
      "content": "[可选] 印章/标记文字",
      "position": "[可选]",
      "color": "[可选]",
      "size": "[可选]"
    },
    "layout_notes": "[必须] 100-150词英文，描述文字与主体/画面的整体关系。这段话是对文字排版的'导演阐述'"
  },

  "negative": [
    "[必须] 字符串数组，列出所有需要避免的视觉元素。分类组织，每类3-5条"
  ],

  "style_anchor": "[必须] 一句话英文，总括这张海报的风格定位。模型在生成时会以此作为最高层级的风格约束"
}
```

---

## 各风格差异速查

同一个 JSON 结构，不同风格的字段值差异：

| 字段 | PM | Editorial | JHE | Constructivist |
|------|----|----|----|----|
| **palette.ground** | 深炭灰 #1A1A1A | 暖米白 #F8F5F0 | 墨黑 #0D0D0D | 深黑 #0A0A0A |
| **texture.primary** | 极细代码侵蚀 | 纸感/印刷质感 | 丝网印刷颗粒 | 无或极细硬边 |
| **light.type** | 单侧极柔冷光 | 温暖极柔侧光 | 铁灰平光 | 硬边平面光 |
| **subject.type** | abstract | abstract | abstract / abstract_figure_symbol | geometric |
| **text_layer.title.color** | 冷灰→中灰渐变 | 深暖灰 | 冷灰→暗朱红渐变 | 黑或红 |
| **style_anchor 关键词** | code erosion, posthuman trace, cold restraint | text as container, publication, warm restraint | Noh mask, crack system, contained eruption, silk-screen | red/black/white, propaganda geometry, revolutionary force |

---

## 风格专属扩展字段

各风格可以在 `subject` 对象内添加专属子对象：

### Japanese High-Energy

```json
"crack_system": {
  "origin": "裂纹起源位置",
  "primary_crack": "主裂纹描述（颜色/宽度/长度/方向/是否穿透轮廓）",
  "sub_cracks_on_text": "文字上的微裂纹"
}
```

### Posthuman Minimal

```json
"erosion_system": {
  "type": "code_texture / data_flow / interface_port",
  "coverage": "侵蚀面积占笔画的百分比",
  "direction": "从内部向外生长 / 从边缘向内侵蚀",
  "density": "纹理密度"
}
```

### Editorial Publishing

```json
"container_system": {
  "mechanism": "wrap / cut / contain / frame",
  "description": "文字如何包裹/切割/收纳图像",
  "integration": "文字与图像的融合方式"
}
```

### Constructivist

```json
"geometry_system": {
  "primary_shapes": "主要几何形（圆/三角/斜线/方块）",
  "dynamic_axis": "画面动势方向（对角线/放射/垂直）",
  "propaganda_elements": "编号/条形码/标语等宣传性辅助元素"
}
```

---

## 输出工作流（强制）

1. 执行完整的 6 段式分析（在思考链中完成）
2. 选择风格 + 轨道/变体
3. **按本 JSON 标准渲染完整 prompt**
4. 保存到 `assets/prompts/<style>-<slug>-<timestamp>.json`
5. 把 JSON prompt 交给图像生成工具执行

---

## 命名与保存

- 文件名：`<style>-<slug>-<timestamp>.json`
- 目录：`wordframe/assets/prompts/`
- 示例：`japanese-high-energy-silent-eruption-20260602.json`

---

## 版本

- v1.0（2026-06-02）：初始标准，基于用户提供的 JSON 结构提炼
