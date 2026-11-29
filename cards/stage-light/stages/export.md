# stage-light · 渲染阶段

- 前提：分镜与资产需求单已批准、代码自检通过（`npx hyperframes check` 0 错误、三点截图正确、重复 seek 帧一致）。
- 渲染：在工程目录执行 `npx hyperframes render -o out/<片名>.mp4`；需要 Node.js ≥ 22 与 FFmpeg。
- 渲染前确认 `vendor/`、`fonts/`、图片与音轨全部在工程本地，页面不访问网络。
- 声音与字幕：本卡默认开字幕与结构音效；以实际采用的音频和 `timings.json` 为准，未连续试听前不声称声画已验证。
- 交付前完整看一遍成片、听一遍声音；截图检查不能代替连续观看。
