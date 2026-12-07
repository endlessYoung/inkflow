# inkflow — Qoder 开放平台发布材料（预填稿）

> 用法：在 https://open.qoder.cn 登录（阿里云 SSO）后，按本文件逐项复制粘贴。
> 发布者名称已按你的要求定为 **endlessYoung**。仅「联系方式」中的手机号与邮箱需要你本人填写。

---

## 一、发布者资料（发布者资料与认证）

| 表单字段 | 预填值 |
| --- | --- |
| 发布者类型 | 个人 |
| 头像 / Logo | `assets/inkflow-icon-512.png`（17.8 KB，PNG，≤100 KB 要求内） |
| 发布者名称 | `endlessYoung` |
| 发布者简介（≤128 字） | 独立开发者与设计工程师。打造有印刷质感的前端作品与开发者工具，inkflow 作者。 |
| 联系方式 · 国家码 | `+86` |
| 联系方式 · 手机号 | **【待你填写】**（7–15 位） |
| 联系方式 · 邮箱 | **【待你填写】** |
| 官网（选填） | `https://endlessyoung.github.io/inkflow/` |
| GitHub（选填） | `https://github.com/endlessYoung/inkflow` |
| 实名认证（选填） | 可选；完成实名后可获得「已认证」标识 |

---

## 二、插件发布（我的扩展 → 开始发布）

| 表单字段 | 预填值 |
| --- | --- |
| 插件 ZIP | `dist/inkflow-plugin-0.1.0.zip`（24 KB，顶层即 `.qoder-plugin/plugin.json`） |
| 展示名称 | `Inkflow Flowcharts`（与 plugin.json 的 displayName 一致；如平台偏好短名可改用 `inkflow`） |
| 分类 | 开发工具（Developer Tools）— 设计 / 图表辅助 |
| 插件图标 | `assets/inkflow-icon-1024.png`（48.8 KB，PNG ≤1 MB 要求内；亦可上传 `assets/inkflow-icon.svg`） |
| 插件简介 | 用 inkflow 设计语言把流程图代码渲染成出版级 SVG：暖纸 / 暖墨双主题、克制的语义色、发丝描边与正交圆角路由，带入场动画与悬浮邻接高亮。 |
| 展示图 1 | `publishing/images/showcase-01-paper-1920x1080.png`（1920×1080，110 KB） |
| 展示图 2 | `publishing/images/showcase-02-night-1920x1080.png`（1920×1080，109 KB） |
| 版本号 | `0.1.0`（与 plugin.json 一致） |
| 自测报告 | `publishing/self-test-report.md`（Markdown，平台支持格式） |
| 审核测试资料 | 不适用 —— 插件不含 MCP server，无需账号、密钥或测试数据 |

---

## 三、详细使用说明（整段粘贴）

````markdown
# inkflow 使用说明

## 前置条件

- Qoder Desktop 或支持插件机制的 Qoder CLI。
- 无外部依赖：不包含 MCP server，无需 API Key、账号或任何环境变量配置。
- 生成的 HTML 通过 Google Fonts 加载 Source Serif 4 / Inter / JetBrains Mono；离线时自动回退到系统字体（Segoe UI / PingFang SC / Microsoft YaHei），布局不破坏。

## 首次配置

1. 安装插件后无需任何配置，Skill `inkflow-flowcharts` 即刻可用。
2. 验证安装：在会话中提及「流程图」或「Mermaid」，插件应自动加载并按其规范出图。

## 示例提示词

- 「画个流程图：用户登录 → 身份校验 → 签发令牌 → 返回首页，失败走重试分支」
- 「帮我把这段 Mermaid flowchart 渲染成 inkflow 风格」
- 「生成一张 agent 循环架构图：Reason → Call tool → Observe → Done? 否的话回到 Reason，是则输出 Final answer，用 night 主题」

## 产出说明

