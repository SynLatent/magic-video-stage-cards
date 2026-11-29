# AGENTS.md

本仓给任意 Coding Agent（Claude Code、Cursor、Antigravity 等）用来制作确定性代码视频。人类读者的总览见 [README.md](README.md)。

## 入口

做片子、改片子、回答「怎么做」之前，先读并照做 [skills/code-video/SKILL.md](skills/code-video/SKILL.md)：选卡 → 五道工序 → 三道人工门 → 六条确定性硬规。各步提示词与模板在 `skills/code-video/references/01–05`。

## 路径

| 要找的 | 路径 |
|---|---|
| 指引 Skill | `skills/code-video/`（`.claude/skills/code-video`、`.agents/skills/code-video` 是它的符号链接） |
| 共享运行时 | `runtime/motion.js`、`runtime/scene-binding.js`，速查见 [runtime/README.md](runtime/README.md) |
| 纸艺舞台卡 | `cards/stage-light/`：[GUIDE.md](cards/stage-light/GUIDE.md)、[MOTION.md](cards/stage-light/MOTION.md)、`stages/`、`assets/stage-rig/`、`assets/stage-motion/` |
| 地图桌卡 | `cards/history-map/`：[GUIDE.md](cards/history-map/GUIDE.md)、[ASSETS.md](cards/history-map/ASSETS.md)、`stages/`、两份模板、`assets/world/`、`assets/plates/`、`reference/sprite-briefs.md` |
| 卡片声明 | 各卡 `design.json`：运行库版本、必需图层、默认声音与字幕、各阶段文档 |

## Starter 用法

每张卡带一个最小可跑示例：[stage-light/starter](cards/stage-light/starter/README.md)、[history-map/starter](cards/history-map/starter/README.md)。

1. 复制 starter 目录作为新作品工程（或就地试跑）。
2. 按其 README 用 npm 装 `gsap` / `three`，把运行库、`runtime/` 与卡内资产拷进工程 `vendor/`。`vendor/` 不入库。
3. 在工程目录执行 `npx hyperframes check`，再 `snapshot`、`preview`，最后 `render`。

## 工作方式

- **纯 HyperFrames CLI 工作流**：检查、截图、预览、渲染只用 `npx hyperframes check | snapshot | preview | render`；不依赖额外的专有 CLI、服务或账号。
- **确定性**：唯一 paused 主时间线内联注册到 `window.__timelines["<data-composition-id>"]`；画面是全片秒数的纯函数；不用 RAF、定时器、`Math.random`、`Date.now`、CSS transition / animation。
- **本地闭包**：脚本、字体、图片、音频全部在工程目录，不用 CDN。
- **人工门**：调研事实确认、文案 / 牌面锁稿、分镜与资产需求单批准，三道门都由作者决定；不替作者拍板，做不到的地方列出来交回。
- **改卡片本身**：对使用者可见的变更递增该卡 `design.json` 的 `version`，并在该卡 `CHANGELOG.md` 记一行；`assets/` 的几何与动作实现改动要同时检查 starter 与文档。
- 不在卡内写具体作品、运行环境、模型或账号约定。
