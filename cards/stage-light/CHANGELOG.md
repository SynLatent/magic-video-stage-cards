# stage-light CHANGELOG

- v9（2026-11-29）：明确具象角色/插画道具优先走获批本地生图边界；`GUIDE.md`、`MOTION.md` 补充两页背板中缝（`x=960` / `y=700`）避让、先退场再 `fold`、跨场接续 DOM 顺序及 `starter/style.css` `src: local(...)` 离线字体注释。
- v8（2026-11-29）：独立仓版本。卡内自带 `stage-rig`、`stage-motion` 两份资产，动作包注册 ID 改为 `'stage-light'`（工程写 `HarnessMotion.create({ card: 'stage-light' })`）；`MOTION.md` 内联七个前景动作与三个背景动作；新增 `starter/` 最小可跑示例；文档改为纯 HyperFrames CLI 工作流。动作参数、观感与几何不变。
- v7（2026-11-23）：更新 A/B 段编排与主体默认值，明确分镜索引及三种文字落点。
- v6（2026-11-21）：文字归属文档按世界里、页面里或屏幕上的落点改写，阅读保护引用通用规范。积木参数、运行时与画面行为不变。
- v5（2026-10-30）：声音工具移出；音轨以本地 `<audio>` 放进工程，`sfx.*` / `bgm.*` 配置不变。
- v4（2026-10-21）：去本地化与去绑定。文档删去运行环境细节；BGM 写法改为按 `bgm.enabled` / `bgm.policy` 配置。行为与画面不变。
- v3（2026-10-20）：新增 `bgm.enabled`（默认 false）与 `bgm.policy`；BGM 只用有许可的现成曲目，不合成。
- v2（2026-10-20）：新增 `MOTION.md`，前景七个动作与全屏纸板背景动作（`panels: 2`）标准化，不用圆盘进阶背景。
- v1：初版。
