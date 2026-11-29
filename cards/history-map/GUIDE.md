# 历史地图桌

一张桌上的地图承接地点和局势变化。镜头贴近纸面时，军旗、村舍和人物立牌组成小景。画面配中文纸牌，默认无旁白、无字幕。画幅 16:9、1920×1080，片长由作品决定。

适合：历史战役、整场战争、地理局势演变。概念与流程讲解改用 [stage-light](../stage-light/GUIDE.md)。

可运行的最小示例在 [`starter/`](starter/README.md)：6 秒，地图总览缓推 + 一条纸条路线展开 + 一枚图钉 + 一块标题横牌。

## 1. 选题与范围

选一场战役或整场战争，用一句话写出能在地图上看见的变化。先写镜头纲要，定好人物视角、起止日期和地理范围。地图先给出阵营与地点，进入小景再让观众看到其中一项变化。

## 2. 填两张史料表

复制 [RESEARCH.template.md](RESEARCH.template.md)。事实表为每张画面牌登记原文、所依据的事实和出处。史实底线表登记不能画错的细节，例如军帽、军服、人物是否在场、旗帜年代、地图方位。争议说法省略，或在牌面标「一说」。在 [ANIMATION_PLAN.template.md](ANIMATION_PLAN.template.md) 引用两个表及对应编号。分镜的人工确认包含两张表。

## 3. 编镜头表

用地图总览交代方位，俯冲到纸片小景呈现一项动作，再返回地图交代后果。较长的片子可按战区、年份或阶段分组，每组重新交代地理关系。一般信息牌留约 2.5–4 秒，以实际观看时间核对能否读完。

用思源黑体。以 1080 高计，信息字至少 48 px，日期和关键数字至少 76 px。同屏最多两张信息卡。可读字与主要动作放在 x 120–1800、y 110–800，y 820 以下不放要读的字。正式工程用 `page` 布局，检查翻牌、旋转和缩放的实际边界；`standalone` 布局把日期放在左上角，适合独立对照。

### 战斗大场面

战斗镜头要撑得起大场面，不要只拿三四队士兵就当作大场面：

- 画面要满。前景、中景、远景都要有队伍。小景、地图总览和转场里，连成一片、什么都没有的空地图都不超过画面的约 1/4。下方三分之一可以放被画框切掉一部分的前景队伍或骑兵，只是不放要读的字。
- 兵要大、要多。以 1080 高计，最近一排兵身高约 220 px 以上，中景约 120 px 以上，远处用密集纵队纸片撑人数。每个战斗镜头中段，主力一方要能数出约 80 人以上，另一方也要有几十人；以少打多时，人数差要一眼看得出。骑兵按人头算。
- 成排复制不露馅。同一张纸片复制成排时，每份的大小相差约 ±8 %，偏角和步伐相位也错开，相邻两份不要一样；后排压暗、放虚。同一张图共用一张贴图，多份用实例化绘制。
- 要动起来。步兵先行进再射击：走或跑 → 站定换成齐射纸片 → 枪口亮火光 → 队前留一条硝烟带再慢慢散开。骑兵按纸偶的节奏一跳一跳地冲，不要平滑滑行。
- 爆炸用单独的纸片图。落地土柱、空中开花、爆后烟柱各备一张，按 12 fps 换片：一两帧内蹦到最大，再换成烟柱升起、淡出。大小、角度、镜像和落点按种子错开。炮口和枪口用火光纸片。
- 用粒子表现枪林弹雨。齐射时成片的短亮线从枪口飞向对面，打到墙上和地上溅起火星与雪土。炮弹是带淡烟尾的暗点，走抛物线，落点接爆炸图。粒子位置每帧按 t 直接算出。
- 敌我分得清。对阵两军之间留出一段看得见的空地，弹道从中间飞过。
- 统帅看得清。主角不要是远处的一个小人，可以骑马、带随员放在前景。
- 素材备齐。一场仗至少备好：行进、齐射、冲锋、撤退四种步兵纸片，密集纵队、骑兵、炮组，以及爆炸、火光和硝烟带。人物、队伍和骑兵纸片不能水平翻转，翻了朝向和旗帜会错；爆炸、烟和火光可以翻转。
- 水战与非陆战题材同样适用：以船群、水寨营地和无字阵营色标撑起分布，按隔江或两岸空距、火船进路、火光与烟雾扩展和撤退方向逐镜验收。

## 4. 准备纸片

可用有确切出处的公共领域原图，也可生成或手绘。人物、军阵、舰船、旗帜等具象主视觉优先以透明底模切纸片图配合 `world.diecut` / `makeCard` 呈现；若当前 Agent 环境没有生图工具，不得静默改用粗糙几何块冒充正式角色纸片，应在分镜人工门停下并交付完整生图提示词，由作者生成放进 `media/` 后再写代码。画风用低饱和色、纸面颗粒、细墨线和奶白模切边。人物的脚、马蹄和车轮要画完整。提供透明底 WebP，去多余透明边，按画面近景使用的实际长边取样。生图提示可参考 [reference/sprite-briefs.md](reference/sprite-briefs.md)。提交前逐件看图：

- 帽型、军服和旗帜符合表中的年代、兵种与阵营，人物出场位置正确。
- 检查朝向、植地、遮挡、纸边和轮廓。两侧可见的纸偶要核对背纸，薄纸群像要核对侧看效果。
- 检查输出图中的文字。地图地名优先使用 DOM 纸牌，素材中的可读字也要列入文字清单。
- 记录素材出处与发布许可，参见 [ASSETS.md](ASSETS.md)。

