# history-map starter

6 秒、1920×1080、无声的最小确定性地图桌：地图总览缓慢推近，一条蓝色纸条路线沿路径展开，终点立起一枚图钉，标题横牌淡入停留再淡出。全部挂在唯一 paused 主时间线上，正放、倒放、任意 seek 画面一致。不含任何示例媒体。

| 文件 | 内容 |
|---|---|
| `index.html` | 根 composition、四层宿主、三个运行库脚本、内联 `type="module"` 工程脚本 |
| `style.css` | 底色与层级；思源黑体替换位写在文件头注释里 |
| `vendor/` | **不入库**，按下面命令现拷 |

## 准备 `vendor/`

需要 Node.js ≥ 22；渲染另需 FFmpeg。以下命令在本目录（`cards/history-map/starter/`）执行，Windows 用 Git Bash 或 WSL：

```bash
npm i --prefix . --no-save three@0.160.0 "gsap@^3.14"
mkdir -p vendor/runtime vendor/history-map
cp node_modules/gsap/dist/gsap.min.js node_modules/gsap/dist/MotionPathPlugin.min.js vendor/runtime/
cp node_modules/three/build/three.min.js vendor/runtime/
cp -R ../assets/world ../assets/plates vendor/history-map/
```

准备好后目录应为：

```text
vendor/runtime/gsap.min.js
vendor/runtime/MotionPathPlugin.min.js
vendor/runtime/three.min.js
vendor/history-map/world/index.js（及其余 10 个模块、textures/、asset.json）
vendor/history-map/plates/plates.js（及 plates.css、asset.json）
```

- 加载顺序：`gsap.min.js` → `MotionPathPlugin.min.js` → `three.min.js` → 内联模块脚本导入 `./vendor/history-map/world/index.js` 与 `./vendor/history-map/plates/plates.js`。
- `three` 必须是 0.160.0：`world` 只接受 `THREE.REVISION === '160'`，而 r160 是仍带 `build/three.min.js` 全局脚本的版本。
- `world/` 要整目录拷贝，`index.js` 用 `import.meta.url` 找 `textures/`。
- `node_modules/` 与 `vendor/` 都已在 `.gitignore` 中。

## 检查、截图、预览、渲染

```bash
npx hyperframes check                                                                          # lint、运行时、布局、动效、对比度
npx hyperframes snapshot --at 0,3,5.9 --no-end --describe false --timeout 20000 -o snapshots/main   # 起点 / 中点 / 终点前 0.1 s 三点截图
npx hyperframes snapshot --at 3,0,3 --no-end --describe false --timeout 20000 -o snapshots/seek     # 同一时刻首尾各取一次
npx hyperframes preview                                                                        # 本地预览（经 HTTP，模块脚本才能运行）
npx hyperframes render -o out/history-map-starter.mp4                                          # 导出成片
```

- `check` 应为 0 错误。`three.min.js` 的弃用提示、软件渲染下的 WebGL「GPU stall」提示属正常警告。
- `--describe false` 关闭远端视觉描述，保持纯本地不上传截图；`--no-end` 只抓指定时刻，不补片尾帧；`snapshot` 每次会清空目标目录顶层图片，多组截图请分开指定 `-o`。
- 首次就绪要加载纹理、绘制地图，加 `--timeout 20000` 可避免慢速机器首次初始化超时。
- 确定性：`snapshots/seek/` 里两张 `at-3s` 截图应逐字节一致（`shasum snapshots/seek/*.png` 对比）。
- 也可用任意静态服务器打开（如 `python3 -m http.server 8000`），在浏览器控制台用 `__starter.seek(3.2)` 跳到任意时刻。直接双击 `index.html`（`file://`）不能运行模块脚本。

## 字体

纸牌默认继承系统 `sans-serif`。机器上没有中文字体时，汉字会显示成方框。正式作品下载思源黑体（[Source Han Sans](https://github.com/adobe-fonts/source-han-sans)，SIL OFL 1.1）放到本目录 `fonts/`，按 `style.css` 文件头注释启用 `@font-face`，并把字体名交给 `createPlates({ fontFamily })`。字体文件不入库。

## 改成自己的片子

1. 按 [GUIDE.md](../GUIDE.md) 填事实表、史实底线表，写牌面文案与镜头节拍表。
2. 把 `MAP` 换成按经纬度换算的真实地图数据，把镜头、光、纸片和纸牌各自写成按 `t` 求值的表。
3. 纸片素材参考 [reference/sprite-briefs.md](../reference/sprite-briefs.md) 生成或采购，经作者批准后放进工程 `media/`。
4. 改完先 `check`，再做三点截图与重复 seek 对比，最后 `render`。
