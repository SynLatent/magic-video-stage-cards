# 第 4 步 · 代码：挂在唯一主时间线上的确定性动画

代码只做一件事：把分镜表一字不差地变成画面，并且**无论正放、倒放还是随便拖进度条，画面都完全一致**。这就是告别「抽卡」的关键。

- 输入：批准的分镜表、`timings.json`（路线 A）或镜头节拍表（路线 B）、已批准的图片 / 音频资产。
- 产物（工作区）：一个 HyperFrames 工程目录：`index.html`、`style.css`、`vendor/`、`fonts/`、`media/`。
- 起步：从所选卡的 starter 复制一份——[stage-light starter](../../../cards/stage-light/starter/README.md)、[history-map starter](../../../cards/history-map/starter/README.md)。

## 本仓接线

| 要用的 | 从哪里拷 | 拷到工程 |
|---|---|---|
| GSAP 主时间线 | `npm i --prefix . --no-save "gsap@^3.14"` → `node_modules/gsap/dist/gsap.min.js`（用 `motionPath` 时再加 `MotionPathPlugin.min.js`） | `vendor/runtime/` |
| 动作运行时、hf-seek 绑定 | 本仓 [`runtime/motion.js`、`runtime/scene-binding.js`](../../../runtime/README.md) | `vendor/runtime/` |
| stage-light 背景与动作包 | [`cards/stage-light/assets/`](../../../cards/stage-light/MOTION.md) 下的 `stage-rig.js`、`stage-motion.js` | `vendor/stage-light/` |
| history-map 地图桌与纸牌 | [`cards/history-map/assets/`](../../../cards/history-map/GUIDE.md) 下的 `world/`、`plates/` 整目录；另需 `three@0.160.0` 的 `build/three.min.js` | `vendor/history-map/`、`vendor/runtime/` |
| 中文字体 | 思源黑体（SIL OFL 1.1，自行下载） | `fonts/` |

HyperFrames 不自带 GSAP；所有脚本、字体、图片、音频都从工程本地加载，不用 CDN。

## 提示词（复制后替换 {…}）

```text
你是一位资深创意动效工程师，使用 HyperFrames（HTML + GSAP）制作视频。

【所选卡片与路线】：
- 路线 A · stage-light（口播讲解）：HTML / CSS / SVG + runtime/motion.js + stage-rig.js / stage-motion.js，文档见 cards/stage-light/GUIDE.md、MOTION.md。
- 路线 B · history-map（默认无旁白无字幕）：three@0.160.0 WebGL 地图桌 world + DOM 纸牌 plates，文档见 cards/history-map/GUIDE.md。
- 或纯 HyperFrames 自定义视觉（配合 references/05-styles.md）。
本次采用：{stage-light（路线 A） / history-map（路线 B） / 纯 HyperFrames}

【输入材料】：
- 路线 A：逐行分镜表（带锚点、A/B 段、触发词、阅读保护窗口）+ 字词级时间戳 timings.json（按 P### 分段，含 start / end 秒数）；
- 路线 B：镜头表（ANIMATION_PLAN.md）+ 镜头节拍表（含牌面原文与 from / to 秒数）；
- 已批准的本地图片 / 纸片 / 音频资产清单（文件路径、尺寸、出处与许可）。

【画幅】：{例如：1920×1080，30 fps}

【工程规范】：
1. 本地资产与渲染：画面由 HTML / CSS / 内联 SVG、WebGL（如 history-map 的 three@0.160.0）和已批准的本地图片组成，不依赖外部在线资源与 CDN，字体、脚本与媒体全部放在本地工程里。
2. 唯一主时间线：全片只有一个暂停状态的 Master Timeline（GSAP timeline，paused: true），内联注册到 window.__timelines["<composition-id>"]，由框架负责驱动播放进度；按 t 求值的模块接到 hf-seek。
   - 禁止使用 CSS transition、自动播放的 CSS animation、setTimeout / setInterval、requestAnimationFrame 自行计时。
3. 时间查表不猜秒数：路线 A 通过"锚点 + 字词"查 timings.json 得到时间，例如 T('P012', '读行条') + 0.1；路线 B 按镜头节拍表的秒数直接写进镜头 / 纸牌参数。
4. 保证确定性：正放、倒放、随机 seek 画面完全一致。
   - 不使用 Math.random()、Date.now()；需要随机效果时使用固定种子的伪随机。
   - 同一属性的两段动画不要在时间上重叠；用 fromTo 写清楚起点和终点（同目标后续段设 immediateRender: false），任何时刻跳进来都能算出正确状态。
5. 分层清楚：background / stage / overlay / text / captions 各自一层（data-hf-layer），互不遮挡。history-map 的画布挂在 stage，中文纸牌挂在 text，默认不开 captions。
6. 遵守分镜里的阅读保护窗口：文字卡读完后至少稳定 1.5 秒才允许下一个动作。
7. 音频（如有配音、背景音乐、音效）交给框架的音轨元素播放（<audio id data-start>），不在脚本里手动 play()；无声地图片可不挂音轨。

【输出要求】：
- 按 Scene / 镜头拆分代码结构，并说明如何从 starter/ 目录接入 vendor/。
- 每个 Scene / 镜头写完后自检：从起点、中点、终点前 0.1 秒分别 seek 截图（npx hyperframes snapshot --at … --no-end --describe false -o snapshots/s01），确认画面正确且重复 seek 逐字节一致。
- 列出你无法按分镜实现的地方和原因，不要擅自改分镜。
```

