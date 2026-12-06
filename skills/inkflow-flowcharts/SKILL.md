---
name: inkflow-flowcharts
description: 用 inkflow 设计语言生成出版级流程图。当用户要求"画个流程图/流程图表"、把 Mermaid flowchart 代码渲染成好看的图、生成架构流水线图、状态机或决策分支图，或强调"高级感/印刷级/设计师级"的图表时使用。产出自包含 HTML（内联 SVG），含 paper/night 双主题、入场动画与悬浮路径高亮。
---

# inkflow 流程图生成

## 目标产出

用户给出流程结构（自然语言描述或 Mermaid flowchart 子集代码）后，产出一个**自包含 HTML 文件**（内联 SVG + CSS + 少量 JS），视觉严格遵循 inkflow 设计语言。默认同时交付 paper（暖纸）与 night（暖墨）两套主题，通过右上角切换；不依赖任何外部 JS 库（字体走 Google Fonts CDN，可离线降级）。

## 工作流程

1. **确定结构**：从用户描述整理节点与边。若用户给出 Mermaid 子集代码，按 `references/visual-language.md` §12 的对照表解析。
2. **确定方向**：`TB`（默认）、`LR`、`BT`、`RL`。纵向主链用 TB，分支多的横向流程用 LR。
3. **分配语义类**：默认节点用纸面样式；起止节点 `solid` 或 `accent`；判定用菱形；分类强调至多挑 1-2 个语义色（olive/slate/plum）；外部/弱节点 `ghost`。每张图至多一条强调色路径。
4. **手工布局**：按层排布，主轴居中；同层间距 ≥32px，层间距 ≥56px；连线正交路由、转角 8px 圆角；回边绕行外侧用三次贝塞尔。
5. **输出**：按 `references/visual-language.md` 的精确规格（token 值、类名、marker 定义、动画与交互脚本、页面骨架）产出单文件 HTML。
6. **自检**：节点文字不溢出（文字包围盒 ≤ 节点框 - 16px）；对比度 AA；`prefers-reduced-motion` 与 print 下动画禁用、内容完整；390px 视口等比缩放可读。

## 硬性规则

- 描边 1.25px 发丝线；矩形节点 rx 10；药丸 h36/rx18；虚线容器 5/5；箭头为 8px 线画小箭头。
- 字体三轨：Source Serif 4（展示标题）/ Inter（节点标签）/ JetBrains Mono（tag、边标签、药丸文字，大写 + 字距）。回退栈见参考。
- 颜色只能取参考中的 token 值；**禁止**渐变、发光、重阴影、霓虹描边、糖果色。
- 边标签放在纸色 chip 上遮住连线；节点内为 tag（mono 9px）+ label（sans 13.5px）两行式。
- 布局坐标用整数或 .5；同一图内几何关系必须精确对齐（居中轴、等距）。

## 参考

- 视觉规格（token、几何、类名、CSS/JS 全文、HTML 骨架、自检清单）：[references/visual-language.md](references/visual-language.md)
- 完整成品示例：本仓库 `design/prototype.html`（三张手工图：Agent 循环 / 请求生命周期 / 子图流水线）

## 交付

- 默认输出到用户指定路径；未指定时输出 `<cwd>/flowchart.html` 并在回复中给出打开方式。
- 回复中附一句如何切换主题与交互，不超过两行。
