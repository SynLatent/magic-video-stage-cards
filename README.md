# magic-video-stage-cards

用代码写视频的两张设计卡和一份轻量指引 Skill。画面是 HTML / CSS / SVG / WebGL，动画挂在唯一一条暂停的 GSAP 主时间线上，由 [HyperFrames](https://github.com/heygen-com/hyperframes) 逐帧截图渲染成 MP4。同一时刻无论正放、倒放还是随意拖动，画面都完全一致。

- **stage-light**：两页折叠纸板舞台加七个纸艺动作，讲概念、流程、分类。
- **history-map**：三维作战地图桌加九种中文纸牌，讲历史战役与地理局势演变。
- **skills/code-video**：调研 → 文案配音 → 分镜 → 代码 → 渲染五道工序的提示词与工程硬规，任意 Coding Agent 都能照着做。

## 目录

```text
magic-video-stage-cards/
├── README.md                 本页
├── AGENTS.md                 Coding Agent 总入口（CLAUDE.md 指向它）
├── LICENSE                   Apache-2.0
├── skills/code-video/        指引 Skill：SKILL.md + references/01–05
├── runtime/                  通用运行时：motion.js、scene-binding.js（供 stage-light 与自定义工程使用）
└── cards/
    ├── stage-light/          纸艺舞台卡：GUIDE、MOTION、stages/、assets/、starter/
    └── history-map/          地图桌卡：GUIDE、ASSETS、stages/、模板、assets/、reference/、starter/
```

`.claude/skills/code-video` 与 `.agents/skills/code-video` 是指向 `skills/code-video` 的相对符号链接，方便各类 Agent 自动发现 Skill。

## 快速开始

**方式一：安装 Skill。** 用 `npx skills add` 把 `skills/code-video` 装进你的 Agent：

```bash
npx skills add https://github.com/SynLatent/magic-video-stage-cards --skill code-video
```

Skill 只含方法与提示词；卡片资产在本仓 `cards/`，做片前把本仓克隆到工作区。

**方式二：直接在本仓工作。** 在本仓根目录打开 Claude Code、Cursor、Antigravity 等任意 Coding Agent，它会读 [AGENTS.md](AGENTS.md) 并按 [skills/code-video/SKILL.md](skills/code-video/SKILL.md) 执行。

**先跑通一个 starter**（需要 Node.js ≥ 22，渲染另需 FFmpeg）：

```bash
cd cards/stage-light/starter
npm i --prefix . --no-save "gsap@^3.14"
mkdir -p vendor/runtime vendor/stage-light
cp node_modules/gsap/dist/gsap.min.js ../../../runtime/motion.js ../../../runtime/scene-binding.js vendor/runtime/
cp ../assets/stage-rig/stage-rig.js ../assets/stage-motion/stage-motion.js vendor/stage-light/
npx hyperframes check
npx hyperframes preview
```

history-map 的准备步骤见 [cards/history-map/starter/README.md](cards/history-map/starter/README.md)。

## 五道工序

| 步 | 做什么 | 产物 | 人工门 | 参考 |
|---|---|---|---|---|
| ① 调研 | 核验事实，提炼视觉比喻 | 事实核验卷宗、核心比喻表 | 作者确认事实 | [01-research](skills/code-video/references/01-research.md) |
| ② 文案配音 | 路线 A：口播逐字稿 + 配音 + 字词时间戳；路线 B：牌面文案 + 镜头节拍表 | 路线 A：`script.md`、`voice.wav`、`timings.json`；路线 B：`script.md`（牌面文案 + 镜头节拍表） | 作者锁稿 | [02-script](skills/code-video/references/02-script.md) |
| ③ 分镜 | 逐行分镜表，挂字词，设阅读保护 | `storyboard.md`、资产需求单 | 作者批准分镜与资产 | [03-storyboard](skills/code-video/references/03-storyboard.md) |
| ④ 代码 | 唯一 paused 主时间线上的确定性动画 | HyperFrames 工程 | — | [04-code](skills/code-video/references/04-code.md) |
| ⑤ 渲染 | `npx hyperframes render` | MP4 | — | [04-code](skills/code-video/references/04-code.md) |

换风格不改骨架，见 [05-styles](skills/code-video/references/05-styles.md)。

## 两张卡

| | stage-light | history-map |
|---|---|---|
| 适合 | 概念、流程、分类、对比讲解 | 历史战役、整场战争、地理局势演变 |
| 画面 | 两页折叠纸板背景，纸卡在台面上立起、归位、退场 | 桌上的纸地图，镜头俯冲到纸片小景，中文纸牌标注 |
| 驱动 | 口播逐字稿 + 字词时间戳（路线 A） | 牌面文案 + 镜头节拍表（路线 B），可选配音 |
| 默认声音 | 字幕开、结构音效开、BGM 关 | 无旁白、无字幕、无音效 |
| 技术 | DOM / SVG / CSS 3D，`runtime/` 动作运行时 | three r160 WebGL + DOM 纸牌 |
| 外部依赖 | `gsap@^3.14` | `three@0.160.0`、`gsap@^3.14` |
| 起步 | [stage-light/starter](cards/stage-light/starter/README.md)（8 秒） | [history-map/starter](cards/history-map/starter/README.md)（6 秒） |

## 运行时与外部依赖

- [`runtime/`](runtime/README.md)：`motion.js`（标准动作动词）与 `scene-binding.js`（把 `renderAt(t)` 接到 HyperFrames 的 `hf-seek`），不依赖任何第三方库。
- **HyperFrames CLI**：`npx hyperframes check | snapshot | preview | render`，需要 Node.js ≥ 22，渲染需要 FFmpeg。
- **GSAP `^3.14`** 与 **three `0.160.0`**：用 npm 安装后把 `gsap.min.js`、`MotionPathPlugin.min.js`、`three.min.js` 拷进工程 `vendor/runtime/`。HyperFrames 不自带 GSAP；history-map 只接受 three r160。
- **中文字体**：推荐思源黑体（[Source Han Sans](https://github.com/adobe-fonts/source-han-sans)，SIL OFL 1.1），自行下载放进工程 `fonts/`。未配置时用系统 sans-serif 兜底，没有中文字体的机器会显示方框。
- 本仓不内置字体、GSAP、three 或任何第三方压缩包；`node_modules/`、`vendor/`、`fonts/` 与渲染产物都在 `.gitignore` 中。

## 许可

本仓代码、文档与随仓纹理以 [Apache License 2.0](LICENSE) 发布；`cards/history-map/assets/world/textures/paper-grain.webp` 派生自 CC0-1.0 素材，见 [ASSETS.md](cards/history-map/ASSETS.md)。GSAP、three.js、思源黑体不随仓分发，各自遵循其许可。
