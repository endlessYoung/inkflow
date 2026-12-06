# inkflow 视觉语言规范 v0.1

> 本文件是生成流程图的唯一权威规格。所有取值必须原样使用，不得即兴调整。

## 1. 气质定义

暖纸印刷感 × 精密工程图。像 Anthropic 的排版、Apple 的精度。

**禁止**：渐变、发光、重阴影、霓虹描边、糖果色、粗描边（>2px）、多套强调色混用、圆角时大时小。
**允许**：单一强调路径（一条边或其终态节点用 clay 色）、克制的语义分类色（至多两种）。

## 2. 颜色 Token

所有颜色必须通过 CSS 变量引用（`var(--ik-*)`），主题切换只替换变量，不重绘 SVG。

### paper（默认，暖纸）

| Token | 值 | 用途 |
|---|---|---|
| `--ik-bg` | `#f2efe7` | 页面底色 |
| `--ik-plate` | `#fbf9f4` | 图表卡片底、chip 底 |
| `--ik-node` | `#fffdf9` | 节点填充 |
| `--ik-ink-1` | `#23211c` | 主文字、solid 节点填充 |
| `--ik-ink-2` | `#5d594e` | 次级文字 |
| `--ik-ink-3` | `#8a8578` | tag、边标签、图注 |
| `--ik-ink-inverse` | `#fbf9f4` | 实底上的文字 |
| `--ik-line` | `rgba(35,33,28,.18)` | 细线、容器虚线、分区 |
| `--ik-line-strong` | `rgba(35,33,28,.42)` | 节点描边、连线、箭头 |
| `--ik-grid-dot` | `rgba(35,33,28,.10)` | 卡片点阵底纹 |
| `--ik-clay` | `#c4674a` | 强调（陶土） |
| `--ik-olive` | `#6e7d4f` | 语义分类（橄榄） |
| `--ik-slate` | `#5b7595` | 语义分类（石板蓝） |
| `--ik-plum` | `#8e6584` | 语义分类（梅紫） |
| `--ik-*-tint` | 同色 10% 透明度 | 语义节点填充 |

### night（暖墨）

`bg #121211 · plate #1a1917 · node #201f1c · ink-1 #eae7df · ink-2 #a9a498 · ink-3 #7a7568 · inverse #1a1917 · line rgba(234,231,223,.16) · line-strong rgba(234,231,223,.38) · grid-dot rgba(234,231,223,.08) · clay #d98a6c · olive #9daf7e · slate #8fa8c8 · plum #b98cae`（tint 为 12% 透明度）。

### 几何与动效 Token

```css
--ik-radius-node: 10px;      /* 矩形节点圆角 */
--ik-radius-plate: 20px;     /* 图表卡片圆角 */
--ik-stroke: 1.25px;         /* 全部描边 */
--ik-ease: cubic-bezier(0.16, 1, 0.3, 1);   /* Apple 式出场曲线 */
--ik-tick: 220ms;            /* 悬浮过渡 */
--ik-in-node: 700ms;         /* 节点入场 */
--ik-in-edge: 650ms;         /* 边线描画 */
--ik-stagger: 90ms;          /* 错峰间隔 */
```

## 3. 字体

```css
--ik-serif: 'Source Serif 4', 'Songti SC', Georgia, serif;
--ik-sans: 'Inter', 'PingFang SC', 'Microsoft YaHei UI', system-ui, sans-serif;
--ik-mono: 'JetBrains Mono', 'Cascadia Code', ui-monospace, monospace;
```