- 产物为自包含 HTML（内联 SVG），浏览器直接打开即可；支持 Paper / Night 双主题切换。
- 节点 700ms 错峰入场、边线 650ms 描画；悬停节点时高亮邻接路径。`prefers-reduced-motion` 与打印场景自动禁用动效。
- 视觉规范完整收录在插件的 `skills/inkflow-flowcharts/references/visual-language.md`。

## 已知限制

- 输入语法为 Mermaid flowchart 子集：支持 `flowchart`/`graph` 与 TB/TD/BT/LR/RL 五方向、节点形状 `[ ] ( ) ([ ]) { } (( ))`、边 `--> --- -.-> ==>` 与 `-->|label|` 标签、单层 subgraph、`:::` 语义类；不支持时序图、类图等其他 Mermaid 图表类型。
- 不提供 drawio / PNG 导出，产物为 SVG 与 HTML。
- 字体经 Google Fonts CDN 加载，离线环境使用系统字体回退。
- 每个应用图标应为 1024×1024 范围内的正方形位图或 SVG，本插件图标已按规范提供。
````

---

## 四、Release Notes（整段粘贴，版本 0.1.0）

````markdown
## 0.1.0 — 首个版本

- 新增 Skill `inkflow-flowcharts`：按 inkflow 设计语言生成出版级流程图（自包含 HTML + 内联 SVG）。
- Paper / Night 双主题：暖纸 `#F2EFE7` 与暖墨 `#121211`，全部颜色基于设计 token。
- 视觉体系：1.25px 发丝描边、正交圆角路由、单条陶土色强调路径、低饱和语义色（olive / slate / plum）。
- 动效：节点错峰入场、边线描画、悬浮邻接高亮；respect `prefers-reduced-motion` 与打印。
- 内置完整视觉语言规范 `references/visual-language.md`，保证跨会话产出风格一致。
- 兼容 Mermaid flowchart 子集输入。
````

---

## 五、上传步骤清单

1. **登录** https://open.qoder.cn （阿里云 SSO）。
2. **发布者资料与认证** —— 按「一」填写；头像上传 `assets/inkflow-icon-512.png`；手机号与邮箱补全。保存。
3. **我的扩展 → 开始发布** —— 上传 `dist/inkflow-plugin-0.1.0.zip`，等待平台解析校验通过。
4. **展示信息** —— 按「二」填写名称、分类、简介、图标与两张展示图。
5. **详细使用说明** —— 粘贴「三」的整段内容。
6. **Release Notes** —— 粘贴「四」的内容，版本 `0.1.0`。
7. **自测报告** —— 上传 `publishing/self-test-report.md`。
8. **审核测试资料** —— 无需填写（无 MCP、无密钥）。
9. 提交审核。

## 六、文件清单

| 用途 | 文件 | 规格 |
| --- | --- | --- |
| 插件包 | `dist/inkflow-plugin-0.1.0.zip` | 24 KB；顶层 `.qoder-plugin/plugin.json`；12 个文件；≤20 MB ✓ |
| 发布者头像 | `assets/inkflow-icon-512.png` | 512×512 PNG，17.8 KB，≤100 KB ✓ |
| 插件图标 | `assets/inkflow-icon-1024.png` | 1024×1024 PNG，48.8 KB，≤1 MB ✓ |
| 插件图标（矢量备选） | `assets/inkflow-icon.svg` | SVG，1.5 KB ✓ |
| 展示图 1 | `publishing/images/showcase-01-paper-1920x1080.png` | 1920×1080，110 KB ✓ |
| 展示图 2 | `publishing/images/showcase-02-night-1920x1080.png` | 1920×1080，109 KB ✓ |
| 自测报告 | `publishing/self-test-report.md` | Markdown，平台支持格式 ✓ |

## 七、待你本人完成的项

- [ ] 手机号（国家码 +86）与邮箱
- [ ] （可选）实名认证
- [ ] 登录后按「五」提交；如需我代填表单，登录后告诉我即可
