# 接入大模型实现 AI 续写、总结、对话

> 面向 OpenAI / DeepSeek / 通义千问 / 文心 / Claude / Ollama 等**所有兼容 OpenAI 协议**的大模型；也适用于团队内部自建的 AI 网关。

Cherry 从 **v0.10** 起全面加强了 AI 场景能力，无需修改源码即可接入续写、总结、对话等能力。本页将介绍两种主流接入方式。

## 目录
- [两种接入方式对比](#两种接入方式对比)
- [场景一：编辑场景——续写 / 总结 / 改写](#场景一编辑场景续写--总结--改写)
- [场景二：对话场景——流式渲染 AI 回复](#场景二对话场景流式渲染-ai-回复)
- [在线 Demo 与源码](#在线-demo-与源码)
- [附录：内置 chatgpt 菜单（历史方案）](#附录内置-chatgpt-菜单历史方案)

---

## 两种接入方式对比

| 使用方式 | 典型场景 | 需要改 Cherry 源码 | 需要重新构建 Cherry | 推荐度 |
|---|---|:-:|:-:|:-:|
| **自定义 toolbar 菜单 + 调 AI 接口** | 续写、总结、改写、翻译等**嵌入编辑器**的能力 | ❌ | ❌ | ⭐⭐⭐⭐⭐ |
| **CherryStream + 流式渲染** | AI 对话、文档助手等**纯预览**场景（SSE 增量渲染） | ❌ | ❌ | ⭐⭐⭐⭐⭐ |
| 内置 `chatgpt` 菜单 | 想直接复用一套 OpenAI 的 UI | ✅ | ✅ | ⭐⭐ |

> 以下重点介绍前两种"开箱即用"的方式。

---

## 场景一：编辑场景——续写 / 总结 / 改写

**核心思路**：通过 `Cherry.createMenuHook` 注册一个自定义工具栏菜单，在 `onClick` 回调里调用你的 AI 接口，拿到结果后用 `cherry.insert()` / `cherry.setValue()` 等 API 写回编辑区。

### 完整示例

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.css" />
</head>
<body>
  <div id="markdown"></div>
  <script src="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.js"></script>
  <script>
    // 1. 封装一次 AI 调用（推荐走你自己的后端中转，避免 apiKey 泄露到前端）
    async function callAI(prompt) {
      const res = await fetch('/your-backend/ai/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ prompt }),
      });
      const data = await res.json();
      return data.text; // 返回纯文本或 markdown
    }

    // 2. 定义"AI 续写"菜单
    const aiContinue = Cherry.createMenuHook('AI续写', {
      iconName: 'pen',
      async onClick(selection) {
        const context = selection || window.cherry.getValue();
        const text = await callAI(`请基于以下内容继续续写：\n${context}`);
        // 在光标处插入续写结果
        window.cherry.insert(text);
      },
    });

    // 3. 定义"AI 总结"菜单
    const aiSummary = Cherry.createMenuHook('AI总结', {
      iconName: 'quote',
      async onClick(selection) {
        const target = selection || window.cherry.getValue();
        const text = await callAI(`请用一段话总结以下内容：\n${target}`);
        window.cherry.insert(`\n> **AI 总结**：${text}\n`);
      },
    });

    // 4. 定义"AI 改写"菜单（带子菜单的用法）
    const aiRewrite = Cherry.createMenuHook('AI改写', {
      iconName: 'edit',
      subMenuConfig: [
        { noIcon: true, name: '更简洁', onclick: () => fireRewrite('更简洁') },
        { noIcon: true, name: '更正式', onclick: () => fireRewrite('更正式') },
        { noIcon: true, name: '翻译为英文', onclick: () => fireRewrite('翻译为英文') },
      ],
    });
    async function fireRewrite(style) {
      const selection = window.cherry.getCodeMirror().getSelection?.() || '';
      if (!selection) return alert('请先选中要改写的文本');
      const text = await callAI(`请把以下内容改写得${style}：\n${selection}`);
      window.cherry.getCodeMirror().replaceSelection(text);
    }

    // 5. 实例化 Cherry 并挂上自定义菜单
    window.cherry = new Cherry({
      id: 'markdown',
      value: '# Hello Cherry\n\n试试工具栏上的 **AI 续写 / AI 总结 / AI 改写**。',
      toolbars: {
        toolbar: ['bold', 'italic', '|', 'aiContinue', 'aiSummary', 'aiRewrite', '|', 'export'],
        customMenu: {
          aiContinue,
          aiSummary,
          aiRewrite,
        },
      },
    });
  </script>
</body>
</html>
```

### 常用 Cherry API 速查（AI 场景高频）

| API | 说明 |
|---|---|
| `cherry.getValue()` / `cherry.getMarkdown()` | 获取当前编辑区全部 markdown |
| `cherry.setValue(md, keepCursor)` / `cherry.setMarkdown(md, keepCursor)` | 覆盖整篇内容；`keepCursor = true` 保持光标位置（适合流式写回编辑区） |
| `cherry.insert(content, isSelect, anchor, focus)` | 在光标处或指定行列插入内容 |
| `cherry.getCodeMirror().getSelection()` | 获取当前选中文本 |
| `cherry.getCodeMirror().replaceSelection(text)` | 替换选中文本（改写/翻译常用） |

> 完整 API 可在 [API 示例页](https://tencent.github.io/cherry-markdown/examples/api.html) 在线试一试。

---

## 场景二：对话场景——流式渲染 AI 回复

**核心思路**：使用 Cherry 专门为 AI 对话打造的 **`CherryStream`** 产物（无 editor / toolbar、不打包 mermaid 等大依赖，体积更小），配合 `flowSessionContext` 流式渲染配置，用 SSE 接收 token 后调用 `setMarkdown` 即可增量渲染。

### 1. 开启流式渲染

```html
<script src="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.stream.js"></script>
<div id="chat"></div>
<script>
  const cherry = new Cherry({
    id: 'chat',
    editor: {
      height: 'auto',
      defaultModel: 'previewOnly', // 对话场景只需要预览
    },
    engine: {
      global: {
        flowSessionContext: true,    // ✅ 开启流式渲染（避免跨 chunk 块级语法被截断）
        flowSessionCursor: 'default',// ✅ 开启"打字机"虚拟光标
      },
    },
  });
</script>
```

### 2. 对接 SSE 增量渲染

```javascript
let buffer = '';
const es = new EventSource('/your-backend/ai/stream?prompt=hello');

es.onmessage = (ev) => {
  const chunk = JSON.parse(ev.data).delta;
  buffer += chunk;
  // 每收到一个 token/句子就刷新一次，Cherry 会自动做增量渲染
  cherry.setMarkdown(buffer);
};

es.addEventListener('done', () => {
  es.close();
  // 结束时清除打字机虚拟光标
  cherry.clearFlowSessionCursor();
});
```

### 3. ESM 用法

```javascript
import CherryStream from 'cherry-markdown/cherry-markdown.stream.esm.js';

const cherry = new CherryStream({ id: 'chat', value: '' });
cherry.setMarkdown(streamingText); // 流式写入
```

> 更多 CherryStream 的 API（`getHtml` / `getToc` / `export` / 事件监听等）与打包说明，可查阅 [构建产物介绍](构建产物介绍)。

---

## 在线 Demo 与源码

- 📖 **示例合集首页**：<https://tencent.github.io/cherry-markdown/examples/index.html>
- 💬 **AI 聊天 Demo 源码**：
  - 非流式：[`examples/assets/scripts/ai-chat-demo.js`](https://github.com/Tencent/cherry-markdown/blob/main/examples/assets/scripts/ai-chat-demo.js)
  - 流式渲染：[`examples/assets/scripts/ai-chat-stream-demo.js`](https://github.com/Tencent/cherry-markdown/blob/main/examples/assets/scripts/ai-chat-stream-demo.js)
- 🧩 **自定义菜单 Demo 源码**：[`examples/assets/scripts/index-demo.js`](https://github.com/Tencent/cherry-markdown/blob/main/examples/assets/scripts/index-demo.js)（搜索 `createMenuHook`）

---

## 附录：内置 chatgpt 菜单（历史方案）

Cherry 源码中保留了一套早期实现的内置 `chatgpt` 工具栏菜单（见 `src/toolbars/hooks/ChatGpt.js`），默认未启用。启用需要修改 `src/toolbars/HookCenter.js` 中两处注释并重新构建 Cherry，这意味着**无法通过 npm 直接使用**、也不方便跟随上游升级。

> 新项目不建议采用此方案，推荐使用上面的"场景一 / 场景二"直接接入自己的 AI 网关。

---

## 下一步

- [事件 & 回调](事件&回调)
- [调整工具栏](调整工具栏)
- [构建产物介绍](构建产物介绍)
- [配置图片文件上传和自定义视频渲染](配置图片文件上传和自定义视频渲染)
