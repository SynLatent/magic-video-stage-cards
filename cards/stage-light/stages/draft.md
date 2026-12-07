# stage-light · 代码阶段

工程规范与提示词见 [04-code.md](../../../skills/code-video/references/04-code.md)；从 [starter/](../starter/README.md) 起步最快。

## 机制与实现

- 背景：`HarnessStageRig.createBackdrop({ mount, panels: 2, horizon, skins })`，只用 `unfold` / `refold` / `fold`。
- 前景：`HarnessMotion.create({ card: 'stage-light' })`，物体的出现、退场、强调、移动、落定、换场与归位只用 [MOTION.md](../MOTION.md) 里的动作。
- `renderAt(t)` 里先 `backdrop.apply(t)` 再 `motion.apply(t)`；用 `HarnessScene.bindScene({ start: 0, duration, ready: document.fonts.ready, renderAt })` 接到 `hf-seek`。
- 屏幕文字、读行条、进度锚挂在唯一 paused GSAP 主时间线上，内联注册到 `window.__timelines["<composition-id>"]`；这条时间线不再交给 `bindScene`。
- 所有 `at` 都来自字词时间戳 `T('P012', '词')`，代码里几乎不出现写死的秒数。

## 资源闭包与字体

- 工程本地只放：`vendor/runtime/gsap.min.js`、`vendor/runtime/motion.js`、`vendor/runtime/scene-binding.js`、`vendor/stage-light/stage-rig.js`、`vendor/stage-light/stage-motion.js`、`fonts/` 下的思源黑体与已批准的图片 / 音轨。不联网、不用 CDN。
- `@font-face` 指向本地字体文件，`font-display: block`，`document.fonts.ready` 就绪后才首次求值。
- 固定 1920×1080；读行条不遮挡仍需阅读的信息。

## 自检

- `npx hyperframes check` 0 错误；同一目标多段 `fromTo` 只有最早一段用默认 `immediateRender`。
- 每个 Scene 起点、中点、终点前 0.1 s 三点截图：`npx hyperframes snapshot --at <起>,<中>,<终-0.1> --no-end --describe false -o snapshots/s01`（关闭远端视觉描述，逐场使用独立 `-o` 目录）。
- 确定性：`npx hyperframes snapshot --at <t>,0,<t> --no-end --describe false -o snapshots/seek`，首尾两帧逐字节一致。
- 声音：只为结构重击与关键时刻配音效（如换景折叠落定）；音轨用 `<audio id data-start>` 放进工程，由框架播放。
- 不改 `stage-rig.js` / `stage-motion.js` 底层几何与动作实现，不依赖未授权在线图库或在线音频生成；分镜获批的本地插画 / 角色图照常放进 `media/` 接入。
