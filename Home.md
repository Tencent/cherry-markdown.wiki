> 欢迎来到 **Cherry Markdown Wiki**！这里是文档的落地页，你可以：
> - 👉 直接体验 [在线 Demo](#在线体验)（强烈推荐，所有能力都有示例）
> - 🚀 跳到 [快速开始](#快速开始) 跑一个最简示例
> - 📚 在 [文档地图](#文档地图) 按场景查阅文档
> - 🤝 到 [参与贡献](#参与贡献) 查看如何提 PR

Cherry Markdown 是一款由 Tencent 开源的**纯前端 Markdown 编辑器组件**，由解析引擎、工具栏、编辑区、预览区四部分组成，开箱即用、可深度定制。详细介绍见 [初识 cherry-markdown 编辑器](初识-cherry-markdown-编辑器)。

> English documentation is work-in-progress. For now, please refer to the inline comments and [API examples](https://tencent.github.io/cherry-markdown/examples/api.html).

---

## 在线体验

### 入门示例

- [最简实现](https://tencent.github.io/cherry-markdown/examples/basic.html) — 几乎完全使用默认配置，引入 css + js + 一个 div + 三行代码即可运行
- [H5](https://tencent.github.io/cherry-markdown/examples/h5.html) — 纯编辑模式和纯预览模式
- [全部功能](https://tencent.github.io/cherry-markdown/examples/index.html) — 双栏编辑、自定义工具栏、自定义语法、所见即所得编辑、主题切换等能力的综合演示

### 功能示例

- [多实例](https://tencent.github.io/cherry-markdown/examples/multiple.html)
- [无 toolbar](https://tencent.github.io/cherry-markdown/examples/notoolbar.html)
- [纯预览模式](https://tencent.github.io/cherry-markdown/examples/preview_only.html)
- [标题自动序号](https://tencent.github.io/cherry-markdown/examples/head_num.html)
- [图片所见即所得编辑尺寸](https://tencent.github.io/cherry-markdown/examples/img.html)
- [表格所见即所得编辑尺寸](https://tencent.github.io/cherry-markdown/examples/table.html)

### 进阶示例

- [注入](https://tencent.github.io/cherry-markdown/examples/xss.html) — 演示如何通过配置支持 js/iframe 注入（典型场景：查看页需要运行脚本）
- [流式输入模式（AI chat 场景）](https://tencent.github.io/cherry-markdown/examples/ai_chat.html) — 打开流式输入后，加粗斜体、代码块、无序列表、表格等内容的输入更加稳定（样式不会突然跳变或反复横跳）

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
  - [由 Cross111 贡献](竞品分析-由-Cross111-贡献)
  - [由 Mohuuu 贡献](竞品分析-由-Mohuuu-贡献)
  - [由 Zerwolrod 贡献](竞品分析-由-Zerwolrod-贡献)
  - [由 urlyy 贡献](竞品分析-由-urlyy-贡献)

### 🚀 上手

- [hello world](hello-world) — 最简接入示例
- [构建产物介绍](构建产物介绍) — `/dist/` 目录下各文件的用途，以及如何引入 mermaid / echarts

### ⚙️ 配置

- [配置项全解](配置项全解) — 所有配置项的完整参考
- [如何配置 configuration](如何配置--configuration) — 配置方法说明（与"配置项全解"互补）
- [配置主题](配置主题)
- [配置快捷键](配置快捷键)
- [多语言](多语言)
- [处理 URL](处理URL)
- [图片懒加载](图片懒加载)
- [配置图片&文件上传接口](配置图片&文件上传接口)
- [配置图片&文件上传接口&自定义视频 dom](配置图片&文件上传接口&自定义视频dom)

### 🧩 定制 / 扩展

- [调整工具栏](调整工具栏)
- [自定义语法](自定义语法)
- [扩展代码块语法](扩展代码块语法)
- [事件&回调](事件&回调)

### 🤖 进阶

- [如何接入 chatGPT 实现续写、总结等能力](如何接入chatGPT实现续写、总结等能力)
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