## 5. 接线草稿

**依赖**：`three@0.160.0`（其 `build/three.min.js` 提供全局 `THREE`，`world` 只接受 REVISION 160）与 `gsap@^3.14`（含 `MotionPathPlugin`）。卡与资产不自带这两个库。

**拷贝**：把运行库与卡内资产拷进工程 `vendor/`，保持 `world/` 目录结构不变，`index.js` 用 `import.meta.url` 找 `textures/`：

```text
vendor/runtime/gsap.min.js              ← node_modules/gsap/dist/
vendor/runtime/MotionPathPlugin.min.js  ← node_modules/gsap/dist/
vendor/runtime/three.min.js             ← node_modules/three/build/
vendor/history-map/world/               ← cards/history-map/assets/world/（整目录）
vendor/history-map/plates/              ← cards/history-map/assets/plates/（整目录）
```

**加载顺序**：`gsap.min.js` → `MotionPathPlugin.min.js` → `three.min.js` 三个经典脚本，然后一段内联 `<script type="module">` 导入 `./vendor/history-map/world/index.js` 与 `./vendor/history-map/plates/plates.js`。模块脚本需要经 HTTP 打开（`npx hyperframes preview` 即可），直接双击 `file://` 不能运行。

| 资产 | 调用与数据 |
|---|---|
| `world` | `await createWorld({canvas, quality})` 建立地图桌。`sheet({data, center, rot, ppu})` 接大小、道路、溪流、鱼塘、丘陵和村落的数据。`diecut(img, options)` 制作轮廓。`makeCard(dc, {height, solid, batch})` 返回 `set(pose)`，薄纸批量提交仅用于同底图的普通纸片。`groundY(x,z)` 取地面高。`ribbon(path, {color, width})` 返回可按比例展开的纸条路线，`pin(color, flagColor)` 返回图钉。`setCamera(camera)`、`setLight(preset, target, span)` 和 `render(post)` 接作品自己的镜头和光照表。`fogSheet`、`paperSmoke` 与 `battleParticles(world, items)` 接作品自己的画面效果时序。`medium` 是常用质量，`high` 提高贴图与后期采样。 |
| `plates` | `createPlates(overlay, {fontFamily, sides, mode})`，用 `load(spec)` 一次建好纸牌并等待 `ready`，然后 `apply(t)`。`fontFamily` 可传单个字体名或含逗号/引号的完整字体栈。`date` 日期、`cards` 信息、`names` 人名、`labels` 地名、`pills` 对读、`banners` 横标、`tables` 比较、`counters` 计数、`quotes` 引文。常规牌记录 `id/from/to`，挂点牌加 `anchor`（屏幕点，或结合 `world.project(cam, [x, y, z])` 以秒数返回屏幕点的函数）及 `place`。日期用 `at/year/date/sub`，也支持可选 `to`（到点淡出并释放碰撞占位）。用 `layoutAt(t)` 和 `texts()` 查布局和内容。 |

**作品模块**：建议写成 `create({canvas, overlay, fontFamily, seed, quality, mode}) → {ready, apply(t), dispose}`，把地图、镜头、纸牌和动作各自写成表。`seed` 用于初始化可复算的程序图形。`apply(t)` 取当前秒数，重算镜头、纸片、烟粒子和纸牌。四个根层为 `background`、`stage`、`overlay`、`text`：画布挂 `stage`，中文纸牌挂 `text`（`overlay` 不独立承载信息）。Canvas / WebGL 里若画了地名或其他文字，用 `texts()` 完整列出。

**时间**：等字体、`world` 与 `plates.ready` 都就绪后，同步建一条 paused GSAP 主时间线（推进一个 clock 代理），内联注册到 `window.__timelines["<composition-id>"]`。监听 `hf-seek`：先 `timeline.totalTime(t, true)`，再 `apply(clock.t)`，通过 `event.detail.waitUntil` 告诉宿主何时可以取帧。`dispose()` 释放实例的 DOM、资源和监听。完整接线见 [starter/index.html](starter/index.html)。

**声音**：本卡默认无旁白、无字幕、无音效。可完全静音，或把自备并取得授权的音乐作为工程内本地音轨（`<audio id="…" data-start="…">`）。需要旁白时走路线 A 的配音与 `timings.json`，见 [02-script.md](../../skills/code-video/references/02-script.md)。

## 6. 检查

- `npx hyperframes check`：0 错误。`three.min.js` 的弃用提示与软件渲染下的 WebGL 性能提示属正常警告。
- 三点截图：每个镜头起点、中点、终点前 0.1 s，`npx hyperframes snapshot --at <起>,<中>,<终-0.1> --no-end --describe false -o snapshots/s01`（关闭远端视觉描述，逐镜使用独立 `-o` 目录；`snapshot` 每次会清空目标目录顶层图片）。
- 前跳、回拖、重复定位：`npx hyperframes snapshot --at <t>,0,<t> --no-end --describe false -o snapshots/seek`，首尾两帧应逐字节一致。逐帧看阵营方向、服装、字牌和遮挡。
- 战斗镜头各抓中段一帧，按上面「战斗大场面」逐条核对。
- 用 `renderer.info` 统计负载时，设 `autoReset=false`，每次 `apply(t)` 前 `reset()`，统计场景与后期的总提交次数。

## 7. 导出

分镜（含两张史料表）与完整草稿经作者确认后，执行 `npx hyperframes render -o out/<片名>.mp4`。查看输出画幅、时长、字体和安全区。静音片核对音轨数量为零，有音乐的片核对本地音轨和时长。
