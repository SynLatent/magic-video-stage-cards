# stage-light · 动作清单

本卡的全部动作都在本页：七个前景动作、三个背景动作。只用表里的动作名，不手写缓动或关键帧；怎么动由卡内动作包决定。

## 加载顺序

工程把运行时与卡内资产拷进自己的 `vendor/`（做法见 [starter/README.md](starter/README.md)），按下面顺序加载，工程脚本放最后：

```html
<script src="./vendor/runtime/gsap.min.js"></script>
<script src="./vendor/runtime/motion.js"></script>
<script src="./vendor/runtime/scene-binding.js"></script>
<script src="./vendor/stage-light/stage-rig.js"></script>
<script src="./vendor/stage-light/stage-motion.js"></script>
```

来源：`motion.js`、`scene-binding.js` 在本仓 [`runtime/`](../../runtime/README.md)；`stage-rig.js`、`stage-motion.js` 在本卡 [`assets/`](assets/)。

```js
var motion = HarnessMotion.create({ card: 'stage-light' });
var backdrop = HarnessStageRig.createBackdrop({ mount: backgroundLayer, panels: 2, horizon: 700,
  skins: { warm: { wall: ['#f7ecd8', '#e6cfa8'], floor: ['#dcbd8e', '#c49a63'] },
           cool: { wall: ['#e4eff7', '#b4cde0'], floor: ['#b9d3e6', '#8fb2cd'] } } });
backdrop.unfold({ at: 0.2 });
motion.appear([card1, card2, card3], { at: 2.4, stagger: { span: 0.3 } });
motion.sortTo(card2, { at: 6.6, to: { x: -320, y: 40 } });
motion.exit([card1, card2, card3], { at: 10.6 });
backdrop.refold({ at: 11.2, skin: 'cool' });
backdrop.fold({ at: 15.0 });
function renderAt(t) { backdrop.apply(t); motion.apply(t); }   // 交给 HarnessScene.bindScene
```

`renderAt(t)` 里先调背景 `apply(t)`，再调 `motion.apply(t)`，都传全片秒数。

## 前景动作

| 动作 | 名称 | 表达什么 | 适合 | 本卡怎么动 | 必填 | 可选 | 默认时长 |
|---|---|---|---|---|---|---|---|
| `appear` | 出现 | 物体进入画面并停稳 | 新物体登场；按口播逐个揭示 | 纸片沿底边铰链从平躺立起，带一点过冲后停稳 | at | duration、strength、stagger | 0.6 s |
| `exit` | 退场 | 物体离开画面 | 讲完的物体让位 | 纸片沿底边铰链向后折倒，躺平后消失 | at | duration、strength、stagger | 0.24 s |
| `emphasize` | 强调 | 让已在场的物体被注意一下，结束后复原 | 口播点到这个物体 | 纸片被轻轻提起、左右晃一下再放回原位 | at | duration、strength | 0.6 s |
| `moveTo` | 移动到 | 在场物体换到新位置 | 归类、排序、靠拢、对比 | 沿弧线跳到 to，途中朝前进方向微倾 | at、to | duration、strength、stagger | 0.6 s |
| `settle` | 落定 | 已到位的物体表现落稳的分量 | 放下、盖章、归位后的那一下 | 纸片在铰链上前后晃两下停稳（冲击 + 小回弹） | at | duration、strength | 0.6 s |
| `transition` | 换场 | 一组物体交给另一组物体 | 同一舞台上换一批物体；列表按从后排到前排排列 | 旧物按列表顺序依次折倒，新物再按顺序立起；整台换地点用背景动作换景 | at | duration、strength | 1.2 s |
| `sortTo` | 归位（本卡独有） | 物体沿弧线落进指定位置并晃稳 | 分组、归托盘、放进容器 | 弧线跳到 to，落下后在铰链上晃两下停稳 | at、to | duration、strength、stagger | 0.9 s |

## 背景动作

背景只有一块纸板：展开后背板铺满地平线以上，台面铺满地平线以下，后面不再垫第二层底。本卡用两块全屏背板（`panels: 2`，左右各 960 px）。站在台面上的前景物体在 `refold` 换景开始前退场、换景完成后再出现（见 `starter/`）；若分镜明确需要某张关键纸卡在换景过程中持续留场作对象接续，需将它放到独立的接续容器内，不随台面折叠。

| 动作 | 名称 | 表达什么 | 本卡怎么动 | 必填 | 可选 | 默认时长 |
|---|---|---|---|---|---|---|
| `backdrop.unfold` | 展开 | 开场搭景 | 内板先开、地面落下、道具立起，铺满全屏 | at | duration | 2.0 s |
| `backdrop.refold` | 换景 | 换地点 | 折起，折住时换皮，再在原地展开成新地点 | at、skin | duration | 3.0 s |
| `backdrop.fold` | 收起 | 收尾 | 道具倒下、内板与地面收起 | at | duration | 1.2 s |

- `horizon`：地平线 y，默认 700；`panels`：背板块数，本卡写 2。
- `skins`：每种皮肤给背板、台面各两种颜色（上、下）；第一种是开场皮肤。
- 顺序必须是 展开 → 换景…… → 收起，动作之间不能重叠，不合法会直接报错。
- `backdrop.fold` 开始前先让台面前景与正文退场（或切入收尾封面），免得背板折成竖窄条、露出 `#root` 底色时文字仍悬空在画面上；跨场接续纸卡若放在独立容器，DOM 顺序排在静态托盘等底托之后，避免被底托遮挡触发检查告警。
- 背景挂在第 1 层 `background` 宿主里。展开过程中纸板会短暂探出画布，宿主可加 `data-layout-allow-overflow`，免得 `npx hyperframes check` 报画布越界提示。

## 参数

- `at`：全片秒数，取口播 cue 的语义起点，即字词时间戳 `T('P012', '词')` 查出的秒数。
- `duration`：`quick`（0.24 s）、`standard`（0.6 s）、`scene`（1.2 s），或直接写秒数。不写时每件用默认时长，错峰另加；写了就是整组从第一件开始到最后一件结束的总时长。
- `strength`：`soft`、`normal`（默认）、`strong`，只改幅度，不改时长和终态。
- `stagger`：`{ span, order }`。一组物体从第一个到最后一个开始的时间差，`order` 为 `forward` 或 `reverse`。
- `to`：`{ x, y }`，相对物体布局原位的像素偏移，不是相对上一次位置。
- `transition` 的第一个参数是 `{ outgoing, incoming }` 两组物体。

## 规则

1. 物体的布局原位用 CSS 定位写好；动作拥有它的 transform、opacity、visibility，工程不要再写这三项。
2. 同一物体同一时段只能有一个动作驱动同一属性；重叠时添加会直接报错，把它们在时间上错开。
3. `appear` 和 `sortTo` 已经包含落稳，不要紧接着再加 `settle`；`settle` 留给独立的放下、盖章。
4. 下一个动作从上一个动作的结束状态开始，不必重复写起点。
5. 换地点用上面的背景动作。本卡不用吊灯、聚光、台口这类舞台机械；需要指向时用第 3 层读行条，物体本身的强调用 `emphasize`。
