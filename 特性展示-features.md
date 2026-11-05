> 📅 本文对应版本：**Cherry Markdown v0.11.12**（2026-10-30 更新）
>
> 👉 想直接看效果？所有特性都可在 [全部功能在线 Demo](https://tencent.github.io/cherry-markdown/examples/index.html) 中体验。

# 中文版

Cherry Markdown 的特性大致可以分为七类：

- 📝 [语法特性](#语法特性) — 扩展语法
- 🎨 [编辑体验](#编辑体验) — 编辑器交互与效率
- 🖼️ [所见即所得](#所见即所得) — 预览区直接编辑
- 📊 [图表与可视化](#图表与可视化) — Mermaid / Echarts / PlantUML
- 🤖 [AI 流式场景](#ai-流式场景) — Stream 包与流式渲染
- 🎭 [主题与定制](#主题与定制)
- ⚡ [性能特性](#性能特性)

---

## 语法特性

> 支持了所有常用的、通用的 Markdown 语法；此外还支持了一批扩展语法，详细语法规则见 [自定义语法](自定义语法)。

### 📐 图片尺寸、阴影、边框、圆角、对齐

#### 语法

`![img #宽度#高度#对齐方式][图片URL或引用]`

> `宽度`、`高度`支持：绝对像素值（如 `200px`）、相对外层容器百分比（如 `50%`）；
> `对齐方式`候选值：左对齐（缺省）、右对齐（`right`）、居中（`center`）、悬浮左右对齐（`float-left` / `float-right`）。

<img width="80%" src="https://github.com/user-attachments/assets/5adc93d8-fb81-4da5-88ba-0e5f72d676b3" />


---

### 💡 信息面板、手风琴

<img width="80%" src="https://github.com/user-attachments/assets/8184d6db-33ba-4903-97a8-9d9b7b564264" />
<img width="80%" src="https://github.com/user-attachments/assets/57d30826-afb4-4c6e-9457-bd98d43bd13b" />
<img width="80%" src="https://github.com/user-attachments/assets/f886b862-43ea-4966-b583-26000de889de" />

---

### 🎨 字体颜色、字体大小、对齐方式

<img width="80%" src="https://github.com/user-attachments/assets/30199013-e925-42d1-8158-78c2a63326e8" />


---

### ⏱️ 时间线语法 `v0.11.7+`

通过简单的语法快速生成竖向时间线，适合写变更日志、项目里程碑等场景。
<img width="80%" src="https://github.com/user-attachments/assets/4a6e6f50-6d47-44be-99be-76690ee4b51d" />


---

### 📑 选项卡 / Tabs 语法 `v0.11.7+`

一段 Markdown 里展示多个 Tab 页，适合"同一个操作在不同环境下的做法"类文档。
<img width="80%" src="https://github.com/user-attachments/assets/d0fa351f-e10d-4c96-ac1b-cad30fd60a5b" />


---

### 📰 多列布局（两列、三列、无限列）`v0.11.4` / `v0.11.7+`

- `v0.11.4` 新增两列、三列布局；
- `v0.11.7` 起支持**无限列**和**对齐方式**配置。

典型场景：横向对比表、杂志化排版。
<img width="80%" src="https://github.com/user-attachments/assets/ae42682a-981e-4fea-ad69-4d5c68caa8d0" />


---

### 📂 `<details>` 折叠语法 `v0.11.11+`

直接使用原生 `<details>` 标签创建可折叠内容块（close #1902），长文档摘要/FAQ 页首选。👉 [在线 Demo](https://tencent.github.io/cherry-markdown/examples/index.html)

---

### 🔣 LaTeX 风格公式 `v0.11.11+`

除原有的 `$...$` 与 `$$...$$` 外，新增支持：

- 行内公式：`\(...\)`
- 块级公式：`\[...\]`

并通过 `engine.syntax.inlineMath.TeXDelimiter` / `engine.syntax.mathBlock.TeXDelimiter` 控制是否开启（默认开启，close #775）。公式可延时加载 MathJax（`v0.11.3+`）。

---

### 🔡 Ruby（拼音/注音）

常见于教学场景，给汉字标注拼音。详见。
<img width="80%" src="https://github.com/user-attachments/assets/98bd2313-19d0-4721-a10d-b2dcbd5658f4" />


---

### 📊 根据表格内容生成图表

表格后接代码块即可生成柱状图、折线图、饼图等。
<img width="80%" src="https://github.com/user-attachments/assets/5b0d03b5-e97a-4f8a-b7c8-5b03ea84ee6f" />


---

### 🧩 其它扩展语法

- 连续空格语法（`v0.10.1`）
- 上下标、下划线、删除线
- 目录自动生成（根据 h1~h6）
- `autolink` 支持通过 `breakChars` 配置中断字符（`v0.11.9`）
- Front Matter（已严格识别分隔符，不会误吞表格内容，`v0.11.11`）

---

## 编辑体验

### 🔍 内置搜索/替换面板 `v0.11.4+`

通过工具栏 `search` 按钮启用，支持：

- **Ctrl+F** 查找
- **Ctrl+H** 替换
- 选中所有匹配项（一键进入多光标编辑模式）
- 中英文多语言文案

<img width="80%" src="https://github.com/user-attachments/assets/7f8f33b6-07a8-4cf8-8012-e0756208696f" />


---

### ✍️ 多光标编辑

想要批量修改？多光标编辑可以快速搞定。配合 `v0.11.4` 新增的"选中所有匹配项"按钮，体验更顺畅。
<img width="80%" src="https://github.com/user-attachments/assets/563890af-9f03-47a1-9057-5a2c0f182f26" />


---

### 💡 输入联想 `v0.10.1+`

- 支持自定义候选项
- 支持行内公式、块级公式联想
- 典型场景：输入 `/` 弹出命令菜单、输入 `@` 弹出成员列表

---

### ⌨️ 快捷键体系

- 支持配置快捷键（[配置快捷键](配置快捷键)）
- **Sublime 风格快捷键**（`v0.11.0+`）：在上方插入空行、选中括号内容、选中所有相同文本、多光标操作等，Windows 与 Mac 均已绑定
- 支持 **Vim 模式**（`v0.11.0+` 已改为懒加载，不开启时不增加体积）

<img width="300px" src="https://github.com/user-attachments/assets/76185f14-11e8-4734-95e0-23005adabb43" />
<img width="300px" src="https://github.com/user-attachments/assets/cba586f9-9934-4514-bf70-5d56fdf60c01" />

---

### 📝 经典换行 / 常规换行

团队对 Markdown 源码有最大宽度限制？一键切回经典换行（两个及以上连续换行才算一个换行）。

![br](https://raw.githubusercontent.com/Tencent/cherry-markdown/main/examples/images/feature_br.gif)

---

### 📋 复制粘贴能力

- **复制**（`v0.10.1` 重构）：同时输出 `text/html`（带样式富文本）和 `text/plain`（原始 Markdown）。粘贴到微信公众号、Word、飞书文档等场景保留格式；粘贴到纯文本编辑器时拿到源码。
- **粘贴 HTML**：首次粘贴 HTML 内容时默认转换为 Markdown 语法（`v0.11.0` 修复了提示文案），可一键切回纯文本模式
- **异步粘贴回调**：`onPaste` 支持异步回调（`v0.11.0+`）
- **从 VS Code 复制粘贴**：光标位置已修复（`v0.11.4`）

![1](https://github.com/Tencent/cherry-markdown/assets/998441/3cc8c7ea-4d34-4dc9-a744-7f77999d349f)

#### 使用场景

- Markdown 初学者快速熟悉 MD 语法
- 为调用方提供历史富文本数据迁移到 Markdown 的能力

---

### 📎 拖拽插入文件 `v0.11.5+`

支持直接把文件拖进编辑器完成插入；可同时拖拽多个文件。

---

### 🚫 禁用编辑器 `v0.11.7+`

新增 `setDisable()` 方法，便于只读态/加载态等场景。
<img width="80%" src="https://github.com/user-attachments/assets/4d08f7d4-a010-4df9-8299-daff0c9fc5dd" />


---

### 🗑️ 清空撤销历史 `v0.11.11+`

新增 `clearUndoRedo()` 接口，客户端切换文件时可清空撤销栈。

---

## 所见即所得

### 🖼️ 图片所见即所得

预览区直接拖拽调整图片尺寸、设置对齐方式。
👉 [图片 Demo](https://tencent.github.io/cherry-markdown/examples/img.html)

---

### 📊 表格所见即所得（`v0.10.1` 重构）

- 新增菜单气泡
- 支持边界插入行/列
- 列宽拖拽
- 多主题样式
- 支持 HTML 原生 `<table>` 标签
- 支持引用式表格编辑

<img width="80%" src="https://github.com/user-attachments/assets/ee368346-afdd-4fa4-a962-e526cb01cf4d" />

---

### 🖌️ draw.io 画图

预览区直接编辑 draw.io 图表。👉 [全部功能 Demo](https://tencent.github.io/cherry-markdown/examples/index.html) 里有可运行示例。

![drawio编辑](https://github.com/Tencent/cherry-markdown/assets/998441/e28377a0-e772-47f4-9f39-0bf806a6786e)

---

## 图表与可视化

### 📈 Mermaid

- **可选依赖**：Cherry v0.11.0+ 使用 `mermaid@^11.14.0` 作为 `optionalDependencies`；**完整版** `cherry-markdown(.esm).js` 把 mermaid 打进 bundle 开箱即用；**引擎版** `engine(.esm).js` 不打进 bundle 但运行时必须外部提供 mermaid；**core / engine.core / stream** 既不打进 bundle 也不强依赖，可按需加载（详见 [构建产物介绍](构建产物介绍)）
- **动态安装**（`v0.11.4+`）：通过配置 `src` 字段，Cherry 可自动按需加载 mermaid
- **源码/预览切换工具栏**（`v0.11.0+`）：鼠标悬停时出现工具栏，可在图表和源码间快速切换，支持多主题
- **图表尺寸拖拽调整与对齐**（`v0.11.0+`）：支持左对齐、居中、右对齐、左浮动、右浮动
- **延时加载 MathJax**（`v0.11.3+`）

👉 [Mermaid Demo](https://tencent.github.io/cherry-markdown/examples/mermaid.html)

---

### 📉 Echarts 代码块 `v0.11.0+`

直接写 Echarts 代码块即可渲染图表（新增 `echarts` 代码块插件）；注入实例时也会从调用方注入的实例读取和注册地图（`v0.11.12` 修复）。
`v0.10.1` 还新增了散点图、桑基图、地图等图表类型。

---

### 📐 PlantUML `v0.11.11+`

支持新旧两种 PlantUML 编码方式，可通过配置项切换。

---

### 📤 导出

支持导出 PDF、图片（PNG，`v0.11.0` 由 JPEG 改为 PNG）、Markdown、HTML。导出 HTML 后在 Safari/IE 中打开乱码问题已修复（`v0.11.4`）。

![导出](https://raw.githubusercontent.com/Tencent/cherry-markdown/main/examples/images/feature_export.png)

---

## AI 流式场景

> Cherry 提供了专门为 AI chat / 流式文本输出场景设计的 **Stream 包**，详见 [构建产物介绍](构建产物介绍)。

### 🤖 Stream 构建产物 `v0.11.0+`

- 只包含 **Engine + Previewer**，不含 Editor / Toolbar
- 不内置 mermaid 等大型依赖，体积最小
- 适用于 AI 对话气泡、纯文档预览

👉 [AI chat Demo](https://tencent.github.io/cherry-markdown/examples/ai_chat.html)

---

### 🔄 流式输出自动闭合语法 `v0.10.3+` / `v0.11.0+`

AI 边输出边渲染时，加粗、斜体、代码块、公式、链接、图片、标题、表格等未闭合语法会**自动补齐**，避免样式反复跳变。

---

### 🎯 虚拟光标 `v0.11.5+` / `v0.11.11+`

- 流式输出时追加"输入光标"效果
- 提供 `clearFlowSessionCursor()` 清理虚拟光标
- 打字机模式与双向同步滚动已稳定（`v0.11.11`）

---

### ⚠️ 关闭下划线语法

Stream 包默认关闭下划线语法（`v0.11.7+`），避免与 AI 输出中的 `_text_` 冲突。

---

## 主题与定制

Cherry 内置多种主题，可通过工具栏切换或配置默认主题。详见 [配置主题](配置主题)。

- **沉稳**主题（`v0.10.1` 新增）
- **淡雅**主题（`v0.11.1` 重写）
- **清幽**主题（`v0.11.1` 样式优化）
- **默认**主题
- **暗黑**主题（`v0.11.0` 修复 TOC 收起失效）
- **深海**主题

同时支持代码块独立主题切换。

---

## 性能特性

### ⚡ 局部渲染

Cherry Markdown 会判断用户变更了哪个段落，只渲染变更的段落，大幅提升修改时的渲染性能。

![局部渲染](https://raw.githubusercontent.com/Tencent/cherry-markdown/main/examples/images/feature_myers.png)

---

### ⚡ 局部更新（Virtual DOM）

Cherry Markdown 利用 Virtual DOM 机制对预览区域需要变更的内容进行局部更新，减少浏览器 DOM 操作，提升预览更新性能。

![局部更新](https://raw.githubusercontent.com/Tencent/cherry-markdown/main/examples/images/feature_vdom.gif)

---

### ⚡ 超大文档性能优化 `v0.11.0+`

针对超大文档（#1600）优化了渲染性能。

---

### ⚡ 底层升级

- **CodeMirror v6**（`v0.11.0`）：从 v5 升级到 v6，重构 CM6Adapter 适配器，优化特殊字符标记性能
- **构建产物优化**（`v0.11.10` → `v0.11.11`）：迁移至 Vite+ 构建链、切换 Oxc 压缩器、ESM 产物 gzip 后体积减少约 18 KB

---

# English Version

> 📅 Updated for **Cherry Markdown v0.11.12** (2026-10-30)
>
> 👉 Try everything on the [full-feature online Demo](https://tencent.github.io/cherry-markdown/examples/index.html).

Cherry Markdown features can be grouped into seven categories:

- 📝 [Syntax Features](#syntax-features) — Extended syntax
- 🎨 [Editing Experience](#editing-experience) — Editor interaction & productivity
- 🖼️ [WYSIWYG](#wysiwyg) — Edit directly in the preview area
- 📊 [Charts & Visualization](#charts--visualization) — Mermaid / Echarts / PlantUML
- 🤖 [AI Streaming Scenarios](#ai-streaming-scenarios) — Stream build & streaming rendering
- 🎭 [Themes & Customization](#themes--customization)
- ⚡ [Performance](#performance)

---

## Syntax Features

> Supports all common Markdown syntax plus a rich set of extended syntaxes. See [自定义语法](自定义语法) for the full reference.

### 📐 Image size, shadow, border, border-radius, alignment

#### Syntax

`![img #Width#Height#Alignment][image URL or reference]`

> `Width` and `Height` support: absolute pixel values (e.g. `200px`) or percentages of the outer container (e.g. `50%`).
> `Alignment` candidates: left (default), right (`right`), center (`center`), floating left/right (`float-left` / `float-right`).

<img width="80%" src="https://github.com/user-attachments/assets/5adc93d8-fb81-4da5-88ba-0e5f72d676b3" />


---

### 💡 Info panels & accordion

<img width="80%" src="https://github.com/user-attachments/assets/8184d6db-33ba-4903-97a8-9d9b7b564264" />
<img width="80%" src="https://github.com/user-attachments/assets/57d30826-afb4-4c6e-9457-bd98d43bd13b" />
<img width="80%" src="https://github.com/user-attachments/assets/f886b862-43ea-4966-b583-26000de889de" />

---

### 🎨 Font color, font size, alignment

<img width="80%" src="https://github.com/user-attachments/assets/30199013-e925-42d1-8158-78c2a63326e8" />


---

### ⏱️ Timeline syntax `v0.11.7+`

Quickly generate vertical timelines with simple syntax — perfect for changelogs, project milestones, and similar scenarios.
<img width="80%" src="https://github.com/user-attachments/assets/4a6e6f50-6d47-44be-99be-76690ee4b51d" />


---

### 📑 Tabs syntax `v0.11.7+`

Show multiple tabbed panels within a single Markdown document — ideal for docs that describe "the same operation in different environments".
<img width="80%" src="https://github.com/user-attachments/assets/d0fa351f-e10d-4c96-ac1b-cad30fd60a5b" />


---

### 📰 Multi-column layout (2-col, 3-col, unlimited) `v0.11.4` / `v0.11.7+`

- `v0.11.4` added 2-column and 3-column layouts;
- `v0.11.7` adds **unlimited columns** and **alignment** configuration.

Typical scenarios: side-by-side comparison tables, magazine-style typography.
<img width="80%" src="https://github.com/user-attachments/assets/ae42682a-981e-4fea-ad69-4d5c68caa8d0" />


---

### 📂 `<details>` collapsible syntax `v0.11.11+`

Create collapsible content blocks using the native `<details>` tag directly (close #1902) — a first choice for long-document summaries and FAQ pages. 👉 [Online Demo](https://tencent.github.io/cherry-markdown/examples/index.html)

---

### 🔣 LaTeX-style formulas `v0.11.11+`

In addition to the existing `$...$` and `$$...$$`, now also supports:

- Inline formulas: `\(...\)`
- Block formulas: `\[...\]`

Toggleable via `engine.syntax.inlineMath.TeXDelimiter` / `engine.syntax.mathBlock.TeXDelimiter` (enabled by default, close #775). MathJax can be lazy-loaded (`v0.11.3+`).

---

### 🔡 Ruby (pinyin / phonetic notation)

Commonly used in educational scenarios to annotate Chinese characters with pinyin.
<img width="80%" src="https://github.com/user-attachments/assets/98bd2313-19d0-4721-a10d-b2dcbd5658f4" />


---

### 📊 Generate charts from table content

Append a code block right after a table to generate bar charts, line charts, pie charts, and more.
<img width="80%" src="https://github.com/user-attachments/assets/5b0d03b5-e97a-4f8a-b7c8-5b03ea84ee6f" />


---

### 🧩 Other extended syntaxes

- Continuous whitespace syntax (`v0.10.1`)
- Superscript, subscript, underline, strikethrough
- Auto-generated TOC (based on h1~h6)
- `autolink` supports custom break characters via `breakChars` config (`v0.11.9`)
- Front Matter (strict delimiter recognition — no more accidentally swallowing table content, `v0.11.11`)

---

## Editing Experience

### 🔍 Built-in search/replace panel `v0.11.4+`

Triggered via the toolbar `search` button. Supports:

- **Ctrl+F** find
- **Ctrl+H** replace
- Select all matches (one click enters multi-cursor editing mode)
- i18n (Chinese & English)

<img width="80%" src="https://github.com/user-attachments/assets/7f8f33b6-07a8-4cf8-8012-e0756208696f" />


---

### ✍️ Multi-cursor editing

Need to batch-edit? Multi-cursor editing makes it fast. Combined with the "Select all matches" button added in `v0.11.4`, the experience is even smoother.
<img width="80%" src="https://github.com/user-attachments/assets/563890af-9f03-47a1-9057-5a2c0f182f26" />


---

### 💡 Input suggestions `v0.10.1+`

- Supports custom candidates
- Supports inline / block formula suggestions
- Typical scenarios: type `/` to pop up a command menu, type `@` to pop up a member list

---

### ⌨️ Shortcut key system

- Configurable shortcuts ([配置快捷键](配置快捷键))
- **Sublime-style shortcuts** (`v0.11.0+`): insert blank line above, select bracket content, select all matching text, multi-cursor operations, etc. — bound for both Windows and Mac
- **Vim mode** supported (`v0.11.0+` lazy-loaded; no size overhead if disabled)

<img width="300px" src="https://github.com/user-attachments/assets/76185f14-11e8-4734-95e0-23005adabb43" />
<img width="300px" src="https://github.com/user-attachments/assets/cba586f9-9934-4514-bf70-5d56fdf60c01" />

---

### 📝 Classic break / regular break

Your team enforces a maximum line width on Markdown source? One click switches back to classic break mode (two or more consecutive newlines count as a single line break).

![br](https://raw.githubusercontent.com/Tencent/cherry-markdown/main/examples/images/feature_br.gif)

---

### 📋 Copy & paste capabilities

- **Copy** (refactored in `v0.10.1`): writes both `text/html` (styled rich text) and `text/plain` (raw Markdown). Pasting into WeChat Official Accounts, Word, Feishu Docs, etc. preserves formatting; pasting into plain-text editors gives you the Markdown source.
- **Paste HTML**: when pasting HTML content for the first time, it's converted to Markdown syntax by default (`v0.11.0` fixed the hint message); one click switches back to plain-text mode
- **Async paste callback**: `onPaste` supports async callbacks (`v0.11.0+`)
- **Copy-paste from VS Code**: cursor position has been fixed (`v0.11.4`)

![1](https://github.com/Tencent/cherry-markdown/assets/998441/3cc8c7ea-4d34-4dc9-a744-7f77999d349f)

#### Use cases

- Help Markdown beginners quickly get familiar with MD syntax
- Provide callers with the ability to migrate legacy rich-text data to Markdown

---

### 📎 Drag & drop file insertion `v0.11.5+`

Drag files directly into the editor to insert them; multiple files can be dragged at once.

---

### 🚫 Disable editor `v0.11.7+`

Added `setDisable()` method, convenient for read-only / loading-state scenarios.
<img width="80%" src="https://github.com/user-attachments/assets/4d08f7d4-a010-4df9-8299-daff0c9fc5dd" />


---

### 🗑️ Clear undo/redo history `v0.11.11+`

Added `clearUndoRedo()` API, enabling clients to clear the undo stack when switching files.

---

## WYSIWYG

### 🖼️ Image WYSIWYG

Drag to resize and set alignment directly in the preview area.
👉 [Image Demo](https://tencent.github.io/cherry-markdown/examples/img.html)

---

### 📊 Table WYSIWYG (refactored in `v0.10.1`)

- New bubble menu
- Supports boundary row/column insertion
- Column width dragging
- Multiple theme styles
- Supports native HTML `<table>` tags
- Supports reference-style table editing

<img width="80%" src="https://github.com/user-attachments/assets/ee368346-afdd-4fa4-a962-e526cb01cf4d" />

---

### 🖌️ draw.io diagrams

Edit draw.io diagrams directly in the preview area. 👉 Runnable examples are available in the [full-feature Demo](https://tencent.github.io/cherry-markdown/examples/index.html).

![drawio editing](https://github.com/Tencent/cherry-markdown/assets/998441/e28377a0-e772-47f4-9f39-0bf806a6786e)

---

## Charts & Visualization

### 📈 Mermaid

- **Optional dependency**: Cherry v0.11.0+ declares `mermaid@^11.14.0` as an `optionalDependencies`; the **full build** `cherry-markdown(.esm).js` bundles mermaid out of the box; the **engine build** `engine(.esm).js` doesn't bundle it but requires mermaid to be provided externally at runtime; **core / engine.core / stream** neither bundle nor require it — they can be loaded on demand (see [构建产物介绍](构建产物介绍))
- **Dynamic installation** (`v0.11.4+`): via the `src` config, Cherry can auto-load mermaid on demand
- **Source/preview toolbar** (`v0.11.0+`): a toolbar appears on hover, enabling quick switching between the diagram and its source, with multi-theme support
- **Diagram resize & alignment** (`v0.11.0+`): supports left-align, center, right-align, float-left, float-right
- **Lazy-load MathJax** (`v0.11.3+`)

👉 [Mermaid Demo](https://tencent.github.io/cherry-markdown/examples/mermaid.html)

---

### 📉 Echarts code block `v0.11.0+`

Write an Echarts code block directly to render a chart (new `echarts` code block plugin); when an instance is injected, maps are also read and registered from the caller-injected instance (fixed in `v0.11.12`).
`v0.10.1` additionally introduced chart types such as scatter plot, Sankey diagram, and map chart.

---

### 📐 PlantUML `v0.11.11+`

Supports both legacy and new PlantUML encoding methods, switchable via config.

---

### 📤 Export

Supports exporting to PDF, image (PNG — changed from JPEG in `v0.11.0`), Markdown, and HTML. Garbled characters when opening exported HTML in Safari/IE have been fixed (`v0.11.4`).

![export](https://raw.githubusercontent.com/Tencent/cherry-markdown/main/examples/images/feature_export.png)

---

## AI Streaming Scenarios

> Cherry provides a dedicated **Stream build** designed for AI chat / streaming text output scenarios. See [构建产物介绍](构建产物介绍).

### 🤖 Stream build `v0.11.0+`

- Contains only **Engine + Previewer**, no Editor / Toolbar
- No bundled mermaid or other large dependencies — smallest footprint
- Suitable for AI chat bubbles and pure document preview

👉 [AI chat Demo](https://tencent.github.io/cherry-markdown/examples/ai_chat.html)

---

### 🔄 Auto-closing of unclosed syntaxes while streaming `v0.10.3+` / `v0.11.0+`

When AI streams and renders simultaneously, unclosed syntaxes such as bold, italic, code blocks, formulas, links, images, headings, and tables are **auto-closed** — avoiding repeated style flickering.

---

### 🎯 Virtual cursor `v0.11.5+` / `v0.11.11+`

- Appends a "typing cursor" effect during streaming output
- Provides `clearFlowSessionCursor()` to clear the virtual cursor
- Typewriter mode and bidirectional sync scrolling are now stable (`v0.11.11`)

---

### ⚠️ Underscore syntax disabled

The Stream build disables underscore syntax by default (`v0.11.7+`) to avoid conflicts with `_text_` in AI output.

---

## Themes & Customization

Cherry ships with several built-in themes, switchable via the toolbar or configurable as default. See [配置主题](配置主题).

- **Steady** theme (added in `v0.10.1`)
- **Elegant** theme (rewritten in `v0.11.1`)
- **Tranquil** theme (styling refined in `v0.11.1`)
- **Default** theme
- **Dark** theme (TOC collapse issue fixed in `v0.11.0`)
- **Deep-sea** theme

Code block themes can also be switched independently.

---

## Performance

### ⚡ Local render

Cherry Markdown detects which paragraph the user changed and only renders the changed paragraph — significantly boosting rendering performance during edits.

![local render](https://raw.githubusercontent.com/Tencent/cherry-markdown/main/examples/images/feature_myers.png)

---

### ⚡ Local update (Virtual DOM)

Cherry Markdown uses a Virtual DOM mechanism to apply local updates to the preview area, reducing browser DOM operations and improving preview update performance.

![local update](https://raw.githubusercontent.com/Tencent/cherry-markdown/main/examples/images/feature_vdom.gif)

---

### ⚡ Large-document performance optimization `v0.11.0+`

Rendering performance optimized for very large documents (#1600).

---

### ⚡ Platform upgrades

- **CodeMirror v6** (`v0.11.0`): upgraded from v5 to v6, with the CM6Adapter refactored and performance of special-character markers optimized
- **Build output optimization** (`v0.11.10` → `v0.11.11`): migrated to the Vite+ build chain, switched to the Oxc minifier, ESM gzipped size reduced by ~18 KB
