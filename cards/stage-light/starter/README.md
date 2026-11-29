# stage-light starter

8 秒、1920×1080、无声的最小确定性示例：两页纸板背景展开 → 三张纸卡依次立起 → 读行条扫过、逐张强调 → 纸卡退场、背景换景 → 关键纸卡在新地点重新立起。

| 文件 | 内容 |
|---|---|
| `index.html` | 根 composition、四层宿主、内联工程脚本（唯一 paused 主时间线 + `renderAt(t)`） |
| `style.css` | 纸卡、读行条、进度锚样式；思源黑体替换位写在文件头注释里 |
| `vendor/` | **不入库**，按下面命令现拷 |

## 准备 `vendor/`

需要 Node.js ≥ 22；渲染另需 FFmpeg。以下命令在本目录（`cards/stage-light/starter/`）执行，Windows 用 Git Bash 或 WSL：

```bash
npm i --prefix . --no-save "gsap@^3.14"
mkdir -p vendor/runtime vendor/stage-light
cp node_modules/gsap/dist/gsap.min.js vendor/runtime/
cp ../../../runtime/motion.js ../../../runtime/scene-binding.js vendor/runtime/
cp ../assets/stage-rig/stage-rig.js ../assets/stage-motion/stage-motion.js vendor/stage-light/
```

准备好后目录应为：

```text
vendor/runtime/gsap.min.js
vendor/runtime/motion.js
vendor/runtime/scene-binding.js
vendor/stage-light/stage-rig.js
vendor/stage-light/stage-motion.js
```

HyperFrames 不自带 GSAP，页面按上面顺序从本地加载，不引用 CDN。本例不用 `motionPath`，所以不拷 `MotionPathPlugin.min.js`；作品用到时从 `node_modules/gsap/dist/` 一并拷来，紧跟 `gsap.min.js` 加载。`node_modules/` 与 `vendor/` 都已在 `.gitignore` 中。

## 检查、截图、预览、渲染

```bash
npx hyperframes check                                                                 # lint、运行时、布局、动效、对比度
npx hyperframes snapshot --at 0,4,7.9 --no-end --describe false -o snapshots/main     # 起点 / 中点 / 终点前 0.1 s 三点截图
npx hyperframes snapshot --at 4,0,4 --no-end --describe false -o snapshots/seek       # 同一时刻首尾各取一次
npx hyperframes preview                                                               # 本地预览，可拖动时间轴
npx hyperframes render -o out/stage-light-starter.mp4                                 # 导出成片
```

- `check` 应为 0 错误、0 警告。
- `--describe false` 关闭远端视觉描述，保持纯本地不上传截图；`--no-end` 只抓指定时刻，不补片尾帧；`snapshot` 每次会清空目标目录顶层图片，多组截图请分开指定 `-o`。
- 确定性：`snapshots/seek/` 里两张 `at-4s` 截图应逐字节一致（`shasum snapshots/seek/*.png` 对比）。
- 在浏览器控制台可用 `__starter.seek(3.6)` 直接跳到任意时刻。

## 字体

页面默认用系统 `sans-serif`。机器上没有中文字体时，汉字会显示成方框。正式作品下载思源黑体（[Source Han Sans](https://github.com/adobe-fonts/source-han-sans)，SIL OFL 1.1）放到本目录 `fonts/`，按 `style.css` 文件头注释启用 `@font-face`。字体文件不入库。

## 改成自己的片子

1. 按 [分镜表](../stages/plan.md) 把每个动作挂到字词上，秒数用 `T('P012', '词')` 从 `timings.json` 查。
2. 纸卡只写 CSS 布局原位，动作只用 [MOTION.md](../MOTION.md) 里的动词。
3. 改完先 `check`，再做三点截图与重复 seek 对比，最后 `render`。
