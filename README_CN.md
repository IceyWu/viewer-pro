# ViewerPro

[English](README.md) · 简体中文

框架无关的网页图片预览组件，内置缩放、缩略图导航和可定制的信息面板。

[![npm](https://img.shields.io/npm/v/viewer-pro.svg)](https://www.npmjs.com/package/viewer-pro)
[![文档与演示](https://img.shields.io/badge/docs-demo-2563eb)](https://viewer-pro.netlify.app/)
![License: MIT](https://img.shields.io/npm/l/viewer-pro.svg)

## 特性

- **图片预览**：缩放、拖拽、旋转、切换、全屏和下载。
- **缩略图导航**：长列表只渲染可见区域附近的缩略图，并按需请求图片；预览面板变宽或变窄时会重算可见范围。
- **自定义渲染**：通过 `loadingNode`、`renderNode` 和 `infoRender` 自定义加载状态、预览内容和信息面板。
- **桌面和移动端**：支持深色、浅色和自动主题；可配置移动端工具栏、滑动手势和键盘快捷键。
- **渲染后端**：支持 `css`、`webgl` 和 `auto`，可按场景选择。
- **框架无关**：可在原生 JavaScript、React、Vue 和 Angular 中使用，提供 ESM、CJS 和 UMD。

## 安装

```sh
pnpm add viewer-pro
```

构建产物已包含样式，不需要额外导入 CSS。

## 快速上手

```ts
import { ViewerPro } from "viewer-pro";

const viewer = new ViewerPro({
  images: [
    {
      src: "https://picsum.photos/seed/120/1200/800",
      thumbnail: "https://picsum.photos/seed/120/240/160",
      title: "示例图片",
    },
  ],
});

viewer.open(0);
```

`src` 是大图，`thumbnail` 是可选的缩略图地址；没传时会使用 `src`。如果页面有多个入口，可调用 `init()` 绑定点击。组件卸载时调用 `destroy()`。

### 原生 HTML

```html
<button class="viewer-pro-item" type="button">预览图片</button>
<script src="https://unpkg.com/viewer-pro/dist/ViewerPro.js"></script>
<script>
  const viewer = new window.ViewerPro({
    images: [{ src: "https://picsum.photos/seed/120/1200/800" }],
  });
  viewer.init();
</script>
```

## API

| 方法 | 说明 |
| --- | --- |
| `open(index)` / `close()` | 打开或关闭预览；索引从 0 开始。 |
| `init()` | 给 `itemSelector` 匹配的元素绑定点击事件，默认 `.viewer-pro-item`。 |
| `addImages(images)` | 替换图片列表。 |
| `showThumbnails()` / `hideThumbnails()` / `toggleThumbnailNav()` | 控制缩略图条。 |
| `showInfoPanel()` / `hideInfoPanel()` / `toggleInfo()` | 控制信息面板。 |
| `setTheme(theme)` / `getTheme()` | 设置或读取主题。 |
| `setZoomConfig(config)` / `getZoomConfig()` | 设置或读取缩放配置。 |
| `getState()` / `onTransform(listener)` | 读取或订阅缩放、偏移、旋转及索引。监听方法返回取消订阅的函数。 |
| `notifyContentReady()` / `closeLoading()` | 控制自定义渲染时的就绪和加载状态。 |
| `destroy()` | 销毁实例；组件卸载时调用。 |

更多配置和在线示例见 [ViewerPro 文档](https://viewer-pro.netlify.app/)。

## 本地开发

```sh
pnpm install --frozen-lockfile
pnpm type-check
pnpm build
pnpm dev:playground
```

- `packages/core/`：ViewerPro 核心包（npm: `viewer-pro`）。
- `playground/`：Vue 3 和原生 HTML 示例。
- `docs/`：VitePress 文档站点，使用 `pnpm dev:docs` 启动。

## 许可证

MIT · [Icey Wu](https://github.com/iceywu)
