# GitHub 风格的 MarkDown 提示
通常所说的“公共的 Markdown”，一般指 CommonMark（目前最权威的通用标准规范）或早期的原始 Markdown（2004 年由 John Gruber 发布）。而 GitHub 风格的 Markdown（GFM，GitHub Flavored Markdown）则是 GitHub 在通用标准的基础上，为了满足软件开发和协作需求而扩展出的方言。

两者的核心关系是：GFM 是 CommonMark 的严格超集（Strict Superset）。也就是说，所有符合 CommonMark 规范的文档在 GitHub 上都能完全一致地渲染[3]，但 GFM 额外增加了许多通用标准里没有的功能。

## 表格（Tables）
- 公共标准（CommonMark）：不支持表格。如果你在纯 CommonMark 解析器里写表格，会直接显示成一堆带 `|` 符号的普通文本。
- GFM：支持使用 `|` 和 `-` 绘制表格，并支持通过冒号设置左/中/右对齐。

## 任务列表 / 复选框（Task Lists）
GFM：支持 `- [ ]` 未完成 和 `- [x]` 已完成 的语法。在 GitHub 的 Issue 和 PR 中，渲染出来的复选框甚至可以直接用鼠标点击切换状态。

## 删除线（Strikethrough）
GFM：支持用双波浪线`(~~)` ~~文字~~ 表示删除线。CommonMark 原生不包含删除线。

## 扩展自动链接（Extended Autolinks）
- 公共标准：需要写成 [链接](https://...) 或 <https://...> 才能变成可点击的链接。
- GFM：直接敲入裸网址（如 https://example.com、www.example.com）或邮箱地址，会自动识别并转换为超链接。

## 危险 HTML 标签过滤（Disallowed Raw HTML）
- 公共标准：允许原生嵌入任何 HTML 代码并直接输出。
- GFM：出于网页安全（防 XSS 攻击）的考虑，虽然允许部分安全 HTML（如 \<details\> 折叠面板），但会过滤禁用 \<script\>、\<style\>、\<iframe\>、\<textarea\> 等潜在危险标签。

## GitHub 平台特有的增强语法（超出 GFM 核心规范）
了上面那 5 个写入了 GFM 正式规范的扩展之外，GitHub 网站本身（README、Issues、PR 等场景）还陆续集成了一批非常实用的专有渲染特性。

- **提示框 / 警告块（Alerts / Callouts）**：支持在引用块中用特定标签渲染出带颜色和图标的高亮提示框，共有 5 种类型:
```bash
> [!NOTE]
> [!TIP]
> [!IMPORTANT]
> [!WARNING]
> [!CAUTION]
```
- **数学公式（Math）**：原生支持 LaTeX 数学公式渲染，使用 \$...\$ 表示行内公式，\$\$...\$\$ 表示块级公式。
- **图表与地图渲染（Diagrams）**：支持在围栏代码块中直接渲染流程图、时序图等，例如 \```mermaid、\```geojson、```topojson 以及 3D 模型（stl）。
- **脚注（Footnotes）**：支持 [^1] 和 [^1]: 注释内容 语法，并在页面底部自动汇总脚注（Wiki 页面除外）
- **支持 Emoji 表情简写（如 \:rocket\:）**