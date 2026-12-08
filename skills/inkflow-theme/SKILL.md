---
name: inkflow-theme
description: 为 inkflow 图表定制品牌主题。当用户要求"用我们的品牌色出一套主题""定制 inkflow 配色/字体""把流程图换成公司 VI""浅色深色版一起给"时使用。从品牌输入推导完整 token 集（亮/暗双版），校验对比度，输出 tokens.css 与预览图。
---

# inkflow 主题定制

## 目标产出

用户给出品牌输入后，产出完整的一套 inkflow token（paper 亮版 + night 暗版），可直接替换 `../inkflow-flowcharts/references/visual-language.md` §2 的 token 块使用；附一个迷你流程图预览页验证实际观感。

## 工作流程

1. **收集输入**：主色 / 强调色（hex）、中性色的冷暖倾向、字体偏好（缺省沿用 Source Serif 4 / Inter / JetBrains Mono）、是否需要暗版（默认需要）。
2. **推导 token**：严格按 `references/token-derivation.md` 的规则把输入展开为全部 `--ik-*` 值。
3. **对比度校验**：label 对节点底 ≥ 4.5:1；tag 与边标签 ≥ 3:1；inverse 文字对实底节点 ≥ 4.5:1。不合格项自动调整明度并记录调整前后值。
4. **产出**：
   - `tokens.css`：`:root`（亮版）与 `[data-theme="night"]`（暗版）两个 token 块，命名与结构与规范完全一致。
   - `preview.html`：沿用 visual-language.md §11 页面骨架，放一张最小图（PROMPT → Reason → Done? → Final answer）验证效果。
5. **自检**：强调路径唯一、语义 tint 透明度正确、hairline 层次、点阵底纹，以及 §13 其余各项。

## 硬性规则

- token 命名与结构不得改动（`--ik-*`），只换值；使用方无需感知主题内部变化。
- 每主题仍只有一个强调色（clay 位）；语义三色（olive / slate / plum 位）可整体换色相，但必须保持低饱和、印刷安全。
- 禁止渐变、发光、霓虹描边、糖果色；明暗层次靠明度阶梯与 hairline，不靠阴影。
- 对比度不达标必须修正，不允许"差不多就行"。

## 参考

- 推导规则、阈值与示例：[references/token-derivation.md](references/token-derivation.md)
- 输出格式基线（token 表、字体轨、页面骨架）：[../inkflow-flowcharts/references/visual-language.md](../inkflow-flowcharts/references/visual-language.md) §2、§3、§11

## 交付

- 默认输出 `<cwd>/inkflow-theme/tokens.css` 与 `<cwd>/inkflow-theme/preview.html`。
- 回复给出：推导要点三条以内、对比度报告简表（检查项 / 比率 / 是否调整）、与默认主题的差异一句话。
