# 拓展（插件体系）

> 本页专注介绍 **Cherry 的插件机制**。如果你想了解：
> - 单纯新增一条 Markdown 语法 → 请阅读 [自定义语法](自定义语法)
> - 单纯新增一个工具栏按钮 → 请阅读 [调整工具栏](调整工具栏)
>
> 本页讲解的是如何把一组能力**封装成可分发、可被 `Cherry.usePlugin` 一键挂载的「插件」**，以及 Cherry 内置的 7 个官方插件是如何工作的。

## 一、Cherry 的插件分类

Cherry 的 `src/addons/` 目录下共有 7 个官方插件，它们代表了两种完全不同的接入形态：

| 形态 | 契约 | 注册方式 | 作用机制 | 典型插件 |
| --- | --- | --- | --- | --- |
| ① **install 式** | 实现 `static install(cherryOptions, ...args)` | `Cherry.usePlugin(X, args)` | 修改 `Cherry.config.defaults`（如注入 `codeBlock.customRenderer`） | Mermaid / PlantUML / ECharts(代码块) / ECharts(表格) |
| ② **Hook 式** | 继承 `SyntaxBase` 或 `ParagraphBase`，暴露 `static HOOK_NAME` | `new Cherry({ engine: { customSyntax: { Xxx: XxxClass } } })` | 向 HookCenter 注册一个新的 Markdown 语法规则 | TapdTable / TapdHtmlTag / TapdCheckList |

**选型建议：**
- 想**覆盖代码块的某种语言渲染**、**注入默认配置**、**注入第三方依赖（externals）** → 用 install 式
- 想**新增一种 Markdown 语法**（能写出 `[xxx]...[/xxx]` 这类自定义结构） → 用 Hook 式

---

## 二、install 式插件：`Cherry.usePlugin`

### 2.1 注册 API

```js
Cherry.usePlugin(PluginClass, ...args);
```

- `PluginClass`：必须是一个带 `static install(cherryOptions, ...args)` 的类
- `args`：会原样透传给 `install` 的第二个及之后参数

内部实现（见 `src/CherryStatic.js`）等价于：

```js
PluginClass.install(Cherry.config.defaults, ...args);
PluginClass.$cherry$mounted = true;
```

### 2.2 必须遵守的 3 条约束

1. **时序：必须在 `new Cherry(...)` 之前调用**  
   `usePlugin` 修改的是 `Cherry.config.defaults`，实例化后再调用会抛错：  
   `The function 'usePlugin' should be called before Cherry is instantiated.`
2. **幂等：同一个插件类重复调用会被跳过**  
   内部通过 `PluginClass.$cherry$mounted === true` 短路，避免重复注入。
3. **只能通过真正的 Cherry 调用，不能通过 CherryStatic 基类**（框架内部约束，通常无感）。

### 2.3 插件契约：`static install(cherryOptions, ...args)`

一个典型 install 式插件只做一件事：**把自己合并到 `cherryOptions` 的某个节点里**。

```js
import mergeWith from '@/utils/toolkit/mergeWith';

export default class MyCodeEngine {
  static TYPE = 'figure';           // 可选：告诉代码块引擎这是一种图形块

  static install(cherryOptions, ...args) {
    mergeWith(cherryOptions, {
      engine: {
        syntax: {
          codeBlock: {
            customRenderer: {
              myLang: new MyCodeEngine(...args),  // 👈 这里把实例挂进去
            },
          },
        },
      },
    });
  }

  render(src, sign, $engine, language) {
    // 返回 HTML 字符串即可
    return `<pre class="my-code">${src}</pre>`;
  }
}
```

> 💡 **为什么用 `mergeWith` 而不是 `Object.assign`？**  
> 多个插件可能都往 `engine.syntax.codeBlock.customRenderer` 里挂东西，必须深度合并而不能覆盖。Cherry 的 `mergeWith` 实现了 lodash 兼容语义（参见 CHANGELOG v8.x「`usePlugin` 两参数调用不合并」的修复）。

