<div align="center">

<img src="assets/readme-hero.svg" alt="inkflow — flowcharts, set in ink" width="880" />

<h1>inkflow</h1>

<p><strong>Flowcharts, set in ink.</strong><br/>
Publication-grade SVG flowcharts from plain code — warm paper tones, hairline precision,<br/>
restrained semantic color, and choreographed motion.</p>

<p>
<a href="https://endlessyoung.github.io/inkflow/"><img src="https://img.shields.io/badge/preview-live-c4674a?style=flat-square" alt="Live preview" /></a>
<a href="#use-as-a-qoder-plugin"><img src="https://img.shields.io/badge/qoder-plugin-23211c?style=flat-square" alt="Qoder plugin" /></a>
<a href="specs/001-renderer/spec.md"><img src="https://img.shields.io/badge/status-M1%20design%20study-6e7d4f?style=flat-square" alt="Status: M1 design study" /></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-5b7595?style=flat-square" alt="License: MIT" /></a>
</p>

<p><strong>English</strong> · <a href="#简体中文">简体中文</a></p>

</div>

## Why

Flowcharts have become the most forgettable artifact in engineering: default Mermaid themes, cookie-cutter diagramming boxes, edges that read like spaghetti. inkflow starts from a different premise —

> **The default output should already be portfolio-grade.**

Feed it plain flowchart code. Get print-ready SVG with warm paper tones, a muted print-safe palette, hairline strokes, orthogonal rounded routing, and a restrained entrance choreography. The visual language is studied from Anthropic's editorial typography and Apple's precision: warm ivory instead of pure white, one accent path per chart instead of rainbow nodes, motion only where it clarifies.

<p align="center">
  <img src="assets/example-agent-loop-light.svg" width="46%" alt="Agent loop flowchart — paper theme" />
  <img src="assets/example-agent-loop-night.svg" width="46%" alt="Agent loop flowchart — night theme" />
</p>
<p align="center"><em>Fig. 01 — Agent loop · TB · loop edge · paper (left) / night (right)</em></p>

## Design language

- **Paper / Night** — warm ivory `#F2EFE7` and warm ink `#121211`. Every color is a design token; switching themes repaints without re-rendering.
- **Type triad** — *Source Serif 4* for display, *Inter* for node labels, *JetBrains Mono* for tags and edge captions. Editorial hierarchy inside a technical diagram.
- **Hairlines** — 1.25px strokes, 8px line-drawn arrowheads, 10px node radii, 8px corner radius on every orthogonal turn.
- **Restraint** — one clay accent path per chart; semantic colors (olive / slate / plum) are muted and print-safe, capped at two per diagram.
- **Motion** — 700ms staggered node entrances, 650ms edge draw-in on `cubic-bezier(.16, 1, .3, 1)`; hovering a node isolates its adjacency and dims the rest to 22%. `prefers-reduced-motion` and print disable all of it.

