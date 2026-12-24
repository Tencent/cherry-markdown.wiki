> 欢迎来到 **Cherry Markdown Wiki**！这里是文档的落地页，你可以：
> - 👉 直接体验 [在线 Demo](#在线体验)（强烈推荐，所有能力都有示例）
> - 🚀 跳到 [快速开始](#快速开始) 跑一个最简示例
> - 📚 在 [文档地图](#文档地图) 按场景查阅文档
> - 🤝 到 [参与贡献](#参与贡献) 查看如何提 PR

Cherry Markdown 是一款由 Tencent 开源的**纯前端 Markdown 编辑器组件**，由解析引擎、工具栏、编辑区、预览区四部分组成，开箱即用、可深度定制。详细介绍见 [初识 cherry-markdown 编辑器](初识-cherry-markdown-编辑器)。

---

## 在线体验

### 📝 编辑器版本

- 🏠 [Cherry Markdown 完整版](https://tencent.github.io/cherry-markdown/examples/index.html) — 双栏编辑，体验工具栏、扩展语法和主题切换。
- ✍️ [Milkdown 编辑器](https://tencent.github.io/cherry-markdown/examples/milkdown/index.html) — 所见即所得编辑，在文档里直接修改正文、表格、公式和图表。

### 🚀 快速上手

- [最简实现](https://tencent.github.io/cherry-markdown/examples/basic.html) — 查看最少的配置和接入代码。
- [移动端](https://tencent.github.io/cherry-markdown/examples/h5.html) — 体验移动端纯编辑和纯预览模式。
- [纯预览模式](https://tencent.github.io/cherry-markdown/examples/preview_only.html)
- [无工具栏](https://tencent.github.io/cherry-markdown/examples/notoolbar.html)
- [多实例](https://tencent.github.io/cherry-markdown/examples/multiple.html)

### 🎨 编辑与展示

- [表格编辑](https://tencent.github.io/cherry-markdown/examples/table.html)
- [图片编辑](https://tencent.github.io/cherry-markdown/examples/img.html)
- [自动编号标题](https://tencent.github.io/cherry-markdown/examples/head_num.html)
- [输入建议](https://tencent.github.io/cherry-markdown/examples/suggester.html)
- [VIM 编辑模式](https://tencent.github.io/cherry-markdown/examples/vim.html)
- [Mermaid 流程图](https://tencent.github.io/cherry-markdown/examples/mermaid.html)
- [图表工具栏](https://tencent.github.io/cherry-markdown/examples/chart_toolbar_demo.html)
- [Draw.io 集成](https://tencent.github.io/cherry-markdown/examples/drawio_demo.html)

### 🧩 集成与扩展

- [API 演示](https://tencent.github.io/cherry-markdown/examples/api.html)
- 🛠️ [可视化配置生成器](https://tencent.github.io/cherry-markdown/examples/config_helper/index.html)
- [AI Chat 流式输入](https://tencent.github.io/cherry-markdown/examples/ai_chat.html)（标准版）
- ⚡ [AI Chat 流式输入（插件懒加载版）](https://tencent.github.io/cherry-markdown/examples/ai_chat_stream.html)
- [自定义代码块容器](https://tencent.github.io/cherry-markdown/examples/custom_codeblock_wrapper.html)
- [XSS 与脚本注入](https://tencent.github.io/cherry-markdown/examples/xss.html)（默认禁用，需配置后允许）

---

## 快速开始

**最简引入**（引入 `/dist/` 目录下的 js 和 css 即可）：详细步骤见 [hello-world](hello-world)，各构建产物的差异见 [构建产物介绍](构建产物介绍)。

**本地开发**：

```bash
cd cherry-markdown
yarn
yarn dev
```

跑起来后可访问本地示例页；更详细的工程说明、Node.js 版本要求、monorepo 结构见 [贡献指南 Contribution-Guidelines](贡献指南-Contribution-Guidelines)。

---

## ⚠️ 使用前必读

> **Vue 3 用户注意**：请**避免**使用 Vue 3 的响应式代理（`reactive` / `ref`）包裹 cherry 实例，否则会引入各种难以排查的 bug。
>
> **原因**：Vue 3 的 Proxy 会劫持 CodeMirror 对自身属性的访问，导致编辑器状态异常。
>
> **推荐做法**：用 `markRaw(cherry)` 或 `shallowRef` 持有实例。
>
> 详见 [issue #381 的讨论](https://github.com/Tencent/cherry-markdown/issues/381#issuecomment-1399377500)。

---

## 文档地图

### 🧭 了解

- [特性展示 features](特性展示-features) — Cherry 支持的所有能力一览
- [初识 cherry-markdown 编辑器](初识-cherry-markdown-编辑器) — 组成、特点、目录结构与规划
- [竞品分析](竞品分析) — 与同类编辑器的对比
  - [2026-基于0.11.15版](竞品分析-2026-基于0.11.15版)
  - [由 Cross111 贡献](竞品分析-由-Cross111-贡献)
  - [由 Mohuuu 贡献](竞品分析-由-Mohuuu-贡献)
  - [由 Zerwolrod 贡献](竞品分析-由-Zerwolrod-贡献)
  - [由 urlyy 贡献](竞品分析-由-urlyy-贡献)

### 🚀 上手

- [hello world](hello-world) — 最简接入示例
- [构建产物介绍](构建产物介绍) — `/dist/` 目录下各文件的用途，以及如何引入 mermaid / echarts

### ⚙️ 配置

- [配置项全解](配置项全解) — 所有配置项的完整参考
- [配置主题](配置主题)
- [配置快捷键](配置快捷键)
- [多语言](多语言)
- [处理 URL](处理URL)
- [图片懒加载](图片懒加载)
- [配置图片文件上传和自定义视频渲染](配置图片文件上传和自定义视频渲染)

### 🧩 定制 / 扩展

- [调整工具栏](调整工具栏)
- [自定义语法](自定义语法)
- [扩展代码块语法](扩展代码块语法)
- [事件&回调](事件&回调)

### 🤖 进阶

- [接入大模型实现 AI 续写、总结、对话](接入大模型实现AI续写、总结、对话)
- [编辑器性能](编辑器性能)

### 📖 参考

- [API（在线示例 ↗）](https://tencent.github.io/cherry-markdown/examples/api.html)

---

## 参与贡献

欢迎提 Issue 或 PR！请先阅读：

- [贡献指南 Contribution-Guidelines](贡献指南-Contribution-Guidelines)
- [发布规范](发布规范)
- [样式规范](样式规范)

---

> 📅 本文最近更新于 **2026-10-30**；若发现与现状不一致，欢迎提 PR 修订。
