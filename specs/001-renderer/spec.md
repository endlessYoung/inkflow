# inkflow · 规格说明书 001 — 流程图渲染器

- **状态**：Draft，等待 M1 UI 设计评审（`design/prototype.html`）
- **日期**：2026-12-06
- **输入**：flowchart 文本代码（Mermaid flowchart 风格子集）
- **输出**：出版级静态 SVG（可嵌入任意网页）

## 1. 问题与目标

现有流程图工具（Mermaid 默认主题、draw.io 默认风）的视觉停留在"工程草图"层面：配色刺眼、字距粗放、节点同质、动效缺失。inkflow 的目标是让一行行流程图代码直接渲染出印刷品级的图表 —— 参考 Anthropic 的编辑排版气质与 Apple 的精密感：暖纸底、克制的语义色、精确对齐、有节制的动效。

**一句话目标**：让 flowchart 代码的默认产物就是可以直接放进设计作品集的样子。

## 2. 范围

### v1 包含

- flowchart 语法子集解析（见 §3）
- 分层 DAG 自动布局，支持 TB / TD / BT / LR / RL 五方向
- 正交圆角连线路由，循环边回退为曲线
- 语义节点类（accent / olive / slate / plum / ghost / solid）
- `paper`（暖纸）与 `night`（墨夜）两套主题，全部由 token 驱动
- 入场动画（节点错峰渐入 + 边线描画）与悬浮邻接路径高亮
- 纯函数渲染 API，Node 环境无 DOM 可运行

### v1 不包含

- sequence / class / ER / gantt 等其他图种
- 拖拽编辑、可视化编辑器
- Mermaid 全语法（handDrawn、linkStyle 任意样式、HTML label、click 事件）
- 嵌套 subgraph（降级为并列并给出警告，见 FR-4）
- PNG / PDF 导出（后续独立包装）

## 3. 输入语言（语法子集）

| 语法 | 含义 |
|---|---|
| `flowchart TB` / `graph LR` | 声明图与方向：`TB`/`TD` 上→下、`BT`、`LR`、`RL` |
| `A[文本]` | 矩形节点（默认形状） |
| `A(文本)` | 圆角节点 |
| `A([文本])` | 胶囊节点（起止态） |
| `A{文本}` | 菱形节点（判定） |
| `A((文本))` | 圆形节点 |
| `A --> B` | 实线箭头 |
| `A --- B` | 实线无箭头 |
| `A -.-> B` | 虚线箭头 |
| `A ==> B` | 加粗箭头 |
| `A -->\|yes\| B` / `A -- yes --> B` | 带标签的边 |
| `subgraph 名称 … end` | 虚线分组容器（v1 仅单层） |
| `%% 注释` | 注释；首个注释自动作为图表的 `<title>` |
| `A[文本]:::accent` | 语义类，见 FR-5 |

### 示例

```mermaid
flowchart TB
  %% Agent 循环
  P([Prompt]) --> T[Reason]:::slate
  T --> A[Call tool] --> O[Observe]
  O --> D{Done?}
  D -->|no| T
  D -->|yes| F([Final answer]):::accent
```

## 4. 功能需求

### FR-1 解析头部与方向
识别 `flowchart`/`graph` 声明与五种方向词；缺省方向为 `TB`。
**AC**：五种方向的样例图主轴正确；未知方向词报错并给出行号。

### FR-2 节点形状子集
支持 §3 表中五种形状。未知形状（如 `A[[x]]`）不白屏：该行按矩形降级渲染 + 控制台警告（含行号）。
**AC**：降级样例可见且带警告。

### FR-3 边子集
支持 §3 表中四种线型与两种标签写法。虚线边渲染为 4/4 dasharray，加粗边 stroke-width 2。
**AC**：四种线型在样例中可肉眼区分。

### FR-4 subgraph 分组
子图渲染为带标签的虚线圆角容器，作为布局单元参与分层；嵌套 subgraph 降级为并列容器 + 警告。
**AC**：单层分组样例的容器标签位于容器左上；嵌套样例不崩溃。

### FR-5 语义节点类
- `accent`（陶土色实底，用于终态/强调）、`solid`（墨色实底，用于起点）
- `olive` / `slate` / `plum`（低饱和语义描边 + 10% 同色底，用于分类）
- `ghost`（虚线描边，用于外部/弱节点）

全部颜色引用主题 token；`paper` 与 `night` 两套取值。
**AC**：六类在两主题下均渲染；节点内文字对比度 ≥ 4.5:1（两个主题分别测量）。