### 2.4 内置 install 式插件源码走读

Cherry 完整版（`src/index.js`）**自己就在用这套 API**：

```js
Cherry.usePlugin(MermaidCodeEngine, { mermaid, mermaidAPI, theme: 'default', ... });
Cherry.usePlugin(PlantUMLCodeEngine, {});
Cherry.usePlugin(EChartsTableEngine);
```

而 Engine 版（`src/index.engine.js`）**只装了 Mermaid**，所以在 SSR 场景下 PlantUML / ECharts 需要用户手动 `usePlugin`。

| 插件 | 文件 | 挂载点 |
| --- | --- | --- |
| MermaidCodeEngine | `addons/cherry-code-block-mermaid-plugin.js` | `engine.syntax.codeBlock.customRenderer.mermaid` |
| PlantUMLCodeEngine | `addons/cherry-code-block-plantuml-plugin.js` | `engine.syntax.codeBlock.customRenderer.plantuml` |
| EChartsCodeBlockEngine | `addons/advance/cherry-codeblock-echarts-plugin.js` | `engine.syntax.codeBlock.customRenderer.echarts` + `externals.echarts` |
| EChartsTableEngine | `addons/advance/cherry-table-echarts-plugin.js` | 表格图表引擎 |

### 2.5 手把手：写一个 "Hello 代码块" 插件

目标：让 \`\`\`hello 代码块\`\`\` 渲染成一个带边框的卡片。

```js
import mergeWith from '@/utils/toolkit/mergeWith';

class HelloCodeEngine {
  static TYPE = 'figure';

  static install(cherryOptions, options = {}) {
    mergeWith(cherryOptions, {
      engine: {
        syntax: {
          codeBlock: {
            customRenderer: {
              hello: new HelloCodeEngine(options),
            },
          },
        },
      },
    });
  }

  constructor(options) {
    this.bgColor = options.bgColor || '#f6f8fa';
  }

  render(src, sign, $engine, language) {
    return `<div style="padding:12px;border:1px solid #ddd;background:${this.bgColor};">
      👋 ${src}
    </div>`;
  }
}

// 使用
Cherry.usePlugin(HelloCodeEngine, { bgColor: '#fef9e7' });
const cherry = new Cherry({ id: 'markdown', value: '```hello\nworld\n```' });
```

---

## 三、Hook 式插件：`customSyntax`

### 3.1 插件契约

Hook 式插件是一个继承自 `SyntaxBase` 或 `ParagraphBase` 的类，必须：

- 暴露 `static HOOK_NAME`（唯一标识）
- 实现 `rule()` 返回正则（或返回 `{}`，表示在 `afterMakeHtml` 阶段兜底处理）
- 实现 `makeHtml` / `beforeMakeHtml` / `afterMakeHtml` 之一

```js
import ParagraphBase from '@/core/ParagraphBase';

export default class MyBlockPlugin extends ParagraphBase {
  static HOOK_NAME = 'myBlock';

  constructor() {
    super({ needCache: true }); // needCache 的段落 Hook，内容会参与缓存
  }

  rule() {
    return { reg: /\[my\]([\s\S]*?)\[\/my\]/g };
  }

  makeHtml(html, sentenceMakeFunc) {
    return html.replace(this.RULE.reg, (whole, inner) => {
      // sentenceMakeFunc 可以让内部内容继续走行内解析（加粗、链接等）
      const data = sentenceMakeFunc(inner);
      return `<div class="my-block" data-sign="${data.sign}">${data.html}</div>`;
    });
  }
}
```

### 3.2 注册方式

```js
import MyBlockPlugin from './MyBlockPlugin';

