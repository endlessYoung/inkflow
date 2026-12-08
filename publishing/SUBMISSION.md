# inkflow — Qoder 开放平台发布材料（预填稿 · v0.2.0 重交版）

> 背景：v0.1.0 评审意见 —— 单技能不能按插件上架，需补齐配套技能后重新提交。
> 本版已将插件扩充为**三技能套件**（flowcharts / restyle / theme），以 v0.2.0 重新提交。
> 仅在「需要修改」的提交记录上更新资料后提交，无需新建扩展。

---

## 一、发布者资料（已保存，无需重复填写）

| 字段 | 值 |
| --- | --- |
| 发布者类型 | 个人 |
| 头像 / Logo | `assets/inkflow-icon-512.png`（已上传） |
| 发布者名称 | `endlessYoung` |
| 发布者简介 | 独立开发者与设计工程师。打造有印刷质感的前端作品与开发者工具，inkflow 作者。 |
| 国家码 / 电话 / 邮箱 | +86 / 已填 / 已填 |

---

## 二、插件提交更新（需要修改 → 更新版本）

| 表单字段 | 新值（相对 v0.1.0 的变化） |
| --- | --- |
| 插件 ZIP | `dist/inkflow-plugin-0.2.0.zip`（28.7 KB，18 个条目，**含 3 个技能**） |
| 展示名称 | `Inkflow`（原 `Inkflow Flowcharts`；现在是套件而非单图表技能，更新品牌名） |
| 分类 | 代码开发（不变） |
| 插件图标 | 沿用已上传的 inkflow 图标（无需更换） |
| 插件简介 | 把流程图写成一页印刷品：inkflow 设计语言多技能套件——生成、重绘与品牌主题化出版级流程图，暖纸/暖墨双主题、发丝描边、克制动效。 |
| 展示图 | 沿用已上传的两张（paper / night，2/6） |
| 版本号 | `0.2.0`（plugin.json 已同步） |
| 自测报告 | `publishing/self-test-report.md`（已更新为三技能版，重新上传） |
| 审核测试资料 | 不适用 —— 不含 MCP server，无需账号、密钥或测试数据 |

### 相对 v0.1.0 的技能构成

| 技能 | 职责 |
| --- | --- |
| `inkflow-flowcharts` | 生成：从 Mermaid 子集或文字描述产出出版级流程图（原 v0.1.0 能力） |
| `inkflow-restyle` | 重绘：把已有图表（Mermaid、drawio/XML、截图、大纲）转换为 inkflow 风格，语义零增删 |
| `inkflow-theme` | 主题：从品牌色推导整套亮/暗双版 token，附对比度校验与预览 |

---

## 三、详细使用说明（整段粘贴）

````markdown
# inkflow 使用说明

## 前置条件

- Qoder Desktop 或支持插件机制的 Qoder CLI。
- 无外部依赖：不包含 MCP server，无需 API Key、账号或任何环境变量配置。
- 生成的 HTML 通过 Google Fonts 加载 Source Serif 4 / Inter / JetBrains Mono；离线时自动回退到系统字体（Segoe UI / PingFang SC / Microsoft YaHei），布局不破坏。

## 首次配置

1. 安装插件后无需任何配置，三个技能即刻可用：
   - `inkflow-flowcharts` —— 生成流程图
   - `inkflow-restyle` —— 重绘已有图表为 inkflow 风格
   - `inkflow-theme` —— 定制品牌主题
2. 验证安装：在会话中提及「流程图」「Mermaid」「重绘这张图」或「品牌主题」，对应技能应自动加载并按规范工作。

## 示例提示词

- 生成：「画个流程图：用户登录 → 身份校验 → 签发令牌 → 返回首页，失败走重试分支」
- 生成：「帮我把这段 Mermaid flowchart 渲染成 inkflow 风格」
- 重绘：「把这张旧流程图（附截图/代码）重绘成 inkflow 风格，结构别改」
- 主题：「用我们品牌色 #2F6D8F 出一套 inkflow 主题，亮色暗色都要」

## 产出说明

- 流程图与重绘产出均为自包含 HTML（内联 SVG），浏览器直接打开；支持 Paper / Night 双主题切换。
- 主题技能产出 `tokens.css`（亮/暗双 token 块）+ `preview.html` 预览页。
- 节点 700ms 错峰入场、边线 650ms 描画；悬停节点高亮邻接路径。`prefers-reduced-motion` 与打印场景自动禁用动效。
- 视觉规范收录在 `skills/inkflow-flowcharts/references/visual-language.md`；主题推导规则在 `skills/inkflow-theme/references/token-derivation.md`。

## 已知限制

- 生成与重绘的输入语法为 Mermaid flowchart 子集：支持 `flowchart`/`graph` 与 TB/TD/BT/LR/RL 五方向、节点形状 `[ ] ( ) ([ ]) { } (( ))`、边 `--> --- -.-> ==>` 与 `-->|label|` 标签、单层 subgraph、`:::` 语义类；不支持时序图、类图等其他 Mermaid 图表类型（重绘技能会明确提示而非猜测）。
- 截图 / 图片源重绘时，需先经语义清单确认，不会跳过确认直接出图。
- 不提供 drawio / PNG 导出，产物为 SVG 与 HTML。
- 字体经 Google Fonts CDN 加载，离线环境使用系统字体回退。
````

---

## 四、Release Notes（整段粘贴，版本 0.2.0）

````markdown
## 0.2.0 — 三技能套件

- 新增 `inkflow-restyle`：把已有图表（Mermaid、drawio/XML、截图、文字大纲）重绘为 inkflow 设计语言，语义零增删、旧视觉全部弃用。
- 新增 `inkflow-theme`：从品牌色推导完整主题 token（paper/night 双版），内置对比度校验与推导规范，输出 tokens.css 与预览页。
- `inkflow-flowcharts` 维持原有生成能力，三个技能共享同一套 visual-language 规范，跨技能产出风格一致。
- 插件展示名称更新为 `Inkflow`，反映套件定位。
````

---

## 五、更新与提交步骤

1. 打开 https://open.qoder.cn/extensions → 我的扩展 →「需要修改」中找到 Inkflow Flowcharts。
2. 进入编辑：重新上传 `dist/inkflow-plugin-0.2.0.zip`，等待解析。
3. 展示信息：名称改 `Inkflow`，简介替换为上文新简介；分类与图标、展示图保持不变。
4. 自测：重新上传 `publishing/self-test-report.md`。
5. 核对页勾选确认 → 提交审核。

## 六、文件清单

| 用途 | 文件 | 规格 |
| --- | --- | --- |
| 插件包 | `dist/inkflow-plugin-0.2.0.zip` | 28.7 KB；18 个条目；3 个技能；顶层 `.qoder-plugin/plugin.json` ✓ |
| 自测报告 | `publishing/self-test-report.md` | 已更新为 0.2.0 三技能版 |
| 图标 / 展示图 | 已上传，无需更换 | — |

## 七、待你本人完成的项

- [ ] 在控制台更新提交并最终点击「提交审核」
- [ ] 如需我代操作，打开浏览器后说一声即可