## 六条确定性硬规

1. **唯一 paused Master Timeline**：`gsap.timeline({ paused: true })`，键名等于根 `data-composition-id`，在内联 `<script>` 里注册（`check` 的静态检查只认 HTML 内联脚本）。异步准备（字体、纹理）完成后再注册，不提前注册空时间线。
2. **禁自走时钟**：禁 CSS transition / animation、`setTimeout` / `setInterval`、`requestAnimationFrame`、`Math.random`、`Date.now`、`repeat: -1`；不调用 `tl.play()`。
3. **时间查表**：秒数来自 `T('P012', '词')`（路线 A）或镜头节拍表（路线 B），代码里几乎不出现写死的秒数。
4. **纯本地资源**：脚本、字体、图片、音频都在工程目录；渲染时不联网。
5. **分层不打架**：五层各司其职；第 3 层不独立承载信息；文字读完后至少稳定 1.5 s。
6. **三点 seek 自检后再渲染**：每个 Scene 起点、中点、终点前 0.1 s 截图正确，重复 seek 同一时刻结果一致，`check` 0 错误，然后才 `render`。

## 按字词查时间

把 `timings.json` 原样内联进页面（同步读取，不在渲染时 fetch），建议压成单行或每段一行，避免缩进展开把 `index.html` 撑破 300 行触发 HyperFrames 行数警告；再用 `T()` 查：

```html
<script type="application/json" id="timings">{ …timings.json 原文… }</script>
<script>
  var TIMINGS = JSON.parse(document.getElementById("timings").textContent);
  // T('P012', '读行条')：第 1 次出现时的开始秒数；T('P012', '读行条', 2, 'end')：第 2 次出现时的结束秒数。
  function T(anchor, word, n, edge) {
    var seg = TIMINGS.segments[anchor];
    if (!seg) throw new Error("timings: 没有锚点 " + anchor);
    var text = "", owner = [];
    seg.words.forEach(function (w, i) { for (var k = 0; k < w.text.length; k += 1) owner.push(i); text += w.text; });
    var at = -1;
    for (var c = 0; c < (n || 1); c += 1) {
      at = text.indexOf(word, at + 1);
      if (at < 0) throw new Error("timings: " + anchor + " 里没有第 " + (n || 1) + " 个「" + word + "」");
    }
    return edge === "end" ? seg.words[owner[at + word.length - 1]].end : seg.words[owner[at]].start;
  }
</script>
```

查不到就直接报错，不回退到猜测的秒数。

## 两种驱动怎么共存

- **普通补间**（屏幕文字、读行条、HUD、图解描边）：直接写在主时间线上。同一目标的多段 `fromTo`，只有最早一段用默认 `immediateRender`，其余写 `immediateRender: false`。
- **按 t 求值的模块**（stage-light 的背景与动作、history-map 的地图桌与纸牌）：写成 `renderAt(t)` / `apply(t)`，接到 HyperFrames 每帧派发的 `hf-seek`。stage-light 用 `HarnessScene.bindScene({ duration, ready, renderAt })`；history-map 在 `hf-seek` 里先 `timeline.totalTime(t, true)` 再 `apply(t)`，用 `event.detail.waitUntil` 告诉宿主何时可以取帧。
- 关键状态不放在 `onUpdate` / `onComplete` 回调里；随机 seek 和多进程渲染可能跳过回调。

## 自检命令

在工程目录执行：

```bash
npx hyperframes check                                  # lint、运行时、布局、动效、对比度；0 错误再往下
npx hyperframes snapshot --at 12.0,15.5,18.9 --no-end --describe false -o snapshots/s01      # 某个 Scene 的起点 / 中点 / 终点前 0.1 s
npx hyperframes snapshot --at 15.5,0,15.5 --no-end --describe false -o snapshots/seek        # 同一时刻首尾各取一次，两帧应逐字节一致
npx hyperframes preview                                # 本地预览，拖动时间轴连续看
```

`--describe false` 关闭远端视觉描述，保持纯本地不上传截图；`--no-end` 仅抓指定时刻、不补片尾帧；`snapshot` 每次会清空目标目录顶层图片，逐 Scene 检查应各自指定 `-o` 目录。重复 seek 若出现肉眼难辨的极小哈希差异（如圆角抗锯齿抖动几十像素），先用像素差分图定位变动区域，改为直角或实色底后重验。

截图检查不能代替连续观看：写完先在 `preview` 里完整看一遍、听一遍。

## 第 5 步 · 渲染导出

代码写好、自检通过、作者看过完整草稿后，直接用 HyperFrames 导出：在本地用无头 Chrome 逐帧截图，再由 FFmpeg 缝合成视频。

```bash
npx hyperframes render -o out/<片名>.mp4
```

- 需要 Node.js ≥ 22 与 FFmpeg（`npx hyperframes doctor` 可查环境）。
- 片长以根元素 `data-duration` 为准。
- 渲染前确认工程不访问网络；渲染后核对画幅、时长、字体、音轨数量。
- 换风格不改代码骨架，见 [05-styles.md](05-styles.md)。