new Cherry({
  engine: {
    customSyntax: {
      MyBlock: MyBlockPlugin,                        // 简写
      // 或完整写法：
      // MyBlock: { syntaxClass: MyBlockPlugin, force: false, before: 'codeBlock' },
    },
  },
});
```

完整写法支持的字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `syntaxClass` | class | 必填，Hook 的类 |
| `force` | boolean | 名称冲突时是否强制覆盖内置 Hook |
| `before` | string | 插入到某内置 Hook 之前执行（优先级高于 after） |
| `after` | string | 插入到某内置 Hook 之后执行 |

### 3.3 内置 Hook 式插件源码走读

Cherry 把 TAPD 相关的 3 个 Hook 式插件通过 `Cherry.plugins.*` 暴露出来，用户可以**直接拿类来注入自己的 `customSyntax`**：

```js
new Cherry({
  engine: {
    customSyntax: {
      TapdTable:     Cherry.plugins.TapdTablePlugin,
      TapdHtmlTag:   Cherry.plugins.TapdHtmlTagPlugin,
      TapdCheckList: Cherry.plugins.TapdCheckListPlugin,
    },
  },
});
```

**三个插件代表了 Hook 式插件的三种典型模式：**

| 插件 | 典型模式 | 关键点 |
| --- | --- | --- |
| `TapdTablePlugin` | **结构块 + 多行扫描** | `super({ needCache: true })`；在 `makeHtml` 里直接扫描 `||...||` 多行文本；`rule()` 返回 `{}`，完全靠 `makeHtml` 的内部正则定位 |
| `TapdHtmlTagPlugin` | **成对标签 + 原文直通** | `rule()` 返回 `/\[html\]([\s\S]*?)\[\/html\]/g`；用 `sentenceMakeFunc` 产出 `sign` 并缓存，实现"原文直接输出到预览区" |
| `TapdCheckListPlugin` | **仅使用 `afterMakeHtml` 后处理** | `rule()` 返回 `{}`，`makeHtml` 不动，仅在 `afterMakeHtml` 对已渲染 HTML 做字符替换 |

### 3.4 手把手：写一个 TAPD 风格的小标签插件

目标：把 `[tag]重要[/tag]` 渲染成一个高亮徽章。

```js
import ParagraphBase from '@/core/ParagraphBase';

export default class TagBadgePlugin extends ParagraphBase {
  static HOOK_NAME = 'tagBadge';

  constructor() {
    super({ needCache: true });
  }

  rule() {
    return { reg: /\[tag\]([\s\S]+?)\[\/tag\]/g };
  }

  makeHtml(html, sentenceMakeFunc) {
    return html.replace(this.RULE.reg, (whole, inner) => {
      const data = sentenceMakeFunc(inner);
      const htmlStr = `<span class="tag-badge" data-sign="${data.sign}" style="padding:2px 8px;background:#ffd666;border-radius:4px;">${data.html}</span>`;
      return this.pushCache(htmlStr, data.sign);
    });
  }
}

// 使用
new Cherry({
  id: 'markdown',
  engine: { customSyntax: { TagBadge: TagBadgePlugin } },
  value: '这是一段 [tag]重要[/tag] 的说明',
});
```

> 💡 **`pushCache` / `needCache` 做什么？**  
> `ParagraphBase` 带有缓存能力，开启 `needCache` 后，可用 `pushCache(html, sign)` 把渲染结果缓存，返回一个"占位符"参与后续流程，避免被下游 Hook 二次处理。TAPD 系列三个插件都用了这个能力。

---

## 四、如何使用 Cherry 内置的插件

### 4.1 通过 ESM 直接 import

```js
import Cherry from 'cherry-markdown';
import TapdTablePlugin from 'cherry-markdown/src/addons/advance/cherry-tapd-table-plugin';

new Cherry({
  engine: { customSyntax: { TapdTable: TapdTablePlugin } },
});
```

### 4.2 通过 `Cherry.plugins.*`（推荐）

```js
new Cherry({
  engine: {
    customSyntax: {
      TapdTable: Cherry.plugins.TapdTablePlugin,
    },
  },
});
```

目前已暴露：`TapdTablePlugin`、`TapdHtmlTagPlugin`、`TapdCheckListPlugin`、`EChartsCodeBlockEngine`。

### 4.3 通过 UMD / CDN（window.CherryXxxPlugin）

```html
<script src="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.core.js"></script>
<script src="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/addons/cherry-code-block-mermaid-plugin.js"></script>
<script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
<script>
  Cherry.usePlugin(window.CherryCodeBlockMermaidPlugin, { mermaid: window.mermaid });
  new Cherry({ id: 'markdown' });
