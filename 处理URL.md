# 处理URL（urlProcessor）

> 本篇 wiki 适用于 **0.8.43** 及以上版本；异步能力需 **0.8.58** 及以上版本

Cherry 提供了全局的 URL 处理器 `urlProcessor`，用于在渲染 **图片、音频、视频、自动链接、超链接** 之前统一改写它们的 URL。常见用途包括：资源上传后替换为 CDN 地址、为超链接追加来源参数、将图片走压缩服务等。

## 目录
- [功能介绍](#功能介绍)
- [参数说明](#参数说明)
- [同步用法](#同步用法)
- [异步用法](#异步用法)
- [典型场景](#典型场景)
    - [场景一：资源上传后替换 URL](#场景一资源上传后替换-url)
    - [场景二：超链接追加来源参数](#场景二超链接追加来源参数)
    - [场景三：图片走压缩 CDN](#场景三图片走压缩-cdn)
- [动态注册](#动态注册)
- [相关链接](#相关链接)

-----

## 功能介绍

当 markdown 中出现以下几类元素时，Cherry 会在渲染前将对应的 URL 交给 `urlProcessor` 做一次统一加工：

- `![alt](...)` 图片
- `!audio[...](...)` 音频
- `!video[...](...)` 视频
- `<http://...>` 自动链接（autolink）
- `[text](...)` 超链接（link）

你可以在同步或异步模式下返回新的 URL，Cherry 会用返回值替代原始 URL 进行渲染。

-----

## 参数说明

`urlProcessor(url, srcType, callback?)`

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| url | `string` | 原始 URL |
| srcType | `'image' \| 'audio' \| 'video' \| 'autolink' \| 'link'` | URL 的来源类型 |
| callback | `(newUrl: string) => void` | **仅异步模式使用**，调用它以返回处理后的 URL |

**返回值约定：**
- **同步模式**：直接 `return` 处理后的 URL 字符串
- **异步模式**：函数内 `return false`，并在稍后通过 `callback(newUrl)` 返回最终 URL

-----

## 同步用法

```javascript
new Cherry({
    id: 'markdown-container',
    value: '## hello world',
    callback: {
        /**
         * 全局的URL处理器（同步）
         * @param {string} url 来源url
         * @param {'image'|'audio'|'video'|'autolink'|'link'} srcType 来源类型
         * @returns {string} 处理后的url
         */
        urlProcessor: (url, srcType) => url,
    },
});
```

在这个例子中，我们在 `callback` 中定义了 `urlProcessor`，当 markdown 中存在图片、音频、视频、自动链接、超链接时，Cherry 会调用 `urlProcessor` 对 URL 进行处理。

-----

## 异步用法

> 异步仅在 **v0.8.58** 及以上版本才支持

当 URL 处理依赖网络请求（例如需要先把本地资源上传到服务器）时，可以使用异步模式：**函数内 `return false`，并通过第三个参数 `callback` 回传最终 URL**。

```javascript
new Cherry({
    id: 'markdown-container',
    value: '## hello world',
    callback: {
        /**
         * 全局的URL处理器（异步）
         * @param {string} url 来源url
         * @param {'image'|'audio'|'video'|'autolink'|'link'} srcType 来源类型
         * @param {(newUrl: string) => void} callback 异步回调
         */
        urlProcessor: (url, srcType, callback) => {
            setTimeout(() => {
                callback(`https://${url}`);
            }, 1000);
            return false; // 告诉 cherry 走异步流程
        },
    },
});
```

-----

## 典型场景

### 场景一：资源上传后替换 URL

将 markdown 中引用的本地图片/音频/视频资源上传到对象存储，再用返回的 URL 替换原链接。

```javascript
urlProcessor: (url, srcType, callback) => {
    if (srcType === 'image' || srcType === 'audio' || srcType === 'video') {
        uploadToCDN(url).then((cdnUrl) => {
            callback(cdnUrl);
        });
        return false;
    }
    return url;
},
```

### 场景二：超链接追加来源参数

给所有超链接追加 `?from=xxx`，便于统计点击来源。

```javascript
urlProcessor: (url, srcType) => {
    if (srcType === 'link' || srcType === 'autolink') {
        const sep = url.includes('?') ? '&' : '?';
        return `${url}${sep}from=cherry-wiki`;
    }
    return url;
},
```

### 场景三：图片走压缩 CDN

把图片 URL 替换为经过压缩/缩放的 CDN URL，节省流量，搭配 `cherry.previewer.lazyLoadImg` 懒加载配置效果更好。

```javascript
urlProcessor: (url, srcType) => {
    if (srcType === 'image') {
        return `${url}?x-oss-process=image/resize,w_800/quality,q_80`;
    }
    return url;
},
```

> 关于懒加载的详细配置，请参见 [图片懒加载](https://github.com/Tencent/cherry-markdown/wiki/%E5%9B%BE%E7%89%87%E6%87%92%E5%8A%A0%E8%BD%BD)。

-----

## 动态注册

除了在初始化时通过 `callback` 配置外，`urlProcessor` 也支持通过 `cherry.on` 动态注册：

```javascript
const cherry = new Cherry({ id: 'markdown-container', value: '## hello world' });

cherry.on('urlProcessor', function (url, srcType) {
    if (srcType === 'image') {
        return `${url}?x-oss-process=image/resize,w_800`;
    }
    return url;
});
```

需要解绑时，使用 `cherry.off('urlProcessor', fn)` 即可。

-----

## 相关链接

- [事件 & 回调 - urlProcessor](事件&回调#urlprocessor-解析url)
- [图片懒加载](图片懒加载)
- [配置图片文件上传和自定义视频渲染](配置图片文件上传和自定义视频渲染)