### FR-6 布局
分层 DAG：rank 分配（最长路径）+ 层内重心排序（barycenter）；同层节点最小间距 32px，层间距最小 56px；回边（循环）以 orthogonal 路由 + 8px 圆角转弯，回边绕行层外侧。
**AC**：5 个 golden 样例（含菱形分支、回边、分组）重复渲染产出字节级一致；节点无重叠（自动化检查包围盒不相交）。

### FR-7 主题
`paper`（默认）/ `night` 两套；所有颜色、字体、尺寸来自 token。主题切换仅替换 CSS 变量，不重渲染 SVG。
**AC**：切换主题时 SVG DOM 不变（MutationObserver 无记录），视觉即时变化。

### FR-8 动效与交互
- 入场：节点 700ms 渐入上浮（translateY 6px→0），stagger 90ms；边线 650ms 描画（pathLength=1 + dashoffset）
- 悬浮：指针进入节点时，邻接节点与边保持全亮，其余降至 22% 透明度；高亮边转为 accent 色；220ms 过渡
- `attachInteractions(svg)` 为浏览器侧可选增强；纯 SVG 输出不含 JS
- `prefers-reduced-motion: reduce` 下禁用全部动画与过渡

**AC**：开启 reduced-motion 时无 animation/transition 生效；悬停路径高亮在 Chromium/Safari/Firefox 最新稳定版可用。

### FR-9 API
```ts
render(source: string, opts?: { theme?: 'paper' | 'night' }): {
  svg: string
  width: number
  height: number
  warnings: string[]
}
attachInteractions(svgEl: SVGSVGElement): () => void
```
**AC**：Node 环境（无 DOM）可完成 `render` 并返回合法 SVG 字符串；`attachInteractions` 幂等，调用返回的函数可完整卸载监听。

### FR-10 可访问性
- 根 `<svg>` 带 `role="img"` 与 `<title>`（取源码首条注释，缺省为 "Flowchart"）
- 文本对比度 AA（与 FR-5 AC 合并验收）
- 390px 视口下图表等比缩放，最小可读字号对应视觉 ≥ 9px

**AC**：E2E-4 中 390px 截图人工评审通过。

## 5. 设计语言（M1 已定稿）

- **底色气质**：暖纸 `#F2EFE7` / 暖墨 `#121211`，非纯白纯黑
- **字体**：展示衬线 Source Serif 4（替代 Tiempos 气质）、正文 Inter、标签等宽 JetBrains Mono（替代 Styrene Mono 气质）
- **语义色（低饱和）**：陶土 `#C4674A`、橄榄 `#6E7D4F`、石板蓝 `#5B7595`、梅紫 `#8E6584`；night 主题统一提亮
- **形**：节点 10–12px 圆角、1.25px 发丝描边、药丸终态实底；箭头为发丝线画式小箭头；容器为 5/5 dash 虚线
- **动效曲线**：`cubic-bezier(.16, 1, .3, 1)`（Apple 式出场），只出现在入场与路径高亮
- 标准 token 定义见 `design/tokens.css`；高保真原型见 `design/prototype.html`

## 6. 质量门槛

| 项 | 要求 |
|---|---|
| 运行时依赖 | 0（core + parser + layout） |
| 体积 | core ≤ 18KB gzip（不含字体） |
| 性能 | 50 节点图 render ≤ 16ms（基准脚本验证） |
| 确定性 | golden 测试字节级一致 |
| 浏览器 | Chromium 111+ / Safari 16.4+ / Firefox 128+（依赖 color-mix 语义底） |
| 构建产物 | ESM + CJS + d.ts，`npm pack` 可直接消费 |

## 7. 端到端验收

- **E2E-1**：`design/prototype.html` 两张示例图（Agent loop / Request lifecycle）用真实代码渲染后与原型视觉一致（人工评审）
- **E2E-2**：主题切换无重排、无闪烁（FR-7 AC 自动化 + 人工确认）
- **E2E-3**：语法错误给出行号与原文片段，显示错误卡片而非白屏
- **E2E-4**：390px 宽度下图表缩放可读
- **E2E-5**：`npm pack` 后在全新目录安装，Node 导入 render 成功

## 8. 开放问题

- npm 包名：`inkflow` 可能已被占用，发布前查重定名（不影响本地开发）
- 是否在 M1 评审后调整语义类集合（增加 `sand` 等）

## 9. SDD 里程碑

- **M0 规格**：本文件 ✔
- **M1 UI 设计**：`design/tokens.css` + `design/prototype.html` — 本轮产出，**评审门：作者批准后方可进入 M2**
- **M2 技术方案**：`plan.md`（解析器、布局算法选型、模块边界、测试策略）
- **M3 任务拆分**：`tasks.md`（逐任务可验收）
- **M4 TDD 实现**：测试先行，逐任务绿测 + golden 对齐 + E2E 验收
