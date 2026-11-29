# runtime：共享运行时

供 stage-light 与自定义确定性工程使用的两份小脚本。都不依赖 GSAP 或其他库，状态全部按全片秒数 `t` 直接求值。

| 文件 | 全局对象 | 作用 |
|---|---|---|
| `motion.js` | `HarnessMotion` | 6 个标准动作动词（出现、退场、强调、移动到、落定、换场）的运行时；卡片动作包挂在它上面 |
| `scene-binding.js` | `HarnessScene` | 把 `renderAt(t)` 接到 HyperFrames 每帧派发的 `hf-seek` 事件 |

`history-map` 不用这两份文件，它的 `assets/world` 与 `assets/plates` 自带 `apply(t)`，接线见 [history-map/GUIDE.md](../cards/history-map/GUIDE.md)。

## 加载顺序

工程把文件拷进自己的 `vendor/`，按下面顺序用经典 `<script>` 加载（与 [stage-light starter](../cards/stage-light/starter/index.html) 一致）：

```html
<script src="./vendor/runtime/gsap.min.js"></script>          <!-- 主时间线，HyperFrames 不自带 -->
<script src="./vendor/runtime/motion.js"></script>
<script src="./vendor/runtime/scene-binding.js"></script>
<script src="./vendor/stage-light/stage-rig.js"></script>      <!-- 卡内资产 -->
<script src="./vendor/stage-light/stage-motion.js"></script>   <!-- 卡片动作包，必须在 motion.js 之后 -->
<script> /* 工程脚本：内联写，注册 window.__timelines */ </script>
```

工程脚本内联在 `index.html` 里：`npx hyperframes check` 的静态检查只在 HTML 内联脚本里找 `window.__timelines[...] = ...`，外置脚本里的注册会被判为缺失。

## HarnessMotion 速查

```js
var motion = HarnessMotion.create({ card: 'stage-light' });   // 省略 card 用工具默认实现
motion.appear([a, b, c], { at: 2.0, stagger: { span: 0.3 } });
motion.moveTo(b, { at: 4.0, to: { x: 240, y: 0 } });
motion.exit([a, b, c], { at: 6.0 });
function renderAt(t) { motion.apply(t); }
```

- 参数：`at`（全片秒数，必填）、`duration`（`quick` 0.24 s / `standard` 0.6 s / `scene` 1.2 s 或秒数）、`strength`（`soft` / `normal` / `strong`）、`stagger: { span, order }`、`to: { x, y }`（相对布局原位的像素偏移）。`transition` 的目标写 `{ outgoing, incoming }`。
- 动作拥有目标的 `transform`、`transform-origin`、`opacity`、`visibility`；工程只用 CSS 写布局原位，不再写这几项。
- 同一目标同一通道（`x`、`y`、`r`、`rx`、`s`、`o`）在重叠时段被两个动作占用时，添加那一刻直接抛错。
- `motion.menu()` 返回当前卡合并后的动作清单；`motion.dispose()` 恢复目标原样式。
- `HarnessMotion.registerCard(id, pack)` 供卡片动作包替换「怎么动」或增加本卡独有动作，参数表仍由工具定义。

## HarnessScene 速查

```js
var binding = HarnessScene.bindScene({
  start: 0,                    // 相对根 composition 的起点秒数
  duration: 8,                 // 本段时长
  ready: document.fonts.ready, // 资源就绪前不首次求值
  renderAt: renderAt,          // 收到 hf-seek 时以本段局部秒数调用
  timeline: undefined,         // 可选：只传未注册到 window.__timelines 的局部 paused 时间线
  dispose: function () {}      // 可选：释放时一并调用
});
binding.seek(3.2);   // 手动定位（返回 Promise）
binding.dispose();   // 解绑 hf-seek，kill 局部时间线
```

- 根 composition 自己注册唯一一条 paused 主时间线到 `window.__timelines["<data-composition-id>"]`；不要把同一条时间线再交给 `bindScene`，也不要注册两次。
- 每次定位都直接重建完整状态，不累计增量，也不依赖 `onUpdate` 回调；`waitUntil` 告诉 HyperFrames 何时可以取帧。
- `bindExplainer` 是把多个绑定串成一个的便捷封装，本仓卡片不需要。
