# 变更记录

- v3（2026-11-29）：`plates.js` 支持日期项可选 `to`（到点淡出并释放碰撞占位）及 `fontFamily` 完整字体栈透传；`GUIDE.md` 与 `starter/style.css` 补充水战场景验收、`world.project()` 挂牌、具象纸片生图边界与离线 `@font-face` `src: local(...)` 示例。（plates 资产版本同步升至 v2 与 magic-video 对齐）
- v2（2026-11-29）：独立仓版本。不再随卡附带示例媒体；`ASSETS.md` 只登记 `assets/world` 的三张底图纹理，精灵描述移到 `reference/sprite-briefs.md` 作生图参考；新增 `starter/` 最小可跑示例；文档改为纯 HyperFrames CLI 工作流（`three@0.160.0` + `gsap@^3.14` 由工程自备）。`world`、`plates` 两份资产不变。
- v1：新增作战地图桌和九种中文纸牌、事实表与史实底线表。纸片薄面按底图实例化，接触阴影合并提交。指南加入战斗大场面规则。
