---
name: code-video
description: 用 HyperFrames + GSAP 写确定性代码视频的五道工序指引：调研 → 文案配音 → 分镜 → 代码 → 渲染。选题是概念、流程、分类讲解时用纸艺舞台卡 stage-light；历史战役、地理局势演变时用三维地图桌卡 history-map；要自定义视觉或给同一骨架换风格时走纯 HyperFrames 加换皮模板。用户要做讲解动画、科普短视频、历史地图视频、剪纸舞台剧、代码驱动视频，或提到 stage-light、history-map、HyperFrames 视频、逐字稿对齐、分镜表、风格换皮时使用。
---

# code-video：五道工序做确定性代码视频

一支片子 = 一个 HyperFrames 工程（`index.html` + 本地 `vendor/`），画面挂在唯一 paused 主时间线上，任意 seek 结果一致。全程只用 `npx hyperframes` 命令，不依赖其他专有 CLI。

卡片、运行时和示例都在本仓：`cards/`、`runtime/`。只装了本 Skill 时，先把 [magic-video-stage-cards](https://github.com/SynLatent/magic-video-stage-cards) 仓库克隆到工作区。

## 1. 先选卡

| 选题 | 用什么 | 先读 |
|---|---|---|
| 概念、流程、分类、对比讲解（口播驱动） | `cards/stage-light/` 纸艺舞台 | [GUIDE](../../cards/stage-light/GUIDE.md) → [MOTION](../../cards/stage-light/MOTION.md) → [starter](../../cards/stage-light/starter/README.md) |
| 历史战役、整场战争、地理局势演变 | `cards/history-map/` 地图桌 | [GUIDE](../../cards/history-map/GUIDE.md) → [starter](../../cards/history-map/starter/README.md) |
| 自定义视觉，或同一骨架换风格 | 纯 HyperFrames | [05-styles.md](references/05-styles.md) + [04-code.md](references/04-code.md) |

拿不准时问作者一句；不要两张卡混用。

## 2. 五道工序

每一步在作品工作区落一个文件，下一步只读上一步锁定的产物。

| 步 | 输入 | 工作区产物 | 参考 |
|---|---|---|---|
| ① 调研 | 选题、观众、参考资料 | `research.md`：事实核验卷宗、核心比喻表、素材可供性清单、待人工确认（history-map 用事实表 + 史实底线表） | [01-research.md](references/01-research.md) |
| ② 文案配音 | `research.md` | **路线 A**（stage-light / 讲解）：`script.md` 口播逐字稿，每段 `<!-- P001 -->` 锚点 → 配音 `media/voice.wav` → 字词对齐 `timings.json`<br>**路线 B**（history-map）：`script.md` 牌面文案 + 镜头节拍表，默认无旁白、无字幕；可选配音后改走 A 的对齐 | [02-script.md](references/02-script.md) |
| ③ 分镜 | 锁定的 `script.md`、`timings.json` 或节拍表 | `storyboard.md`：逐行分镜表（A/B 段、触发词、阅读窗口）+ 资产需求单 | [03-storyboard.md](references/03-storyboard.md) |
| ④ 代码 | 批准的分镜、时间数据、批准的资产 | 工程目录：`index.html`、`style.css`、`vendor/`、`fonts/`、`media/` | [04-code.md](references/04-code.md) |
| ⑤ 渲染 | 自检通过的工程 | `out/<片名>.mp4`（`npx hyperframes render`） | [04-code.md](references/04-code.md) 末节「渲染导出」 |

风格换皮不是独立工序：骨架在 ③④ 定稳后，按 [05-styles.md](references/05-styles.md) 只换皮。

## 3. 三道人工门

不过门不往下走；门上的决定只由作者做，不替作者拍板。

1. **调研事实确认**（① → ②）：作者确认事实卷宗（history-map 含两张史料表）和「待人工确认」里的每一条。
2. **文案 / 牌面锁稿**（② → ③）：作者锁定逐字稿或牌面文案。锁稿后才配音；锚点编号定了不再改。
3. **分镜与资产需求单批准**（③ → ④）：作者批准分镜表和资产需求单；具象角色、插画、地图纸片优先走生图批准进 `media/`，环境无生图工具时停在本门交出完整生图提示词，不静默降级成简陋几何块凑数。

## 4. 确定性工程硬规

1. **唯一 paused Master Timeline**：`gsap.timeline({ paused: true })`，内联注册到 `window.__timelines["<data-composition-id>"]`；异步准备完成后再注册。按 t 求值的模块（stage-light 背景与动作、history-map 地图与纸牌）接 `hf-seek`，不另建第二条注册时间线。
2. **禁自走时钟**：不用 CSS transition / animation、`setTimeout` / `setInterval`、`requestAnimationFrame`、`Math.random`、`Date.now`；随机用固定种子。
3. **时间查表**：秒数从字词时间戳 `T('P012', '词')`（路线 A）或镜头节拍表（路线 B）取，不凭空写秒数。
4. **纯本地资源**：GSAP、three、卡内资产、字体、图片、音频全部拷进工程；不用 CDN，渲染不联网。
5. **分层不打架**：`background` / `stage` / `overlay` / `text` / `captions` 五层各司其职；任何文字读完后至少稳定 1.5 s 再变化。
6. **三点 seek 自检后再渲染**：每个 Scene 起点、中点、终点前 0.1 s 用 `npx hyperframes snapshot --at … --no-end --describe false -o snapshots/s01` 截图正确，同一时刻重复 seek 帧一致，`npx hyperframes check` 0 错误，然后才 `npx hyperframes render`。

## 5. 常用命令

在工程目录执行：

```bash
npx hyperframes check                        # 静态检查 + 浏览器运行时、布局、动效、对比度
npx hyperframes snapshot --at 0,4,7.9 --no-end --describe false -o snapshots/s01   # 只抓指定时刻、关闭远端视觉描述，逐场独立目录
npx hyperframes preview                      # 本地预览，拖动时间轴连续看
npx hyperframes render -o out/film.mp4       # 导出成片（需 Node.js ≥ 22 与 FFmpeg）
```

## 6. 不要做

- 不改卡内资产的几何与动作实现来凑画面；换风格只换 skin / CSS。
- 不在调研里写布局和动画，不在分镜里改口播正文，不在代码里擅自改分镜——做不到就列出来交回作者。
- 不跳过人工门，不把截图检查当作连续观看。
