# 素材与授权

本卡只随仓附带 `assets/world` 的三张底图纹理。人物、队伍、道具、爆炸等纸片由作品自备：可用有确切出处的公共领域原图，也可生成或手绘。生图时的内容描述参考 [reference/sprite-briefs.md](reference/sprite-briefs.md)。

## 目录

| 路径 | 内容 |
|---|---|
| `assets/world/` | 地图桌世界：`index.js` 入口加 10 个 ES module（共 11 个模块），`textures/` 三张纹理，`asset.json` 元数据。整目录拷进工程，保持结构不变，`index.js` 用 `import.meta.url` 找纹理 |
| `assets/plates/` | 九种中文纸牌：`plates.js`、`plates.css`、`asset.json`。`plates.js` 用 `import.meta.url` 找样式表 |
| `reference/sprite-briefs.md` | 纸片内容描述，作生图提示参考，不含图片 |

## 随仓纹理

| WebP 路径 | 内容 | 来源 | 随仓许可 | SHA-256 |
|---|---|---|---|---|
| `assets/world/textures/fog.webp` | 雾层透明度纹理 | 本项目程序绘制的雾纹 | Apache-2.0 | `c8199c4328dee39ca24ed913afb9e045f7ff6faa598a25b7cf43e3d8e1f29750` |
| `assets/world/textures/paper-grain.webp` | 纸纤维凹凸纹理 | 由[素纸纹理 Paper002][paper]（CC0-1.0）高通处理得到 | CC0-1.0 | `d9cf5815059a77dfba5bdbdc7e83c0f24d328f1dca03dc2a7ab7aeda66174d4e` |
| `assets/world/textures/wood.webp` | 深胡桃木桌纹理 | 本项目程序绘制的木纹 | Apache-2.0 | `0fce7047f3787bc2043be81a0c32289b49a01b574bf0585911c79378fb0b99cf` |

## 作品自备素材

- 每件纸片记录来源（原图链接或生成记录）、发布许可和文件摘要，随作品工程保存。
- 透明底 WebP，去多余透明边，按画面近景实际使用的长边取样。
- 人物、队伍和骑兵纸片不能水平翻转；爆炸、烟和火光可以翻转。
- 地名优先用 DOM 纸牌；素材图里出现的可读字列入文字清单。

[paper]: https://commons.wikimedia.org/wiki/File:Paper002_4K_Color.jpg