</script>
```

> ⚠️ **完整版 vs Engine 版 vs Core 版的默认装载清单不同：**  
> - `cherry-markdown.js`（完整版）：默认已装 Mermaid、PlantUML、ECharts 表格  
> - `cherry-markdown.engine.js`（SSR 引擎版）：仅装 Mermaid  
> - `cherry-markdown.core.js`（核心版）：不装任何插件，需要自己 `usePlugin`  
>
> 详见 [构建产物介绍](构建产物介绍)。

---

## 五、常见问题

**Q1：`usePlugin` 之后插件没生效？**  
A：检查三件事：① 是否在 `new Cherry()` 之前调用；② 同一个插件类是否已被别处 `usePlugin` 过（`$cherry$mounted` 会短路后续调用）；③ 插件内部 `mergeWith` 的路径是否正确。

**Q2：install 式和 Hook 式可以在同一个插件里都用吗？**  
A：可以。你可以在 `static install` 里 `mergeWith` 到 `engine.customSyntax`，让插件既提供"一键挂载"，又实际走 Hook 式的 Markdown 语法扩展。

**Q3：插件内怎么拿到 cherry 实例？**  
A：
- install 式：`render(src, sign, $engine, language)` 里的 `$engine.$cherry` 就是实例（见 ECharts 插件）。
- Hook 式：构造函数会收到 `{ externals, config, globalConfig, cherry, needCache }`，直接 `this.cherry` 可用；此外 `this.$engine` 指向渲染引擎。

**Q4：Hook 式插件要在"某个内置 Hook 之前/之后"执行怎么办？**  
A：用 `customSyntax` 的完整对象写法，传 `before` 或 `after`。只有一个会生效，`before` 优先。

**Q5：想禁用内置 Hook？**  
A：`engine.syntax.<hookName> = false` 即可。注意：被用户 `customSyntax` 注册的自定义 Hook 不会被这个开关影响。

---

------

# Extensions (Plugin System)

> This page focuses on **Cherry's plugin mechanism**. If you only need:
> - To add a single Markdown syntax rule → see [Custom Syntax](自定义语法)
> - To add a single toolbar button → see [Customize Toolbar](调整工具栏)
>
> This page is about how to package capabilities into a **distributable plugin** that users can mount with a single `Cherry.usePlugin` call, and how Cherry's 7 built-in official plugins work.

## 1. Plugin Categories

There are 7 official plugins under `src/addons/`, falling into two completely different shapes:

| Shape | Contract | Registration | Mechanism | Typical Plugins |
| --- | --- | --- | --- | --- |
| ① **install-style** | `static install(cherryOptions, ...args)` | `Cherry.usePlugin(X, args)` | Mutates `Cherry.config.defaults` (e.g. inject into `codeBlock.customRenderer`) | Mermaid / PlantUML / ECharts (code block) / ECharts (table) |
| ② **Hook-style** | Extends `SyntaxBase` / `ParagraphBase`, exposes `static HOOK_NAME` | `new Cherry({ engine: { customSyntax: { Xxx: XxxClass } } })` | Registers a new Markdown syntax rule into HookCenter | TapdTable / TapdHtmlTag / TapdCheckList |

**Which one to pick:**
- Override a code-block language renderer, inject default configs, or inject externals → **install-style**
- Introduce a brand new Markdown syntax (e.g. `[xxx]...[/xxx]`) → **Hook-style**

---

## 2. install-style Plugins: `Cherry.usePlugin`

### 2.1 API

```js
Cherry.usePlugin(PluginClass, ...args);
```

Internally equivalent to:

```js
PluginClass.install(Cherry.config.defaults, ...args);
PluginClass.$cherry$mounted = true;
```

### 2.2 Three constraints

1. **Timing**: must be called **before** `new Cherry(...)`.  
2. **Idempotent**: a plugin class is mounted at most once (via `$cherry$mounted`).  
3. **Call via real Cherry subclass**, not the `CherryStatic` base.

### 2.3 Plugin contract

A typical install-style plugin merges itself into `cherryOptions`:

```js
import mergeWith from '@/utils/toolkit/mergeWith';

