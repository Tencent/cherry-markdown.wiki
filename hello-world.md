本页目标：**用最少的代码跑起来一个 Cherry 编辑器**。只需三步：

1. 引入 Cherry 的 CSS 和 JS
2. 准备一个挂载节点（约定好宽高）
3. 实例化 `Cherry`

> 想直接看效果？👉 [在线 Hello World Demo](https://tencent.github.io/cherry-markdown/examples/basic.html)
>
> 对应源码：[`examples/basic.html`](https://github.com/Tencent/cherry-markdown/blob/main/examples/basic.html)

---

## 方式一：浏览器直引（CDN / 原生 HTML）

最贴近 `examples/basic.html` 的写法，适合快速试用、静态页接入：

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <title>Cherry Hello World</title>
    <!-- 1. 引入 Cherry 的样式 -->
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.css"
    />
    <style>
      html, body { height: 100%; margin: 0; }
      #markdown { width: 70%; min-width: 800px; margin: 0 auto; }
    </style>
  </head>
  <body>
    <!-- 2. 定义挂载节点 -->
    <div id="markdown"></div>

    <!-- 3. 引入 Cherry 的 JS 并实例化 -->
    <script src="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.js"></script>
    <script>
      var cherry = new Cherry({
        id: 'markdown',
        value: '# hello world\n\n开始你的 Markdown 之旅 ✍️',
      });
    </script>
  </body>
</html>
```

> 📌 CDN 路径里的 `cherry-markdown.js` 已内置绝大多数依赖（含 mermaid），拿来即用。
> 若希望体积更小、按需引入第三方库，请阅读 [构建产物介绍](构建产物介绍)。

---

## 方式二：包管理器 + ESM（推荐）

现代工程（Vue / React / Vite / Webpack 等）推荐使用这种方式：

```bash
npm install cherry-markdown
# 或
pnpm add cherry-markdown
```

```js
import Cherry from 'cherry-markdown';
import 'cherry-markdown/dist/cherry-markdown.css';

const cherry = new Cherry({
  id: 'markdown',
  value: '# hello world',
});
```

> 如果你的构建环境不方便处理 CSS，可以直接在入口 HTML 用 `<link>` 引入 `cherry-markdown.css`。

---

## 两种常见的挂载方式

`Cherry` 支持通过 `id` 字符串或 `el` DOM 节点挂载：

```js
// 方式一：通过 id
new Cherry({ id: 'markdown', value: '## hello' });

// 方式二：通过 DOM 节点
new Cherry({ el: document.querySelector('#markdown'), value: '## hello' });
```

挂载节点需要有明确的宽高，否则编辑器区域可能塌陷。推荐做法：
- 在节点上用 CSS 显式声明 `width/height`
- 或在 Cherry 配置里设置 `editor.height`（详见 [配置项全解](配置项全解)）

---

## 一个"能跑"的最小完整示例

直接拷贝下面这段 HTML，保存为 `index.html` 双击打开即可运行：

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <title>Cherry Hello World</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.css" />
    <style>
      html, body { height: 100%; margin: 0; }
      #markdown { width: 70%; min-width: 800px; margin: 0 auto; }
    </style>
  </head>
  <body>
    <div id="markdown"></div>
    <script src="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.js"></script>
    <script>
      new Cherry({
        id: 'markdown',
        value: [
          '# Hello Cherry 🍒',
          '',
          '- 支持 **Markdown 全特性**',
          '- 支持 `代码高亮`、公式、流程图',
          '- 还有「所见即所得」的编辑体验',
          '',
          '> 试着在左边改点东西，右边会实时更新 👉',
        ].join('\n'),
      });
    </script>
  </body>
</html>
```

---

## 下一步

- 想了解每个配置项的含义？→ [配置项全解](配置项全解)
- 想定制工具栏？→ [调整工具栏](调整工具栏)
- 想接 OSS/COS 做上传？→ [配置图片文件上传和自定义视频渲染](配置图片文件上传和自定义视频渲染)
- 想选择体积更小的构建产物？→ [构建产物介绍](构建产物介绍)
- 想看 Cherry 都能渲染什么？→ [特性展示](特性展示-features) · [在线 Demo](https://tencent.github.io/cherry-markdown/examples/index.html)
