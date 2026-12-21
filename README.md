# ViewerPro

English · [简体中文](README_CN.md)

A framework-agnostic image viewer for the web with zoom, thumbnail navigation, and a customizable info panel.

[![npm](https://img.shields.io/npm/v/viewer-pro.svg)](https://www.npmjs.com/package/viewer-pro)
[![Docs and demo](https://img.shields.io/badge/docs-demo-2563eb)](https://viewer-pro.netlify.app/)
![License: MIT](https://img.shields.io/npm/l/viewer-pro.svg)

## Features

- **Image controls**: Zoom, pan, rotate, navigate, go fullscreen, or download.
- **Thumbnail navigation**: Long lists render only the thumbnails around the visible area and load images on demand. The rendered range adjusts when the panel changes width.
- **Custom rendering**: Customize loading, preview content, and the info panel with `loadingNode`, `renderNode`, and `infoRender`.
- **Desktop and mobile**: Dark, light, and automatic themes, configurable mobile controls, swipe gestures, and keyboard shortcuts.
- **Rendering backends**: Choose `css`, `webgl`, or `auto` for your use case.
- **Framework-agnostic**: Use it with plain JavaScript, React, Vue, or Angular. Ships ESM, CJS, and UMD builds.

## Install

```sh
pnpm add viewer-pro
```

The build includes its styles. No separate CSS import is needed.

## Quick start

```ts
import { ViewerPro } from "viewer-pro";

const viewer = new ViewerPro({
  images: [
    {
      src: "https://picsum.photos/seed/120/1200/800",
      thumbnail: "https://picsum.photos/seed/120/240/160",
      title: "Example image",
    },
  ],
});

viewer.open(0);
```

Use `src` for the full-size image and optionally supply a separate `thumbnail`. If omitted, the thumbnail uses `src`. Call `init()` to bind multiple page elements, and `destroy()` when unmounting.

### Plain HTML

```html
<button class="viewer-pro-item" type="button">Preview image</button>
<script src="https://unpkg.com/viewer-pro/dist/ViewerPro.js"></script>
<script>
  const viewer = new window.ViewerPro({
    images: [{ src: "https://picsum.photos/seed/120/1200/800" }],
  });
  viewer.init();
</script>
```

## API

| Method | Description |
| --- | --- |
| `open(index)` / `close()` | Open or close the viewer. Indexes are zero-based. |
| `init()` | Bind click handlers to elements matching `itemSelector` (default: `.viewer-pro-item`). |
| `addImages(images)` | Replace the image list. |
| `showThumbnails()` / `hideThumbnails()` / `toggleThumbnailNav()` | Control the thumbnail strip. |
| `showInfoPanel()` / `hideInfoPanel()` / `toggleInfo()` | Control the info panel. |
| `setTheme(theme)` / `getTheme()` | Set or read the theme. |
| `setZoomConfig(config)` / `getZoomConfig()` | Set or read the zoom configuration. |
| `getState()` / `onTransform(listener)` | Read or subscribe to zoom, offset, rotation, and index. The listener method returns an unsubscribe function. |
| `notifyContentReady()` / `closeLoading()` | Signal content readiness or dismiss the loading state when using custom rendering. |
| `destroy()` | Dispose of the instance on unmount. |

See the [ViewerPro documentation](https://viewer-pro.netlify.app/) for all options and live examples.

## Local development

```sh
pnpm install --frozen-lockfile
pnpm type-check
pnpm build
pnpm dev:playground
```

- `packages/core/`：ViewerPro core package (npm: `viewer-pro`).
- `playground/`：Vue 3 and plain HTML examples.
- `docs/`：VitePress documentation site. Run `pnpm dev:docs` to start it.

## License

MIT · [Icey Wu](https://github.com/iceywu)
