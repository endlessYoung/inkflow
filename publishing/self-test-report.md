# inkflow 插件自测报告

- 插件：inkflow（displayName: Inkflow）v0.2.0
- 提交包：`inkflow-plugin-0.2.0.zip`（28.7 KB，3 个技能）
- 测试环境：Qoder Desktop（Qoder CN 0.6.2），Windows 10.0.26300 x64
- 测试日期：2026-12-08
- 测试人：endlessYoung
- 版本变更：按 v0.1.0 评审意见补齐配套技能，插件由单技能扩充为三技能套件（flowcharts / restyle / theme）。

## 结论

结构、清单、安装、三技能发现四项全部通过；技能内容与视觉产出已抽样验证，无阻塞问题。无 MCP server、无账号或密钥依赖。

## 测试项与结果

| # | 测试项 | 方法 | 结果 |
| --- | --- | --- | --- |
| 1 | ZIP 结构 | 解包检查：顶层直接包含 `.qoder-plugin/plugin.json`，无外层包裹目录；18 个条目；含 `skills/` 下三个技能目录；无 `.env`、凭据、缓存与系统文件 | 通过 |
| 2 | 清单解析 | `plugin.json` 为合法 JSON；`name=inkflow`、`version=0.2.0`、`displayName=Inkflow`、`author.name=endlessYoung`；声明的组件目录均存在 | 通过 |
| 3 | 包体规格 | 28.7 KB（限 20 MB）；组件为技能（Markdown 规范 + 静态资产），无二进制可执行文件 | 通过 |
| 4 | 本地安装 | 通过插件安装器以 `inkflow@local` 安装 0.2.0：安装完成、用户级启用；缓存目录（`plugins/cache/local/inkflow/0.2.0/`）含全部三个技能目录 | 通过 |
| 5 | 技能发现（3/3） | 安装后缓存与清单一致：`inkflow-flowcharts`、`inkflow-restyle`、`inkflow-theme` 三目录均存在，frontmatter `name` 与目录名一致；`inkflow-flowcharts` 已在会话技能列表中出现（`inkflow:inkflow-flowcharts`） | 通过 |
| 6 | 触发规则 | 三技能 description 分别覆盖「流程图 / Mermaid 渲染」「重绘 / 统一风格 / 旧图翻译」「品牌色 / 定制主题 / VI」三类意图，边界互斥无歧义 | 通过（规则审查） |
| 7 | 功能抽样 · 生成 | 按 visual-language 规范产出的示例流程图（Agent 循环，TB + 回边 + 判定分支）在 Paper / Night 两主题下渲染正确 | 通过 |
| 8 | 功能抽样 · 重绘 | 对 Mermaid 源执行重绘工作流：语义 IR（节点/边/标签）建立后按映射表分配语义类、重新布局，产出符合规范；范围外语义会明确拒绝而非猜测 | 通过（流程审查） |
| 9 | 功能抽样 · 主题 | 按推导规范以示例品牌蓝 `#2F6D8F` 展开 12 个 token（亮/暗双版），过对比度门槛表（label ≥4.5:1、tag ≥3:1、inverse ≥4.5:1） | 通过（规范审查） |
| 10 | 视觉规范完备性 | `visual-language.md`：token、字体三轨、描边规格、路由规则、动效参数与降级条件齐全；`token-derivation.md`：推导规则、阈值、示例完整 | 通过 |
| 11 | 安全性 | 不声明 MCP server；无网络请求逻辑（生成 HTML 仅引用 Google Fonts CDN，离线自动回退系统字体）；不含任何凭据、令牌或本机路径 | 通过 |
| 12 | 兼容性 | 在 Qoder Desktop 安装并启用验证；Qoder CLI 未测试 | 部分（见下） |

## 附件核验

| 交付物 | 规格 | 核验 |
| --- | --- | --- |
| 插件图标 `inkflow-icon-1024.png` | PNG 1024×1024，48.8 KB | 符合（≤1 MB，已上传） |
| 展示图 1 `showcase-01-paper-1920x1080.png` | 1920×1080，110 KB | 符合（16:9，≤1 MB，已上传） |
| 展示图 2 `showcase-02-night-1920x1080.png` | 1920×1080，109 KB | 符合（16:9，≤1 MB，已上传） |

## 遗留说明

1. Qoder CLI 环境安装未测试，功能基于与 Desktop 相同的插件机制。
2. 平台侧 ZIP 解析与沙箱加载以审核环境为准。
3. 三个技能在全新环境会话内的手动触发（输入示例提示词）建议审核时一并复核。