export default class MyCodeEngine {
  static install(cherryOptions, ...args) {
    mergeWith(cherryOptions, {
      engine: {
        syntax: {
          codeBlock: {
            customRenderer: { myLang: new MyCodeEngine(...args) },
          },
        },
      },
    });
  }
  render(src, sign, $engine, language) {
    return `<pre class="my-code">${src}</pre>`;
  }
}
```

### 2.4 Built-in install-style plugins

Cherry itself uses this API (`src/index.js`):

```js
Cherry.usePlugin(MermaidCodeEngine, { mermaid, mermaidAPI, theme: 'default', ... });
Cherry.usePlugin(PlantUMLCodeEngine, {});
Cherry.usePlugin(EChartsTableEngine);
```

The Engine build (`src/index.engine.js`) only mounts Mermaid, so PlantUML / ECharts need manual `usePlugin` in SSR.

### 2.5 Walkthrough: a "Hello" code-block plugin

```js
import mergeWith from '@/utils/toolkit/mergeWith';

class HelloCodeEngine {
  static TYPE = 'figure';
  static install(cherryOptions, options = {}) {
    mergeWith(cherryOptions, {
      engine: { syntax: { codeBlock: { customRenderer: { hello: new HelloCodeEngine(options) } } } },
    });
  }
  constructor(options) { this.bgColor = options.bgColor || '#f6f8fa'; }
  render(src) {
    return `<div style="padding:12px;border:1px solid #ddd;background:${this.bgColor};">👋 ${src}</div>`;
  }
}

Cherry.usePlugin(HelloCodeEngine, { bgColor: '#fef9e7' });
new Cherry({ id: 'markdown', value: '```hello\nworld\n```' });
```

---

## 3. Hook-style Plugins: `customSyntax`

### 3.1 Contract

Extend `SyntaxBase` / `ParagraphBase`, expose `static HOOK_NAME`, implement `rule()` and one of `makeHtml` / `beforeMakeHtml` / `afterMakeHtml`.

```js
import ParagraphBase from '@/core/ParagraphBase';

export default class MyBlockPlugin extends ParagraphBase {
  static HOOK_NAME = 'myBlock';
  constructor() { super({ needCache: true }); }
  rule() { return { reg: /\[my\]([\s\S]*?)\[\/my\]/g }; }
  makeHtml(html, sentenceMakeFunc) {
    return html.replace(this.RULE.reg, (whole, inner) => {
      const data = sentenceMakeFunc(inner);
      return `<div class="my-block" data-sign="${data.sign}">${data.html}</div>`;
    });
  }
}
```

### 3.2 Registration

```js
new Cherry({
  engine: {
    customSyntax: {
      MyBlock: MyBlockPlugin,
      // Or full form:
      // MyBlock: { syntaxClass: MyBlockPlugin, force: false, before: 'codeBlock' },
    },
  },
});
```

| Field | Type | Description |
| --- | --- | --- |
| `syntaxClass` | class | Required, the Hook class |
| `force` | boolean | Force overriding a built-in Hook with the same name |
| `before` | string | Run before a given Hook (takes precedence over `after`) |
| `after` | string | Run after a given Hook |

### 3.3 Built-in Hook-style plugins

Exposed via `Cherry.plugins.*`:

```js
new Cherry({
  engine: {
    customSyntax: {
      TapdTable:     Cherry.plugins.TapdTablePlugin,
      TapdHtmlTag:   Cherry.plugins.TapdHtmlTagPlugin,
      TapdCheckList: Cherry.plugins.TapdCheckListPlugin,
    },
  },
});
```

They represent three archetypes of Hook-style plugins:

| Plugin | Archetype | Key points |
| --- | --- | --- |
| `TapdTablePlugin` | **Block + multi-line scan** | `needCache: true`; scans `||...||` lines in `makeHtml`; `rule()` returns `{}` |
| `TapdHtmlTagPlugin` | **Paired tag + raw passthrough** | `rule()` returns the regex; uses `sentenceMakeFunc` + cache to passthrough raw HTML |
| `TapdCheckListPlugin` | **`afterMakeHtml` only** | `rule()` returns `{}`, only post-processes rendered HTML |

### 3.4 Walkthrough: a tag-badge plugin

```js
import ParagraphBase from '@/core/ParagraphBase';

