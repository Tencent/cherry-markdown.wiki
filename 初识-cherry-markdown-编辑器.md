> 本文读完你将了解：Cherry Markdown 的**定位与组成**、**核心特点**、**源码目录结构**，以及项目的**未来规划**。
> 如果你是第一次接触 Cherry，建议先读本文，再按文末「下一步」按需跳转。

## 简介

Cherry Markdown 是一款**纯前端**的 **Markdown 编辑器组件**：

- **纯前端**：本项目只有前端工程，不包含后端服务代码；
- **Markdown**：用于编写 Markdown 文档；
- **编辑器**：由**解析引擎**、**工具栏**、**编辑区**、**预览区**四部分组成；
- **组件**：开放自定义工具栏、自定义语法以及丰富的 [API](https://tencent.github.io/cherry-markdown/examples/api.html)。

### 组成

Cherry 实例（下文记作 `cherry`）在运行时由以下四个模块组成，对应的实例属性名如下：

| 模块 | 实例属性 | 说明 |
|---|---|---|
| 解析引擎 | `cherry.engine` | 支持扩展 [自定义语法](自定义语法) |
| 工具栏 | `cherry.toolbar` | 支持扩展 [调整工具栏](调整工具栏) |
| 编辑区 | `cherry.editor` | 基于 [CodeMirror v6](https://codemirror.net/) 实现 |
| 预览区 | `cherry.previewer` | 支持对表格、图片、列表、代码块等进行 [所见即所得编辑](特性展示-features) |

![Cherry 编辑器四大组成部分示意图](https://github.com/user-attachments/assets/2a16d7fc-c757-4094-9be9-26c2a2e52b2f)

### 特点

> Cherry 的设计哲学是「**给的多**」+「**易扩展**」——尽可能让使用方**开箱即用** + **轻松二开**。

1. **可扩展**：自定义工具栏、自定义语法、自定义主题等，并提供丰富的 API；
2. **可配置的功能丰富**：通过 [配置项全解](配置项全解) 可以禁用某些语法、配置图片懒加载、控制锚点是否更新 `location.hash` 等；
3. **内置扩展语法丰富**：除标准 Markdown 外，还支持 👉 详见 [自定义语法](自定义语法)
    - 信息面板
    - 手风琴
    - ruby（典型场景：给文字标注拼音）
    - 对齐方式（居中、右对齐）
    - 图片样式（尺寸、圆角、描边、阴影、对齐方式）
    - 字体颜色、字体大小、上下标
    - 目录（根据内容自动生成）
    - 根据表格内容生成图表（目前主要支持柱状图和折线图）
    - mermaid 画图
4. **多项编辑效率/体验优化**：
    - 选中文字时出现悬浮按钮
    - 输入/弹出联想
    - 支持配置快捷键
    - 粘贴 HTML 内容时自动转成 Markdown（也可选择粘贴为纯文本）
    - 支持同时拖拽多个文件到编辑器
    - 提供表格的所见即所得编辑，避免手写复杂表格语法
5. **引用方便**：提供多种 [构建产物](构建产物介绍) 方便业务按需引入；
6. **安全**：提供 HTML 标签白/黑名单机制，并引入 [DOMPurify](https://github.com/cure53/DOMPurify) 做兜底。

## 项目目录介绍

> `master` 分支用于发布，`dev` 分支用于开发。

源码位于 `/packages/cherry-markdown/src`，目录结构如下：

```text
src/
├── Cherry.js            # 主体入口
├── Cherry.config.js     # 默认配置文件（最新最全的配置项以此为准）
├── Engine.js            # 解析引擎主体
├── Editor.js            # 左侧编辑器主体
├── Previewer.js         # 右侧预览区主体
├── Event.js             # 事件中心
├── HookCenter.js        # Hook 注册与调度
├── Sanitizer.js         # HTML 安全过滤
├── UrlCache.js          # URL 缓存
├── Logger.js            # 日志
├── index.*.js           # 多种构建入口（core / engine / stream 等，详见「构建产物介绍」）
│
├── core/                # cherry.engine 的核心逻辑
│   ├── hooks/           # 各语法的具体实现（继承自 SyntaxBase / ParagraphBase / SentenceBase）
│   └── SyntaxBase.js 等 # 语法基类
├── toolbars/            # cherry.toolbar 的核心逻辑
│   ├── hooks/           # 各工具按钮的具体实现
│   ├── Toolbar.js       # 顶部工具栏
│   ├── ToolbarRight.js  # 顶部右侧工具栏
│   ├── Sidebar.js       # 右侧悬浮工具栏
│   ├── Toc.js           # 右侧悬浮目录
│   └── Bubble.js        # 选中文字时出现的悬浮工具栏
├── addons/              # 可选插件（第三方插件可贡献到这里）
│   └── advance/         # 较重的插件，如 echarts、tapd 相关
├── locales/             # 多语言
├── sass/                # 样式文件
│   ├── themes/          # 主题样式
│   └── prism/           # 代码块高亮样式
├── libs/                # 历史遗留依赖（如 rawdeflate.js 用于 PlantUML 链接压缩），新增代码请勿放入
└── utils/               # 工具函数与小组件
```

## 未来规划

### 客户端规划

按 [#970 客户端规划](https://github.com/Tencent/cherry-markdown/issues/970) 推进，节奏较慢，欢迎关注该 issue 跟踪进度。

### VSCode 插件现状

VSCode 插件已 [发布（#392）](https://github.com/Tencent/cherry-markdown/issues/392)，主体功能已完成（预览、同步滚动、编辑等），当前处于**维护模式**——在没有新反馈的情况下不会主动新增功能（感觉当前能力已够用）。
后续计划见 [#1029 VSCode 插件重构](https://github.com/Tencent/cherry-markdown/issues/1029)，会按节奏推进。

![Cherry Markdown VSCode 插件效果截图](https://github.com/user-attachments/assets/c8e2bf05-662d-4534-88ba-3a77eb73d528)

## 下一步

读完本文后，建议按你的目标继续阅读：

- 🚀 **想快速跑一个示例** → [hello-world](hello-world)
- ⚙️ **想了解所有可配置项** → [配置项全解](配置项全解) / [如何配置--configuration](如何配置--configuration)
- 🧩 **想扩展语法 / 工具栏** → [自定义语法](自定义语法) / [调整工具栏](调整工具栏)
- 🎨 **想定制主题** → [配置主题](配置主题)
- 📦 **想按需引入构建产物** → [构建产物介绍](构建产物介绍)
- 🤝 **想参与贡献** → [贡献指南 Contribution-Guidelines](贡献指南-Contribution-Guidelines) / [发布规范](发布规范) / [样式规范](样式规范)

---

> 📅 本文最近更新于 **2026-10-30**，描述内容对应 `master` 分支源码当前状态；若发现与源码不一致，欢迎提 PR 修订。
