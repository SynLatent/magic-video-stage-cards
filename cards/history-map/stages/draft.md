# 草稿

按照 [GUIDE.md](../GUIDE.md)「接线草稿」把 `world` 和 `plates` 拷进工程 `vendor/history-map/`，画布挂 `stage`，纸牌挂 `text`。一条 paused 主时间线内联注册到 `window.__timelines`，收到 `hf-seek` 时定位主时间线并调用 `apply(t)`。先等待字形、纹理与纸牌就绪，再在片头、中段、切换和片尾往返定位。对照事实表及底线，逐镜查字号、布局、服装与方位。最小接线见 [starter/](../starter/README.md)。

战斗镜头各抓中段一帧，按 GUIDE 的「战斗大场面」逐条核对空地图面积、兵高、人数、敌我间距和行进后射击。

自检：`npx hyperframes check` 0 错误；`npx hyperframes snapshot --at <起>,<中>,<终-0.1> --no-end --describe false -o snapshots/s01` 三点截图（关闭远端视觉描述，逐镜独立 `-o` 目录）；`npx hyperframes snapshot --at <t>,0,<t> --no-end --describe false -o snapshots/seek` 首尾两帧逐字节一致。