Google Fonts 引用：

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&family=Source+Serif+4:opsz,wght@8..60,600&display=swap" rel="stylesheet" />
```

字号轨：

| 元素 | 字体 | 规格 |
|---|---|---|
| 页面标题 | serif | `600 46px/1.08`, letter-spacing -0.01em |
| 图区标题（h2 可选） | serif | `600 26px/1.2` |
| 节点 tag | mono | `500 9px`, letter-spacing .12em, 大写, fill ink-3 |
| 节点 label | sans | `500 13.5px`, fill ink-1 |
| 药丸文字 | mono | `500 10.5px`, letter-spacing .14em, 大写, fill ink-inverse |
| 边标签 | mono | `500 10px`, letter-spacing .06em, fill ink-3 |
| 图注 / 编号 | mono | `500 10.5px`, letter-spacing .1em, 大写, fill ink-3 |

## 4. 节点形状

| Mermaid 语法 | 形状 | SVG 几何 |
|---|---|---|
| `A[文本]` | 矩形 | `rect rx=10`；单行 h 48，双行（tag+label）h 52；宽度 = 文本宽 + 32 内边距，最小 120 |
| `A(文本)` | 大圆角矩形 | 同矩形，`rx=16` |
| `A([文本])` | 药丸（起止） | `h=36, rx=18`，实底（solid 或 accent），文字用药丸字号 |
| `A{文本}` | 菱形（判定） | `polygon` 四顶点，半宽 52–62，半高 42–46；中心点 `(cx,cy)` 顶点为 `cx±半宽, cy∓半高` |
| `A((文本))` | 圆形 | `r = max(28, 文本宽/2+12)` |
| `:::ghost` | 虚线框 | `rx=10, stroke-dasharray: 4 4, fill: transparent` |

节点内两行式：tag 基线在 rect_top+20，label 基线在 rect_top+37（h=52 时）。
文字一律 `text-anchor="middle"`，x = 节点中心。

## 5. 语义类

| 类 | 表现 |
|---|---|
| `solid` | 填充 ink-1，文字 ink-inverse（用于起点） |
| `accent` | 填充 clay，文字 ink-inverse（用于终态/强调，全图限一个） |
| `olive` / `slate` / `plum` | 填充对应 tint，描边对应色（用于分类） |
| `ghost` | 透明填充，虚线描边 line-strong |

## 6. 连线与边标签

- 实线：`stroke: var(--ik-line-strong); stroke-width: 1.25; fill: none;`
- 虚线：`stroke-dasharray: 4 4`；加粗：`stroke-width: 2`
- 箭头 marker：8×8，`markerUnits="userSpaceOnUse"`：

```html
<marker id="ar-ink" viewBox="0 0 8 8" refX="6.2" refY="4" markerWidth="8" markerHeight="8" markerUnits="userSpaceOnUse" orient="auto">
  <path d="M1.2 1 L6.4 4 L1.2 7" fill="none" stroke="var(--ik-line-strong)" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"/>