export default class TagBadgePlugin extends ParagraphBase {
  static HOOK_NAME = 'tagBadge';
  constructor() { super({ needCache: true }); }
  rule() { return { reg: /\[tag\]([\s\S]+?)\[\/tag\]/g }; }
  makeHtml(html, sentenceMakeFunc) {
    return html.replace(this.RULE.reg, (whole, inner) => {
      const data = sentenceMakeFunc(inner);
      const str = `<span class="tag-badge" data-sign="${data.sign}" style="padding:2px 8px;background:#ffd666;border-radius:4px;">${data.html}</span>`;
      return this.pushCache(str, data.sign);
    });
  }
}

new Cherry({
  id: 'markdown',
  engine: { customSyntax: { TagBadge: TagBadgePlugin } },
  value: 'This is a [tag]important[/tag] note',
});
```

---

## 4. Using Built-in Plugins

### 4.1 ESM import

```js
import Cherry from 'cherry-markdown';
import TapdTablePlugin from 'cherry-markdown/src/addons/advance/cherry-tapd-table-plugin';

new Cherry({
  engine: { customSyntax: { TapdTable: TapdTablePlugin } },
});
```

### 4.2 Via `Cherry.plugins.*` (recommended)

```js
new Cherry({
  engine: {
    customSyntax: { TapdTable: Cherry.plugins.TapdTablePlugin },
  },
});
```

Currently exposed: `TapdTablePlugin`, `TapdHtmlTagPlugin`, `TapdCheckListPlugin`, `EChartsCodeBlockEngine`.

### 4.3 UMD / CDN

```html
<script src="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/cherry-markdown.core.js"></script>
<script src="https://cdn.jsdelivr.net/npm/cherry-markdown/dist/addons/cherry-code-block-mermaid-plugin.js"></script>
<script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
<script>
  Cherry.usePlugin(window.CherryCodeBlockMermaidPlugin, { mermaid: window.mermaid });
  new Cherry({ id: 'markdown' });
</script>
```

> ⚠️ **Default plugin set differs per build:** full build ships Mermaid + PlantUML + ECharts(table); engine build ships Mermaid only; core build ships nothing. See [构建产物介绍](构建产物介绍).

---

## 5. FAQ

**Q1: My plugin has no effect after `usePlugin`.**  
Check: ① did you call it before `new Cherry()`; ② has the same class already been mounted elsewhere (`$cherry$mounted`); ③ is the `mergeWith` path correct.

**Q2: Can a single plugin do both install-style and Hook-style?**  
Yes. Inside `static install` you can merge your class into `engine.customSyntax`, giving users a one-liner `usePlugin` entry that actually installs a Hook-style syntax.

**Q3: How to access the cherry instance inside a plugin?**  
- install-style: `render(src, sign, $engine, language)` → `$engine.$cherry` (see ECharts plugin).
- Hook-style: constructor receives `{ externals, config, globalConfig, cherry, needCache }`; use `this.cherry` directly; `this.$engine` is also available.

**Q4: How to run a Hook before/after a specific built-in Hook?**  
Use the full form of `customSyntax` with `before` or `after`. Only one takes effect; `before` wins.

**Q5: How to disable a built-in Hook?**  
Set `engine.syntax.<hookName> = false`. Note: custom Hooks registered via `customSyntax` are not affected by this switch.
