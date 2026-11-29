# stage-light 设计卡指南

一句话：在一座两页式的小纸舞台上，把「观察 → 分组 → 解释」这类讲解演成动作，而不是一页页换幻灯片。只开两页背板、没有吊灯与焦点光；转折靠一个**持续存在的关键纸卡**和它自身的空间位移来完成。

适合：概念、流程、分类、对比类讲解，口播驱动。历史战役与地图局势改用 [history-map](../history-map/GUIDE.md)。

可运行的最小示例在 [`starter/`](starter/README.md)：8 秒，背景展开 → 纸卡入场 → 读行条 → 换景。动作与背景的全部用法见 [MOTION.md](MOTION.md)。

## 1. 核心原则

- **一套折叠机制**：`HarnessStageRig.createBackdrop({ panels: 2 })` 只建内板一对（两页式）加一层台面；铰链旋转归 rig，位移、缩放归工程自己的外层容器，不拿整体淡出或平移冒充折叠。
- **没有剧场机械**：无台口边框、无吊灯、无聚光；强调只用第 3 层一条读行条，物体本身的强调用 `emphasize`。
- **对象接续**：关键纸卡从一个场景留到下一个场景，靠「左簇 → 台中 → 说明位」这样的空间位移保留同一对象，不是整台淡出再重来。
- **按形状分组**：分组依据用形状（圆 3 / 方 3），颜色故意打散，观众一眼看出「外形不同，规则相同」。
- **剪纸质感，不是 UI 卡片**：几何图解与简单道具用内联 SVG / CSS 剪贴，具象角色、插画道具或复杂布景优先用经分镜人工门批准的透明底本地生图（带白边与偏移投影），不拿简陋几何块凑数；按分镜在舞台上添置主题相关剪影或插画道具，不要只留光秃秃的默认条纹纸板墙。

## 2. 机制来源

| 机制 | 内容 | 本卡如何用 |
|---|---|---|
| 折叠装置 | rig 原型为 4 块 480 px 墙板先内后外展开；本卡采用全屏双页（`layout: 'full', panels: 2`），左右两块内板各宽 960 px 合铺 1920 px 画面，沿中缝 ±86° 展开、地面桥 -90° 落下、道具脚 88° 立起；rig 只拥有铰链 | [`assets/stage-rig/stage-rig.js`](assets/stage-rig/stage-rig.js)，`panels: 2` 全屏两页 |
| 舞台方向 | 幕布只做开场 / 收尾、无逐段整幕擦除、不拿整体淡出替代折叠重建 | 背景只在开场展开、换地点时 `refold`、收尾时 `fold` |
| 分层舞台 | 微型分层舞台、因果道具接续、剪贴白边加偏移投影 | 第 1–4 层、读行条、纸卡白边加投影 |
| 交错入场 | 交错入场与空间对比，用实际动作完成转场 | 纸卡交错立起、托盘空间对比、折叠完成换景 |

折叠机制为获授权提取的项目机制，随卡以 Apache-2.0 发布；不配送原作品或私人媒体。

## 3. 示范编排（16 秒，文字版）

下表是一段 16 秒无声示范的节拍，只作写法参考；2 / 6 / 11 / 15 秒是可读检查点，不是口播对齐。正式作品按 [分镜表](../../skills/code-video/references/03-storyboard.md) 把每个动作挂到字词上。

| 节拍 | 时间 | 主体 / 对象 | 观众看到 | 铰链归属 | 阅读窗口 | 转场原因 |
|---|---|---|---|---|---|---|
| S0 开场 | 0.00–1.20 | 纸封面 / 布景 | 封面升起，两页布景展开 | rig（内板） | 0.30–0.85 封面标题 | 开演 |
| S1 搭景 | 1.15–2.20 | 两页布景 + 立牌 | 内板展开、地面落下、道具立起；六张纸卡交错落下 | rig | 1.85 起「① 观察」 | 开演搭台 |
| S2 观察 | 2.30–6.00 | 读行条 / 六张纸卡 | 读行条从左扫到右，逐张纸卡轻抬 | 无（第 3 层） | 保持「① 观察」稳定 | 逐件查看 |
| S3 分组 | 6.15–11.00 | 两格托盘 / 六张纸卡 | 圆托盘与方托盘进入，纸卡按形状归位 | 无 | 6.60–11.20「② 分组」 | 按形状找共同点 |
| S4 重建 | 11.20–13.90 | 折叠装置 / 关键纸卡 | 常规前景退场 → 两页合拢换皮重开 → 关键纸卡在新地点重入（若需全程留在台中作接续，须置于独立接续层，不随台面折倒） | rig 折叠；外层容器只做后退位移 / 缩放 | 13.45–14.30「③ 解释」 | 换地点、保留共同点 |
| S5 收尾 | 14.30–16.00 | 三步标签 / 封面 | 三步标签进入并强调，纸封面落下 | 无 | 14.30–15.25 三步回顾 | 收束 |

## 4. 五道工序怎么用本卡