</marker>
<marker id="ar-clay" ...同上，stroke 换 var(--ik-clay).../>
```

- 正交路由：直线段 + 转角 8px 圆角（`Q` 二次贝塞尔或 `A` 圆弧）；路径终点比目标节点边缘留 4px 间隙。
- 回边（循环）：绕行层外侧，用三次贝塞尔 `C`，控制点距节点 ≥60px，入点箭头水平或垂直正对节点边缘中点。
- 边标签 chip：`rect` 填充 `var(--ik-plate)`、`rx=4`、四周 padding ≈8px，覆盖在连线之上遮线；文字 mono 10px ink-3。
- 悬浮高亮时，高亮边转 clay 色并切换 `marker-end: url(#ar-clay)`。

## 7. 布局规则

- 方向：`TB` 主轴纵向、`LR` 横向；`BT`/`RL` 等于反向排布。
- TB 时所有节点中心 x 对齐主轴（默认画布中心）；LR 时中心 y 对齐。
- 同层节点间距 ≥32px；层间距 ≥56px；菱形分支沿主轴两侧对称展开，分支层与主链层错开 ≥40px。
- 判定菱形出边：label 为 `yes/no`（或用户语义近义词），chip 放在曲线中点旁。
- 画布四周留白 ≥48px；坐标为整数或 .5。
- 含分组（subgraph）时：容器 `rect rx=14, stroke-dasharray 5 5, fill none`，mono 9.5px 大写标签置于容器左上外側 10px 处。

## 8. 动效

```css
@keyframes nk-in { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }
@keyframes nk-draw { to { stroke-dashoffset: 0; } }

.nk-node { animation: nk-in var(--ik-in-node) var(--ik-ease) both; animation-delay: calc(140ms + var(--i, 0) * var(--ik-stagger)); }
.nk-edge {
  stroke-dasharray: 1; stroke-dashoffset: 1;   /* 配合 pathLength="1" */
  animation: nk-draw var(--ik-in-edge) var(--ik-ease) both;
  animation-delay: calc(100ms + var(--i, 0) * var(--ik-stagger));
}
```

- 每个节点/边添加内联 `style="--i:N"`，N 按流程顺序 0 起递增。
- 所有 edge `<path>` 必须有 `pathLength="1"`。
- 悬浮：指针进入节点，邻接节点+边+chip 保持全亮（`.nk-lit`），其余降至 `opacity: .22`；220ms 过渡。
- 媒体查询降级：

```css
@media (prefers-reduced-motion: reduce) {
  .nk-node, .nk-edge { animation: none !important; }
  .nk-edge { stroke-dasharray: none; stroke-dashoffset: 0; }
}
@media print {
  .nk-node, .nk-edge { animation: none !important; opacity: 1; }
  .nk-edge { stroke-dasharray: none; stroke-dashoffset: 0; }
}
```

## 9. SVG 全套 CSS（原样复制）

```css
.nk-node rect, .nk-node polygon { fill: var(--ik-node); stroke: var(--ik-line-strong); stroke-width: var(--ik-stroke); transition: fill .35s var(--ik-ease), stroke .35s var(--ik-ease); }
.nk-node--solid rect { fill: var(--ik-ink-1); stroke: var(--ik-ink-1); }
.nk-node--accent rect { fill: var(--ik-clay); stroke: var(--ik-clay); }
.nk-node--olive rect { fill: var(--ik-olive-tint); stroke: var(--ik-olive); }
.nk-node--slate rect { fill: var(--ik-slate-tint); stroke: var(--ik-slate); }
.nk-node--plum rect { fill: var(--ik-plum-tint); stroke: var(--ik-plum); }
.nk-node--ghost rect { fill: transparent; stroke: var(--ik-line-strong); stroke-dasharray: 4 4; }

.nk-tag { font: 500 9px var(--ik-mono); letter-spacing: .12em; fill: var(--ik-ink-3); text-transform: uppercase; }
.nk-label { font: 500 13.5px var(--ik-sans); fill: var(--ik-ink-1); }
.nk-node--solid .nk-label, .nk-node--accent .nk-label { fill: var(--ik-ink-inverse); }
.nk-pill { font: 500 10.5px var(--ik-mono); letter-spacing: .14em; fill: var(--ik-ink-inverse); text-transform: uppercase; }
.nk-pill--outline { fill: var(--ik-ink-2); }

.nk-edge { fill: none; stroke: var(--ik-line-strong); stroke-width: var(--ik-stroke); transition: stroke .35s var(--ik-ease), opacity var(--ik-tick) var(--ik-ease); }
.nk-edge.nk-lit { stroke: var(--ik-clay); marker-end: url(#ar-clay); }

.nk-cap { font: 500 10px var(--ik-mono); letter-spacing: .06em; fill: var(--ik-ink-3); }
.nk-chip { fill: var(--ik-plate); }

.nk-cluster rect { fill: transparent; stroke: var(--ik-line); stroke-dasharray: 5 5; }
.nk-cluster-label { font: 500 9.5px var(--ik-mono); letter-spacing: .14em; fill: var(--ik-ink-3); text-transform: uppercase; }

.nk-node, .nk-edge, .nk-capgroup { transition: opacity var(--ik-tick) var(--ik-ease); }
.chart.is-focus .nk-node:not(.nk-lit),
.chart.is-focus .nk-edge:not(.nk-lit),
.chart.is-focus .nk-capgroup:not(.nk-lit) { opacity: .22; }
```

## 10. 交互脚本（原样复制）

```html
<script>
  document.querySelectorAll('.chart').forEach((chart) => {
    const edges = Array.from(chart.querySelectorAll('[data-edge]'));
    const caps = Array.from(chart.querySelectorAll('.nk-capgroup'));
    const lit = new Set();
    const litNode = (id) => {
      const el = chart.querySelector('[data-node="' + id + '"]');
      if (el) { el.classList.add('nk-lit'); lit.add(el); }
    };
    const clear = () => {
      chart.classList.remove('is-focus');
      lit.forEach((el) => el.classList.remove('nk-lit'));
      lit.clear();
    };
    const highlight = (id) => {
      clear();
      chart.classList.add('is-focus');
      litNode(id);
      edges.forEach((edge) => {
        if (edge.dataset.a === id || edge.dataset.b === id) {
          edge.classList.add('nk-lit'); lit.add(edge);
          litNode(edge.dataset.a === id ? edge.dataset.b : edge.dataset.a);
        }
      });
      caps.forEach((cap) => {
        if (cap.dataset.capA === id || cap.dataset.capB === id) { cap.classList.add('nk-lit'); lit.add(cap); }
      });
    };
    chart.querySelectorAll('[data-node]').forEach((node) => {
      node.addEventListener('pointerenter', () => highlight(node.dataset.node));
    });
    chart.addEventListener('pointerleave', clear);
  });
  const root = document.documentElement;
  const bp = document.getElementById('t-paper');
  const bn = document.getElementById('t-night');
  const setTheme = (t) => {
    root.dataset.theme = t;
    bp.setAttribute('aria-pressed', String(t === 'paper'));
    bn.setAttribute('aria-pressed', String(t === 'night'));
  };
  bp.addEventListener('click', () => setTheme('paper'));
  bn.addEventListener('click', () => setTheme('night'));
</script>
```

边与 chip 必须带数据属性：边 `data-edge data-a="起点id" data-b="终点id"`，chip `data-cap-a data-cap-b`，节点 `data-node="id"`。

## 11. 页面骨架

```html
<!doctype html>
<html lang="zh-CN" data-theme="paper">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>…</title>
  <!-- Google Fonts + :root/html[data-theme] token 块（见 §2/§3）+ §9 SVG CSS + 页面 CSS -->
</head>
<body>
  <svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs><!-- §6 两个 marker --></defs></svg>
  <div class="page">
    <header class="masthead">
      <p class="eyebrow">INKFLOW …</p>
      <h1>…</h1>
      <div class="toggle" role="group" aria-label="Theme">
        <button id="t-paper" aria-pressed="true">Paper</button>
        <button id="t-night" aria-pressed="false">Night</button>
      </div>
    </header>
    <section class="stage">
      <div class="figcap"><span>Fig. 01 — 图名</span><span>TB · 描述</span></div>
      <div class="plate">
        <svg class="chart" id="chart-a" viewBox="0 0 W H" role="img" aria-labelledby="ta">
          <title id="ta">图名</title>
          <!-- edges → caps → nodes（节点盖在边上方） -->
        </svg>
      </div>
    </section>
  </div>
  <!-- §10 脚本 -->
</body>
</html>
```

页面 CSS 关键值：`.page { max-width: 1120px; margin: 0 auto; padding: 64px 40px; }`；`.plate { background: var(--ik-plate); border: 1px solid var(--ik-line); border-radius: var(--ik-radius-plate); padding: 36px 32px; background-image: radial-gradient(var(--ik-grid-dot) 1px, transparent 1px); background-size: 18px 18px; }`；`.plate svg { width: 100%; height: auto; }`；`.figcap` 为两端对齐 mono 10.5px 大写，下边框 1px line。移动端 ≤720px 时 padding 收窄、标题 34px。

## 12. Mermaid flowchart 子集对照

| 语法 | 含义 |
|---|---|
| `flowchart TB` / `graph LR` | 方向：TB/TD/BT/LR/RL |
| `A[文本]` `A(文本)` `A([文本])` `A{文本}` `A((文本))` | 节点形状（§4） |
| `-->` `---` `-.->` `==>` | 实线箭头 / 无箭头线 / 虚线箭头 / 粗箭头 |
| `A -->\|yes\| B` 或 `A -- yes --> B` | 带标签边 |
| `subgraph 名称 … end` | 虚线分组容器（单层） |
| `%% 注释` | 注释；首条注释可作 `<title>` |
| `A[文本]:::accent` | 语义类（§5） |

## 13. 自检清单（交付前逐项过）

1. 所有颜色均来自 `var(--ik-*)`，无硬编码十六进制（token 定义处除外）。
2. 描边 1.25、矩形 rx10、药丸 h36、虚线 4/4 与 5/5 区分正确。
3. 文字不溢出节点（文字宽 ≤ 节点宽 - 32；两行节点 h≥52）。
4. 同一图只有一条 clay 强调路径；语义分类色 ≤2 种。
5. 边留 4px 入点间隙；转角圆角 8px；回边距节点 ≥60px。
6. 入场 stagger 的 `--i` 连续无跳跃；边带 `pathLength="1"`。
7. reduced-motion 与 print 降级存在；`role="img"` + `<title>` 存在。
8. 390px 宽度下无横向滚动，字号视觉 ≥9px。
9. 主题切换无重排闪烁；悬浮高亮邻接正确、移出即清除。
