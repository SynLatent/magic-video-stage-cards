# 纸片内容描述（生图参考）

下表整理自本卡原示范片（1805 年三皇会战）用过的 39 张纸片，只保留内容描述，作为生成或绘制同类纸片时的提示参考。图片不随仓附带；用于其他战役时，按自己的事实表与史实底线表改写年代、服色、旗帜与人物。

## 通用画风

```text
剪纸立牌风格的历史纸片，低饱和色，纸面颗粒，细墨线勾边，奶白色模切白边，
透明背景，正侧面平视，人物的脚、马蹄和车轮画完整，画面内不要文字、水印和边框。
```

- 交付透明底 WebP，去多余透明边，按画面近景实际使用的长边取样。
- 同一人物先定一张「母版」，其余姿态都以母版为准，保持脸、帽、服装一致。
- 人物、队伍、骑兵不能水平翻转；爆炸、烟和火光可以翻转。
- 生成后逐件核对帽型、军服、旗帜、朝向与人物在场，记录出处与许可。

## 爆炸、烟与火

| 纸片 | 内容描述 | 备注 |
|---|---|---|
| blast-earth-a | 宽扇形土块、雪块、灰烟，中间一大团纸焰；底边平 | 落地爆炸；纸焰画风对齐 campfire-flame，生成后按透明边裁切 |
| blast-earth-b | 窄高土柱加黑烟，底部小焰，带一小条雪地 | 同上 |
| blast-shell | 圆形纸焰星芒，外围灰白烟环、几片碎片 | 空中开花用 |
| blast-smoke | 爆后深灰烟柱，底部微弱余烬，带一小条地面 | 接在爆炸图之后 |
| muzzle-flash | 枪炮口火光：起点在左缘中部，根部白烟团；火舌较长 | 用时按需缩短或缩放 |
| volley-smoke | 长条撕纸硝烟带，左端细长渐薄 | 齐射后留在队前，慢慢散开 |
| campfire-flame | 单片纸火苗 | 篝火、燃烧用 |
| campfire-logs | 石圈、交叉木柴、余烬，无火苗 | 与 campfire-flame 叠用 |

## 人物

| 纸片 | 内容描述 | 视觉核对 |
|---|---|---|
| napoleon2-master | 人物母版：成年比例，素黑双角帽横戴、小帽徽，灰大衣敞开，红领深绿近卫猎骑兵上校服，胸前银星；脸略显年轻 | [勒菲弗肖像][nap]、[格罗会面画][meeting] |
| napoleon2-greet | 与母版同一人，右手前伸、左手背后；胸星略大 | 以母版为准 |
| napoleon2-telescope | 与母版同一人，双手举铜望远镜 | 以母版为准 |
| napoleon2-horse | 与母版同一人骑深枣红马慢步，双手持缰；下缘留白很少 | 马的画法参照 cavalry-french-cuirassiers |
| napoleon2-horse-telescope | 深枣红马、黑鬃，一只前蹄抬起，骑者右手持望远镜；马相对人略小（绘本比例） | 同上 |
| franz-greet | 弗朗茨二世问候立像；帽羽红白色 | [弗朗茨肖像][franz]、[格罗会面画][meeting] |
| staff-riders | 两名参谋骑手，白羽双角帽、金绣蓝服，一人前指 | [会战骑兵版画][cavalry] |

## 步兵队伍

| 纸片 | 内容描述 | 视觉核对 |
|---|---|---|
| troops-french-advance | 法军两排六人端刺刀快步，前头军官举刀 | [法军军服版画][fr] |
| troops-french-column-blue | 深蓝服色法军纵队，白菱形鹰旗 | 旗式按史实底线表核对 |
| troops-french-defend | 法军两跪两立，一支枪口有烟团 | [法军军服版画][fr] |
| troops-french-volley | 法军一排六人齐射，枪口小火光与白烟 | [法军军服版画][fr] |
| troops-russian | 俄军步兵一排五人，向左走 | 时代风格参考[俄军版画][ru] |
| troops-russian-advance | 俄军军官在前举剑，七名步兵两列端刺刀快步 | 风格对齐 troops-russian |
| troops-russian-column | 俄军约二十人密集纵队，白旗黑双头鹰 | 风格对齐 troops-russian |
| troops-russian-retreat | 俄军撤退队伍；一支掉落的枪略低于脚底线 | 风格对齐 troops-russian |
| troops-russian-volley | 俄军一排六人齐射，深绿衣、黑双角帽带黄穗 | 风格对齐 troops-russian |
| troops-austrian | 奥军步兵一排五人，戴皮盔，向左走 | 时代风格参考[奥军版画][au] |
| troops-austrian-column | 奥军约二十人，黄底黑双头鹰旗（1805 普通团旗式样） | 风格对齐 troops-austrian |
| troops-austrian-retreat-dark | 奥军撤退队伍；皮盔偏铜色，头盔铜饰压暗 | 风格对齐 troops-austrian |
| troops-austrian-volley | 奥军一排六人齐射，白衣，黑皮盔带黄铜前牌和黑黄毛冠 | 风格对齐 troops-austrian |

