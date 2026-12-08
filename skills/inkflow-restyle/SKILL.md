---
name: inkflow-restyle
description: 把已有图表重绘为 inkflow 设计语言。当用户提供 Mermaid 代码、drawio/XML、截图或文字大纲，要求"统一成 inkflow 风格""重绘/美化已有流程图""把旧图翻译成印刷级"时使用。语义零增删，只升级视觉。
---

# inkflow 图表重绘

## 目标产出

把用户已有的图表（不论来源）无损转换为 inkflow 设计语言成品：默认自包含 HTML（内联 SVG + paper/night 双主题 + 入场动效）；用户要求嵌入文档或打印时，交付纯 SVG（paper 与 night 各一份）。

## 工作流程

1. **摄入源**，按类型处理：
   - **Mermaid 代码**：按 `../inkflow-flowcharts/references/visual-language.md` §12 的对照表解析。范围外语义（sequenceDiagram、classDiagram、stateDiagram 等）不做流程图化猜测，明确告知不支持并建议改用 `flowchart` 改写。
   - **drawio / 其他 XML、JSON**：提取节点（文本、形状、分组）与边（起止、标签）。结构无法可靠还原时，要求用户改给 Mermaid 代码或文字大纲。
   - **截图 / 图片**：先转写语义清单（节点、边、标签、分组），把不确定项列给用户确认；**确认前不出图**。
   - **文字描述**：按 inkflow-flowcharts 的结构整理流程执行。
2. **建立中性 IR**：节点（id / 形状 / 文本 / 分组）、边（源 / 目标 / 标签 / 线型）。IR 完成前不碰视觉。
3. **语义类映射**：丢弃旧图全部配色，按下表重新分配；映射有歧义时逐条说明。
4. **布局重排**：不照搬旧坐标。按 visual-language.md §7 重新布局，方向按图的密度选择：主链长用 TB，分支宽用 LR。
5. **产出**：按 visual-language.md 的精确规格输出（token、类名、动效、页面骨架）。
6. **自检**：先过语义核对（节点/边数量与标签和源一致），再过视觉自检清单（visual-language.md §13）。

## 语义类映射

| 旧图特征 | inkflow 处理 |
|---|---|
| 起止 / 终结节点 | 起点 `solid` 药丸；终态 `accent` 药丸（全图唯一） |
| 判定 / 分支 | 菱形 + yes/no 边标签 chip |
| 外部系统 / 弱化环节 | `ghost` 虚线框 |
| 分组背景 / 泳道 | subgraph 虚线容器 + mono 大写标签 |
| 旧图主题色、多花色节点 | 一律丢弃；分类色只用 olive / slate / plum，至多两种 |
| 旧图阴影、渐变、粗描边 | 一律丢弃，改 hairline + 纸面层次 |

## 硬性规则

- **语义零增删**：不合并、不丢弃、不杜撰节点与边；标签原样保留（统一大小写或改写措辞需用户同意）。
- 旧图视觉全部弃用——重绘的价值就是统一设计语言；不复刻任何旧配色或坐标。
- 视觉输出完全服从 visual-language.md；不得即兴发明样式。
- 图片源必须走"语义清单确认"关卡。

## 参考

- 输出规格（token、几何、类名、动效、自检清单）：[../inkflow-flowcharts/references/visual-language.md](../inkflow-flowcharts/references/visual-language.md)

## 交付

- 默认输出到用户指定路径；未指定时 `<cwd>/flowchart.html`。
- 回复列出：源类型、节点/边数量、丢弃的旧视觉特征、每类节点的语义映射结果，不超过六行。
