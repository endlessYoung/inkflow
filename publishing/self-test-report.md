# inkflow 插件自测报告

- 插件：inkflow（displayName: Inkflow Flowcharts）v0.1.0
- 提交包：`inkflow-plugin-0.1.0.zip`（24 KB）
- 测试环境：Qoder Desktop（Qoder CN 0.6.2），Windows 10.0.26300 x64
- 测试日期：2026-12-07
- 测试人：endlessYoung

## 结论

结构、清单、安装、Skill 发现四项全部通过；功能触发与视觉产出已做抽样验证，无阻塞问题。无 MCP server、无账号或密钥依赖。

## 测试项与结果

| # | 测试项 | 方法 | 结果 |
| --- | --- | --- | --- |
| 1 | ZIP 结构 | 解包检查：顶层直接包含 `.qoder-plugin/plugin.json`，无外层包裹目录；共 12 个文件；无 `.env`、凭据、缓存与系统文件 | 通过 |
| 2 | 清单解析 | `plugin.json` 为合法 JSON；`name=inkflow`、`version=0.1.0`、`author.name=endlessYoung`；声明的组件目录（`skills/`）均存在 | 通过 |
| 3 | 包体规格 | 24 KB（限 20 MB）；组件仅 Skill + 静态设计资产，无二进制可执行文件 | 通过 |
| 4 | 本地安装 | 以 `inkflow@local` 安装：解压至本地插件缓存目录，注册 `installed_plugins_v2.json`，并在 `settings.json` 的 `enabledPlugins` 中启用 | 通过 |
| 5 | Skill 发现 | 重启后插件加载成功，会话可用 Skill 列表中出现 `inkflow:inkflow-flowcharts`，frontmatter `name` 与目录名一致 | 通过 |
| 6 | 触发规则 | Skill description 覆盖「流程图 / 流程图表 / Mermaid flowchart 渲染 / 架构流水线图 / 状态机 / 决策分支」等意图；描述具体、无歧义 | 通过（规则审查） |
| 7 | 功能抽样 | 按 Skill 规范产出的示例流程图（Agent 循环，TB 方向 + 回边 + 决策分支）在 Paper / Night 两主题下渲染正确：节点、正交圆角路由、边标签、语义色均符合视觉规范 | 通过 |
| 8 | 视觉规范完备性 | `references/visual-language.md` 含 token、字体三轨、描边规格、路由规则、动效参数与禁用条件（`prefers-reduced-motion`、打印） | 通过 |
| 9 | 安全性 | 插件不声明 MCP server；无网络请求逻辑（生成的 HTML 仅引用 Google Fonts CDN，离线自动回退系统字体）；不含任何凭据、令牌或本机路径 | 通过 |
| 10 | 兼容性 | 在 Qoder Desktop 安装并启用验证；Qoder CLI 未测试 | 部分（见下） |

## 附件核验

| 交付物 | 规格 | 核验 |
| --- | --- | --- |
| 插件图标 `inkflow-icon-1024.png` | PNG 1024×1024，48.8 KB | 符合（≤1 MB） |
| 展示图 1 `showcase-01-paper-1920x1080.png` | 1920×1080，110 KB | 符合（16:9，≤1 MB） |
| 展示图 2 `showcase-02-night-1920x1080.png` | 1920×1080，109 KB | 符合（16:9，≤1 MB） |

## 遗留说明

1. Qoder CLI 环境安装未测试，功能基于与 Desktop 相同的插件机制。
2. 平台侧 ZIP 解析与沙箱加载以审核环境为准。
3. 首次在全新环境会话内手动触发（输入示例提示词）建议审核时一并复核。