| 工序 | 本卡要点 | 阶段说明 |
|---|---|---|
| ① 调研 | 只交事实与比喻，不写布局与动画 | [stages/research.md](stages/research.md) |
| ② 文案 | 路线 A：口播逐字稿带 `<!-- P001 -->` 锚点，配音后对齐出 `timings.json` | [stages/script.md](stages/script.md) |
| ③ 分镜 | 七列分镜表；每段一个观看任务，动作挂字词 | [stages/plan.md](stages/plan.md) |
| ④ 代码 | 唯一 paused 主时间线 + `renderAt(t)`；动作只用 MOTION.md 动词 | [stages/draft.md](stages/draft.md) |
| ⑤ 渲染 | `npx hyperframes check` → `snapshot` → `render` | [stages/export.md](stages/export.md) |

通用方法与提示词见 [skills/code-video](../../skills/code-video/SKILL.md)。

## 5. 工程接线

- **入口**：项目根放 `index.html`，根元素带 `data-composition-id`、`data-width="1920"`、`data-height="1080"`、`data-duration`。
- **脚本**：GSAP、`runtime/`、卡内资产全部拷进工程 `vendor/`，加载顺序见 [MOTION.md](MOTION.md#加载顺序)。HyperFrames 不自带 GSAP。
- **两条驱动，一个时间**：屏幕文字、读行条、进度锚这类普通补间挂在唯一 paused GSAP 主时间线上，注册到 `window.__timelines["<composition-id>"]`；背景与纸卡动作写进 `renderAt(t)`，用 `HarnessScene.bindScene({ duration, ready, renderAt })` 接到 `hf-seek`，不要把主时间线再交给 `bindScene`。
- **内联注册**：工程脚本内联在 `index.html`；`check` 的静态检查只认内联脚本里的 `window.__timelines[...] =`。
- **分层**：第 1 层 `background`（纸板背景）、第 2 层 `stage`（纸卡、道具、世界里的字）、第 3 层 `overlay`（读行条与指示，不独立承载信息）、第 4 层 `text`（屏幕文字组、常驻进度锚）；开字幕时再加第 5 层 `captions`，始终在最上层。用 `data-hf-layer` 标注并用 `z-index` 叠放。
- **同一目标的多段 `fromTo`**：只有最早的一段用默认 `immediateRender`，其余写 `immediateRender: false`，否则 `check` 报 `gsap_repeated_fromto_without_baseline`。
- **背景中缝与收尾 `fold` 版式**：`stage-rig.js` 两块 960 px 背板各带 7 px 内白边，在屏幕正中 `x = 960` 形成 14 px 竖向中缝、`y = 700` 形成横向地平线白缝——大标题与核心文字应避开中缝或配实底纸卡，不让裸字被竖白缝劈开。`backdrop.fold` 收尾折起时会把背板收成中央竖窄条并露出 `#root` 底色，必须在 `fold` 开始前让台面前景与正文退场（或切入收尾封面），不让内容悬空浮在半折背景上；`refold` 换景保留足够时长（默认 2–3 s），避免过短造成突兀开关。

## 6. 技术检查

- **确定性 seek**：画面是全片秒数的纯函数；无 RAF、定时器、`Date`、`Math.random`、CSS transition / animation，不依赖 seek 事件里的回调顺序。正放、倒放、随机 seek 结果一致。
- **三点自检**：每个 Scene 在起点、中点、终点前 0.1 s 截图，例如 `npx hyperframes snapshot --at 0,4,7.9 --no-end --describe false -o snapshots/s01`；再把同一时刻放在首尾各取一次（`--at 4,0,4 --no-end --describe false -o snapshots/seek`），两帧应逐字节一致。`--describe false` 关闭远端视觉描述保持纯本地；`snapshot` 每次会清空目标目录顶层图片，逐 Scene 检查需分开 `-o`。
- **字体**：中文用思源黑体（SIL OFL 1.1，自行下载放工程 `fonts/`），`@font-face` + `font-display: block`，等 `document.fonts.ready` 后再首次求值。未装中文字体时系统 sans-serif 兜底，汉字可能显示为方框。
- **布局**：固定 1920×1080；读行条不遮挡仍需阅读的信息；文字读完后至少稳定 1.5 s 再变化。
- **闭包**：只依赖工程本地的 `vendor/`、`fonts/` 与图片；不联网、不用 CDN。

## 7. 声音与封面

- 默认开字幕（`captions.enabled: true`）：字幕取 `timings.json` 的字词时间，放第 5 层，独立于画面文字。
- 默认开音效（`sfx.enabled: true`），**只**为结构重击与关键时刻配音效（如换景折叠落定），不给普通入场自动配音效；音效对准动作发生的那一帧。
- BGM 默认关闭（`bgm.enabled: false`），需要时铺一条有授权的本地音轨，人声期间压低。
- 音轨用 HyperFrames 的 `<audio id="…" data-start="…">` 放进工程，由框架播放，不在脚本里 `play()`。
- 封面（`cover.enabled: true`）不由本卡规定样式：可用 `npx hyperframes snapshot --at <秒数> --no-end --describe false -o snapshots/cover` 取一帧再加标题。