The canonical tokens live in [`design/tokens.css`](design/tokens.css). The full interactive study is [`design/prototype.html`](design/prototype.html) — [view it live](https://endlessyoung.github.io/inkflow/).

## Input

A Mermaid-compatible flowchart subset (the renderer itself is milestone M4; the examples above are the hand-set targets it must reproduce):

```mermaid
flowchart TB
  %% Agent loop
  P([Prompt]) --> T[Reason]:::slate
  T --> A[Call tool] --> O[Observe]
  O --> D{Done?}
  D -->|no| T
  D -->|yes| F([Final answer]):::accent
```

Supported: `flowchart`/`graph` with `TB TD BT LR RL`, node shapes `[ ] ( ) ([ ]) { } (( ))`, edges `--> --- -.-> ==>` with `-->|label|` captions, single-level `subgraph`, `%%` comments, and semantic classes `:::accent :::olive :::slate :::plum :::ghost :::solid`.

## Status

Built spec-first (SDD) — requirements are fixed and testable before any code:

| Milestone | Artifact | State |
|---|---|---|
| M0 Spec — 10 requirements with acceptance criteria | [`specs/001-renderer/spec.md`](specs/001-renderer/spec.md) | done |
| M1 UI design — tokens, themes, high-fidelity prototype | [`design/`](design/) | done |
| M2 Plan — parser, Sugiyama layout, routing, test strategy | `plan.md` | next |
| M3 Tasks — verifiable task breakdown | `tasks.md` | planned |
| M4 Renderer — zero-dependency npm package, TDD + golden tests | `src/` | planned |

## Use as a Qoder plugin

This repo doubles as a **Qoder plugin** (`inkflow` @ v0.1.0): a design-language skill that lets Qoder agents generate flowcharts in inkflow style right now, no renderer required.

```bash
# Package the plugin from the repo root
git archive --format=zip -o inkflow-plugin-0.1.0.zip HEAD -- .qoder-plugin skills design specs README.md
```

Then in Qoder: **Extensions → Import plugin ZIP**. Once enabled, just ask:

> 「画个流程图：用户登录 → 身份校验 → 签发令牌 → 返回首页，失败走重试分支」

- Manifest: [`.qoder-plugin/plugin.json`](.qoder-plugin/plugin.json)
- Skill: [`skills/inkflow-flowcharts/`](skills/inkflow-flowcharts/SKILL.md) with the full [visual-language spec](skills/inkflow-flowcharts/references/visual-language.md)

## Repository layout

```text
inkflow/
├── .qoder-plugin/        Qoder plugin manifest
├── skills/               inkflow-flowcharts skill (design-language generator)
├── design/               M1 study: prototype.html + tokens.css
├── specs/                SDD specification (M0)
├── assets/               README artwork (self-contained SVG)
└── .github/              Pages workflow — deploys the live preview
```

## Preview locally

No build step: open [`design/prototype.html`](design/prototype.html) in a browser. Toggle Paper / Night top-right; hover nodes for adjacency highlight. Or visit the [live preview](https://endlessyoung.github.io/inkflow/).

## Contributing

Early stage — design feedback is as welcome as code. Open an issue with a screenshot and what feels off. Please keep the visual principles above intact: the point of inkflow is that it stays restrained.

## License

[MIT](LICENSE). Aesthetic references: Anthropic's and Apple's published design work. Typefaces via Google Fonts (SIL Open Font License).

---

<div align="center" id="简体中文">

<h2>简体中文</h2>

</div>

<p align="center"><strong>把流程图，写成一页印刷品。</strong><br/>
从一行行 flowchart 代码出发，产出出版级 SVG —— 暖纸底色、发丝精度、克制的语义色与编排过的动效。</p>

## 为什么做 inkflow

流程图是工程师最不愿意多看一眼的产物：Mermaid 默认主题、千篇一律的绘图框、像面条一样缠在一起的连线。inkflow 的出发点只有一句 ——

> **默认输出就应该能直接放进作品集。**

把朴素流程图代码交给它，得到印刷级 SVG：暖纸色而非纯白、低饱和印刷安全色、发丝描边、正交圆角路由、克制的入场编排。视觉语言取自 Anthropic 的编辑排版与 Apple 的精密感：每张图只保留一条强调路径，动画只出现在帮助理解的地方。

<p align="center">
  <img src="assets/example-agent-loop-light.svg" width="46%" alt="Agent 循环流程图 — paper 主题" />
  <img src="assets/example-agent-loop-night.svg" width="46%" alt="Agent 循环流程图 — night 主题" />
</p>
<p align="center"><em>图 01 — Agent 循环 · TB · 回边 · paper（左）/ night（右）</em></p>

## 设计语言

- **Paper / Night 双主题** —— 暖纸 `#F2EFE7` 与暖墨 `#121211`，所有颜色均为 token，切换主题只换变量、不重绘。
- **字体三轨** —— Source Serif 4 用于展示，Inter 用于节点标签，JetBrains Mono 用于 tag 与边标签，在技术图里做出编辑排版的层级。
- **发丝精度** —— 1.25px 描边、8px 线画小箭头、10px 节点圆角，正交路由每个转角 8px 圆角。
- **克制** —— 每张图一条陶土色强调路径；语义色（橄榄 / 石板蓝 / 梅紫）低饱和、印刷安全，单图至多两种。
- **动效** —— 节点 700ms 错峰入场、边线 650ms 描画，曲线为 `cubic-bezier(.16, 1, .3, 1)`；悬停节点时高亮邻接、其余降至 22%。`prefers-reduced-motion` 与打印场景全部禁用。

标准 token 见 [`design/tokens.css`](design/tokens.css)；完整交互研究见 [`design/prototype.html`](design/prototype.html)（[在线预览](https://endlessyoung.github.io/inkflow/)）。

## 输入语法

兼容 Mermaid flowchart 子集（渲染器本体属于 M4 里程碑；上图为它需要逐像素复刻的手工目标稿）：

```mermaid
flowchart TB
  %% Agent loop
  P([Prompt]) --> T[Reason]:::slate
  T --> A[Call tool] --> O[Observe]
  O --> D{Done?}
  D -->|no| T
  D -->|yes| F([Final answer]):::accent
```

支持：`flowchart`/`graph` 与 `TB TD BT LR RL` 五方向、节点形状 `[ ] ( ) ([ ]) { } (( ))`、边 `--> --- -.-> ==>` 及 `-->|label|` 标签、单层 `subgraph`、`%%` 注释、语义类 `:::accent :::olive :::slate :::plum :::ghost :::solid`。

## 项目状态

规格先行（SDD）：需求在写任何代码之前先固定为可验收条目。

| 里程碑 | 产物 | 状态 |
|---|---|---|
| M0 规格 —— 10 条需求，全部带验收标准 | [`specs/001-renderer/spec.md`](specs/001-renderer/spec.md) | 已完成 |
| M1 UI 设计 —— token、双主题、高保真原型 | [`design/`](design/) | 已完成 |
| M2 技术方案 —— 解析器、Sugiyama 布局、路由、测试策略 | `plan.md` | 下一步 |
| M3 任务拆分 —— 可逐项验收的任务清单 | `tasks.md` | 计划中 |
| M4 渲染器 —— 零依赖 npm 包，TDD + golden 测试 | `src/` | 计划中 |

## 作为 Qoder 插件使用

本仓库同时是一个 **Qoder 插件**（`inkflow` @ v0.1.0）：一个设计语言 Skill，安装后 Qoder 智能体无需渲染器即可按 inkflow 规范出图。

```bash
# 在仓库根目录打包插件
git archive --format=zip -o inkflow-plugin-0.1.0.zip HEAD -- .qoder-plugin skills design specs README.md
```

然后在 Qoder：**扩展（Extensions）→ 导入插件 ZIP**。启用后直接说：

> 「画个流程图：用户登录 → 身份校验 → 签发令牌 → 返回首页，失败走重试分支」

- 清单：[`.qoder-plugin/plugin.json`](.qoder-plugin/plugin.json)
- Skill：[`skills/inkflow-flowcharts/`](skills/inkflow-flowcharts/SKILL.md)，含完整[视觉语言规范](skills/inkflow-flowcharts/references/visual-language.md)

## 仓库结构

```text
inkflow/
├── .qoder-plugin/        Qoder 插件清单
├── skills/               inkflow-flowcharts skill（设计语言生成器）
├── design/               M1 研究：prototype.html + tokens.css
├── specs/                SDD 规格书（M0）
├── assets/               README 图像资产（自包含 SVG）
└── .github/              Pages 工作流 —— 部署在线预览
```

## 本地预览

无构建步骤：直接用浏览器打开 [`design/prototype.html`](design/prototype.html)，右上角切换 Paper / Night，悬停节点查看邻接高亮；或访问[在线预览](https://endlessyoung.github.io/inkflow/)。

## 参与贡献

项目处于早期 —— 设计反馈与代码同样欢迎。提 issue 时附带截图并说明哪里不对劲。请保持上述视觉原则不变：inkflow 的意义就在于「克制」。

## 许可证

[MIT](LICENSE)。审美参考：Anthropic 与 Apple 公开的设计作品；字体经 Google Fonts 分发（SIL Open Font License）。
