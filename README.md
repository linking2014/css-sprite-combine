# CSS Sprite Combine

[简体中文](README.zh-CN.md) · [Open the online tool](https://linking2014.github.io/css-sprite-combine/)

Combine a sequence of images into a single horizontal CSS sprite sheet. Preview the frame animation in your browser and copy ready-to-use component code for Vue 3 or WeChat Mini Programs (MPX).

## Features

- **Sprite sheet assembly** — Drag and drop images or select them from your device. The tool sorts filenames in natural order, so `frame_2.png` comes before `frame_10.png`.
- **Live preview** — Play the resulting animation in the browser using CSS `steps()`.
- **Code generation** — Copy a Vue or MPX snippet with the current animation settings.
- **PNG export** — Use the standard canvas export for typical image sizes. For very wide sprite sheets, the streaming export reads pixels row by row and uses `CompressionStream` to encode the PNG without allocating a full-size canvas.

## Quick start

### 1. Start a local server

Serve the repository over HTTP rather than opening `index.html` directly, so the browser can fetch the Vue single-file component. From the repository root, run either command:

```bash
npx serve .
# or
python3 -m http.server 8080
```

Open the local URL printed by the server. The Python command above uses `http://localhost:8080/`.

### 2. Create a sprite sheet

1. Prepare your frame images. Every frame must have the same width and height.
2. Use numbered filenames such as `frame_01.png` and `frame_02.png` to control playback order.
3. Drag the images onto the page or select them with the file picker.
4. Check the preview and click **Download PNG (下载 PNG)**.

### 3. Host the sprite sheet

Upload the exported PNG to a CDN or cloud storage and copy its HTTPS URL. WeChat Mini Programs require an HTTPS URL and do not support local paths or Blob URLs.

### 4. Copy the animation code

Adjust the settings in **Frame animation preview (帧动画预览)**. Click **Copy Vue code (复制 Vue 代码)** or **Copy MPX code (复制 MPX 代码)**, paste the snippet into your project, and set `url` to your hosted sprite sheet URL.

## Tool interface

| Section | What you can do |
| --- | --- |
| Upload images | Drag and drop images or open the file picker. The tool accepts `image/*`. |
| Selected files | Check the filename order before exporting. |
| Preview and export | Preview the sprite sheet, download a PNG, use streaming export, or clear the selection. |
| Frame animation preview | Play the Vue 3 preview, change animation settings, and copy the component code. |

Images with mismatched dimensions are rejected. Frames are arranged left to right with no gaps.

## Animation component API

The components use CSS `background-position` and `steps()` to display successive frames.

### Props

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `String` | `''` | Sprite sheet URL. Required. |
| `width` | `Number` or `String` | `0` | Width of a single frame. |
| `height` | `Number` or `String` | `0` | Height of a single frame. |
| `count` | `Number` or `String` | `0` | Total number of frames. |
| `duration` | `Number` or `String` | `0` | Duration of one animation cycle in seconds. |
| `loop` | `String` or `Number` | `'infinite'` | Number of cycles, or `'infinite'` for continuous playback. |
| `reverse` | `Boolean` | `false` | Play frames in reverse order. |
| `pause` | `Boolean` | `false` | Pause playback. |
| `unit` | `String` | Vue: `'px'`, MPX: `'rpx'` | Frame size unit. Both components support `px`, `vmin`, and `rpx`. Vue approximates `rpx` using `vmin`. |
| `pointerEvents` | `String` | `'auto'` | CSS `pointer-events` value. |

### Events

| Event | When it fires | Payload |
| --- | --- | --- |
| `animend` | Playback finishes. | `{ data: number }` |
| `animiteration` | An animation cycle completes and playback continues. | `{ data: number }` with the completed cycle count. |

In MPX templates, bind these events with `bind:animend` and `bind:animiteration`.

## Vue 3 integration

Copy [v-anim-frame.vue](v-anim-frame-2/v-anim-frame.vue) into your project and import it in the component where you want to play the animation.

```vue
<template>
  <anim-frame
    url="https://example.com/sprite.png"
    :width="100"
    :height="100"
    :count="10"
    :duration="1"
    loop="infinite"
    :reverse="false"
    :pause="false"
    unit="px"
    pointerEvents="auto"
    @animend="onAnimEnd"
    @animiteration="onAnimIteration"
  />
</template>

<script setup>
import AnimFrame from '@/components/v-anim-frame.vue'

function onAnimEnd(event) {
  console.log('Animation ended', event)
}

function onAnimIteration(event) {
  console.log('Cycle completed', event.data)
}
</script>
```

## WeChat Mini Program (MPX) integration

Use [v-anim-frame-3.mpx](v-anim-frame-2/v-anim-frame-3.mpx), which fixes reverse playback and animation restart issues from v2.

1. Copy `v-anim-frame-3.mpx` and [vmin.wxs](v-anim-frame-2/vmin.wxs) into your Mini Program's component directory.
2. Register the component in your page configuration.

   ```json
   {
     "usingComponents": {
       "v-anim-frame-3": "/components/v-anim-frame-3/v-anim-frame-3"
     }
   }
   ```

3. Add the component to your template.

   ```html
   <v-anim-frame-3
     url="https://example.com/sprite.png"
     width="100"
     height="100"
     count="10"
     duration="1"
     loop="infinite"
     reverse="{{false}}"
     pause="{{false}}"
     unit="rpx"
     pointerEvents="auto"
     bind:animiteration="onAnimIteration"
     bind:animend="onAnimEnd"
   />
   ```

Use an HTTPS image URL in your Mini Program (local paths and Blob URLs are not supported), and prefer `rpx` for frame dimensions to reduce jitter across devices.

## How it works

```text
┌─────────┬─────────┬─────────┬─────────┐
│ Frame 1 │ Frame 2 │ Frame 3 │ Frame 4 │
└─────────┴─────────┴─────────┴─────────┘
```

The component displays a viewport the size of one frame. During forward playback, `background-position-x` moves from `0` to `-(width × (count - 1))`. For a sprite sheet with multiple frames, `steps(count - 1)` snaps the movement to whole frames.

## Browser compatibility

| Feature | Requirement |
| --- | --- |
| Upload, canvas preview, and download | A modern browser. |
| Vue 3 preview | Network access to load Vue and `vue3-sfc-loader` from a CDN. |
| PNG streaming export | A browser with `CompressionStream` support, such as Chrome 80+, Edge 80+, or Safari 16.4+. |

## Troubleshooting

- **The preview fails when I open the HTML file directly.** Start a local HTTP server so the browser isn't blocked by CORS when fetching the `.vue` component.
- **The tool rejects my images.** Crop or resize all frames to the same dimensions, then upload them again.
- **The animation is too fast or too slow.** Adjust `duration`, which controls the length of one cycle. For example, set `duration` to `1` for 10 frames at roughly 0.1 seconds per frame.
- **The animation jitters in a Mini Program.** Try `unit="rpx"` and use sprite frames with integer pixel dimensions.

## Project structure

```text
css-sprite-combine/
├── index.html                # Main tool (single-file, zero-build, GitHub Pages entry point)
├── css_sprite_combine.html   # Redirect for older links
└── v-anim-frame-2/
    ├── v-anim-frame.vue      # Vue 3 animation component
    ├── v-anim-frame-3.mpx    # Recommended MPX animation component
    ├── v-anim-frame-2.mpx    # Legacy MPX component
    ├── v-anim-frame-2.js     # Legacy component logic
    ├── v-anim-frame-3 修复版.mpx
    ├── vmin.wxs              # Mini Program unit conversion helper
    └── readme.md             # Component notes
```

## License

MIT