## 骑兵与火炮

| 纸片 | 内容描述 | 视觉核对 |
|---|---|---|
| cavalry-french-cuirassiers | 三骑胸甲骑兵，钢盔铜冠黑马鬃，举刀；刀略弯 | [会战骑兵版画][cavalry] |
| cavalry-russian-dragoons | 三骑龙骑兵，深绿衣红领，黑皮盔高马尾冠，举刀 | [会战骑兵版画][cavalry] |
| french-gun-crew | 橄榄绿炮架（1805 法军格里博瓦尔炮），三名炮手都在炮后左侧（扛推弹杆、抱炮弹、举火绳杆点火），炮口前空着 | 构图参考[勒热纳会战画][lejeune] |
| cannon-wreck-allied | 奥军赭黄炮架整门侧翻、一只断轮立在旁边，带薄雪 | 另一朝向可用镜像 |

## 道具与场景

| 纸片 | 内容描述 | 视觉核对 |
|---|---|---|
| prop-burnt-mill | 被烧毁的磨坊 | [格罗会面画][meeting] |
| prop-ice-crack | 俯视角度的结冰池塘裂纹 | 无参考图 |
| prop-letter-quill | 带火漆的信和羽毛笔 | [1849 年信纸背面][letter] |
| village-church | 村庄教堂，钟楼带深色洋葱顶 | 画风对齐 prop-burnt-mill |
| village-cottage | 白墙红瓦农舍，右侧一截矮石墙 | 画风对齐 prop-burnt-mill |
| tree-orchard | 冬季果树 | 画风对齐 prop-burnt-mill |
| tree-poplar | 高瘦白杨 | 画风对齐 prop-burnt-mill |

## 视觉核对原件（公共领域 / CC0）

[nap]: https://commons.wikimedia.org/wiki/File:Portrait_de_Napol%C3%A9on_Ier_(1769-1821),_en_uniforme_de_colonel_des_chasseurs_de_la_Garde,_P1068_(1_of_2).jpg
[meeting]: https://commons.wikimedia.org/wiki/File:Gros_-_Entrevue_-_1812.jpg
[fr]: https://commons.wikimedia.org/wiki/File:France,_1805-1814_(NYPL_b14896507-1638770).jpg
[ru]: https://commons.wikimedia.org/wiki/File:Russia,_1802-1805_(NYPL_b14896507-1605632).tiff
[au]: https://commons.wikimedia.org/wiki/File:Erd%C3%B6dy_Husaren_No._9._1783-1805_(NYPL_b14896507-90340).tiff
[franz]: https://commons.wikimedia.org/wiki/File:Kaiser_Franz_II_um_1800.jpg
[cavalry]: https://commons.wikimedia.org/wiki/File:Bataille_d%27Austerlitz,_2_d%C3%A9cembre_1805.jpg
[lejeune]: https://commons.wikimedia.org/wiki/File:Austerlitz-lejeune.jpg
[letter]: https://commons.wikimedia.org/wiki/File:Correspondence_-_Lesquereux_(Leo)_and_Engelmann_(George)_(Feb_07,_1849_(1)_verso)_BHL43677647.jpg

- 勒菲弗《拿破仑一世》（CC0）、格罗《拿破仑与弗朗茨二世会面》、法军近卫掷弹兵版画、俄军骠骑兵版画、奥军第 9 骠骑兵团版画、弗朗茨二世胸像、会战骑兵版画、勒热纳《奥斯特里茨战役》、1849 年信纸背面（以上为公共领域）。
- 俄、奥两张版画是骑兵资料，作时代风格参考；步兵军服与帽型另按史实底线表核对。
