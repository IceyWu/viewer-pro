# ViewerPro

[English README](https://github.com/IceyWu/viewer-pro/blob/main/README.md) · [中文文档](https://github.com/IceyWu/viewer-pro/blob/main/README_CN.md) · [Docs / Demo](https://viewer-pro.netlify.app/)

A framework-agnostic image viewer for the web. It supports zoom, pan, rotation, fullscreen, on-demand thumbnail navigation, and customizable preview content and info panels.

框架无关的网页图片预览组件。支持缩放、拖拽、旋转、全屏、按需加载的缩略图导航，以及自定义预览和信息面板。

```sh
pnpm add viewer-pro
```

```ts
import { ViewerPro } from "viewer-pro";

const viewer = new ViewerPro({
  images: [
    {
      src: "https://picsum.photos/seed/120/1200/800",
      thumbnail: "https://picsum.photos/seed/120/240/160",
    },
  ],
});

viewer.open(0);
```

CSS 已随构建产物提供，无需单独导入。缩略图地址可选，省略时使用大图地址。组件卸载时调用 `viewer.destroy()`。

Styles are included in the build. If you omit the thumbnail URL, the thumbnail uses the full-size image URL. Call `viewer.destroy()` when the host component unmounts.

MIT · [Icey Wu](https://github.com/iceywu)
