# 给 Gemini 的补图提示词

把下面「提示词正文」整段复制给 Gemini（需要能读写本仓库、能联网的 Gemini CLI / Code Assist 一类环境）。如果一次处理不完，可以只贴「第 1—3 部」或「第 4—6 部」的清单分批进行。

---

## 提示词正文

你是这个仓库（静态网页，中文 JOJO 同人人格测试）的素材整理助手。任务：为 `assets/characters/manifest.json` 中 `placeholder: true`、`image` 为空的 81 个角色**查找并接入已公开的官方/原作立绘**，替换现在的「汉字占位方块」。

### 硬性规则（必须遵守，违反任意一条就跳过该角色）

1. **只用真实存在的官方或原作图片**，来源优先级：
   1. 官方游戏宣传立绘（如 JoJo's Bizarre Adventure: All-Star Battle R 官网 `jojoasbr.bn-ent.net`、Eyes of Heaven 等）
   2. 官方动画网站角色页（`jojo-portal.com/anime/.../character/...`）
   3. 原作漫画图（JoJo's Bizarre Encyclopedia / `jojowiki.com` 的 Infobox 图）
2. **严禁使用 AI 生成、AI 重绘、AI 扩图或同人图**。也不要让任何图像模型「画」这些角色。找不到合格图片就保留占位，并在报告里注明「未找到」。
3. 不改动图片内容（不加滤镜、不换背景、不修饰），只允许裁切留白、缩放和格式压缩。
4. 必须核对图片确实是该角色（同名角色、不同部的同一人物要分清，例如 `joseph3` 是第三部老年乔瑟夫，`polnareff5` 是第五部的波鲁那雷夫，`dio` 是第一部人类/吸血鬼时期的 DIO）。拿不准就跳过。
5. 不要修改 `data.json`、`app.js`、`engine.js`、`styles.css`。只改图片文件、`manifest.json`，再用脚本重新生成 `art.js`。

### 每个角色的操作步骤

1. 打开清单里给出的 `sourcePage`（已有的参考页），先在那里找图；没有合适的，再按上面的来源优先级找其他官方页面。
2. 优先选**透明背景全身立绘**；没有的话选原作漫画的角色图（半身也可以），并标记为 fallback。
3. 输出两个文件（WebP，质量约 82）：
   - 大图 `assets/characters/<id>.webp`：高度约 1350px，宽度按比例，保留透明通道；
   - 缩略图 `assets/characters/<id>-thumb.webp`：高度约 400px。
   - 裁掉四周大块透明留白，但不要裁到角色身体。
4. 更新 `manifest.json` 中该角色的条目，字段格式与已有角色（例如 `jonathan`、`yasuho`）保持一致：
   - 删除 `placeholder` 字段（或设为 `false`）；
   - `image`、`thumbnail`：上面两个文件的相对路径；
   - `sourcePage`：图片所在页面 URL；`sourceImage`：原图直链；`sourceTitle`：来源名称；
   - `credit`：版权署名（参考已有条目的写法，例如 `©Hirohiko Araki & LUCKY LAND COMMUNICATIONS / SHUEISHA ...`）；
   - `rightsStatus`：照抄已有条目的说明（受版权保护、未获得再分发授权）；`rightsUnknown: true`；
   - `format`：一句话描述，例如 `transparent full-body official game promotional render` 或 `manga character crop`；
   - `fallback`：官方全身立绘填 `false`，漫画截图或半身图填 `true`，并补一句 `fallbackReason`；
   - `width`、`height`（处理后尺寸）、`originalSize`（原图尺寸）、`fileBytes`、`sha256`（大图文件的）；
   - `visuallyVerified: true`（仅当你确认过图片就是该角色）。
5. 全部完成后运行：
   ```bash
   npm run sync-data   # 由 manifest.json 重新生成 art.js
   npm test            # 必须全部通过
   ```
6. 在 `assets/characters/RIGHTS.md` 的占位角色列表里，删掉已经补上图片的角色 ID。

### 视觉要求（与网站风格一致）

- 网站卡片用 `object-fit: contain`、顶部对齐，背景是浅紫/橙/黄绿等纯色加网点。**透明背景**的图效果最好；如果只能拿到白底或带场景的图，就选主体清楚、背景干净的那张。
- 尽量选**全身、姿势有张力**的立绘（JOJO 立）；同一部的角色尽量用同一来源，画风统一。
- 替身本身作为条目的（`gold_experience_requiem`、`silver_chariot_requiem`、`anubis`），用替身/物件本体的官方图。

### 完成后给我一份报告

用表格列出每个角色：`id` | 结果（已补 / fallback / 未找到）| 来源 URL | 备注。并单独列出所有「未找到」的角色。

### 待补角色清单（81 个）

| 部 | id | 名称 | 参考页面 |
|---|---|---|---|
| 1 | `dio` | 迪奥·布兰度（第一部） | https://jojoasbr.bn-ent.net/character/character.php?chara=a248g59p |
| 2 | `stroheim` | 鲁道夫·冯·史特雷海姆 | https://jojo-portal.com/anime/pb-bt/character/bt/04/ |
| 2 | `esidisi` | 艾西迪西 | https://jojoasbr.bn-ent.net/character/character.php?chara=n28tsuvd |
| 2 | `suzi_q` | 丝吉 Q | https://jojowiki.com/File:Suzi_Q_BT_Infobox_Anime.png |
| 2 | `santana` | 桑塔纳 | https://jojowiki.com/File:Santana_Infobox_Anime.png |
| 3 | `hol_horse` | 霍尔·荷斯 | https://jojowiki.com/Hol_Horse |
| 3 | `midler` | 蜜特拉 | https://jojowiki.com/Midler |
| 3 | `nena` | 妮娜 | https://jojowiki.com/Nena |
| 3 | `steely_dan` | 钢铁阿丹 | https://jojowiki.com/Steely_Dan |
| 3 | `forever` | 弗雷弗（猩猩） | https://jojowiki.com/Forever |
| 3 | `joseph3` | 乔瑟夫·乔斯达（第三部） | https://jojo-portal.com/anime/sc/character/04/ |
| 3 | `zz` | ZZ | https://jojowiki.com/ZZ |
| 3 | `enya` | 恩雅婆婆 | https://jojowiki.com/Enya_the_Hag |
| 3 | `j_geil` | J·凯尔 | https://jojowiki.com/J._Geil |
| 3 | `mannish_boy` | 曼尼什男孩 | https://jojowiki.com/Mannish_Boy |
| 3 | `rubber_soul` | 拉巴索尔 | https://jojowiki.com/Rubber_Soul |
| 3 | `devo` | 诅咒的迪波 | https://jojowiki.com/Devo_the_Cursed |
| 3 | `gray_fly` | 格雷·弗莱 | https://jojowiki.com/Gray_Fly |
| 3 | `captain_tennille` | 冒牌提尼尔船长 | https://jojowiki.com/Impostor_Captain_Tennille |
| 3 | `arabia_fats` | 阿拉比亚·法茨 | https://jojowiki.com/Arabia_Fats |
| 3 | `cameo` | 卡梅欧 | https://jojowiki.com/Cameo |
| 3 | `ndoul` | 恩多尔 | https://jojowiki.com/N%27Doul |
| 3 | `oingo` | 欧因哥 | https://jojowiki.com/Oingo |
| 3 | `boingo` | 波因哥 | https://jojowiki.com/Boingo |
| 3 | `anubis` | 阿努比斯神（妖刀本身） | https://jojowiki.com/Anubis |
| 3 | `mariah` | 玛莱雅 | https://jojowiki.com/Mariah |
| 3 | `alessi` | 阿雷西 | https://jojowiki.com/Alessi |
| 3 | `daniel_darby` | 丹尼尔·J·达比 | https://jojowiki.com/Daniel_J._D%27Arby |
| 3 | `pet_shop` | 宠物店（猎鹰） | https://jojowiki.com/Pet_Shop |
| 3 | `telence_darby` | 泰伦斯·T·达比 | https://jojowiki.com/Telence_T._D%27Arby |
| 3 | `vanilla_ice` | 瓦尼拉·艾斯 | https://jojowiki.com/Vanilla_Ice |
| 4 | `yukako` | 山岸由花子 | https://jojo-portal.com/anime/du/character/13/ |
| 4 | `hayato` | 川尻早人 | https://jojo-portal.com/anime/du/character/17/ |
| 4 | `reimi` | 杉本铃美 | https://jojo-portal.com/anime/du/character/19/ |
| 4 | `keicho` | 虹村形兆 | https://jojo-portal.com/anime/du/character/21/ |
| 4 | `angelo` | 片桐安十郎（安杰罗） | https://jojo-portal.com/anime/du/character/20/ |
| 4 | `mikitaka` | 支仓未起隆 | https://jojo-portal.com/anime/du/character/12/ |
| 4 | `tonio` | 托尼欧·托拉萨迪 | https://jojo-portal.com/anime/du/character/15/ |
| 4 | `yuya` | 喷上裕也 | https://jojo-portal.com/anime/du/character/26/ |
| 4 | `shigechi` | 矢安宫重清（重仔） | https://jojo-portal.com/anime/du/character/11/ |
| 5 | `fugo` | 潘纳科达·福葛 | https://jojo-portal.com/anime/gw/character/06/ |
| 5 | `trish` | 特里休·乌纳 | https://jojo-portal.com/anime/gw/character/07/ |
| 5 | `diavolo` | 迪亚波罗 | https://jojo-portal.com/anime/gw/character/08/ |
| 5 | `doppio` | 维内加·多比欧 | https://jojo-portal.com/anime/gw/character/09/ |
| 5 | `risotto` | 里苏特·涅罗 | https://jojo-portal.com/anime/gw/character/15/ |
| 5 | `prosciutto` | 普罗修特 | https://jojo-portal.com/anime/gw/character/18/ |
| 5 | `ghiaccio` | 加丘 | https://jojo-portal.com/anime/gw/character/21/ |
| 5 | `polnareff5` | 简·皮耶尔·波鲁那雷夫（第五部） | https://jojo-portal.com/anime/gw/character/14/ |
| 5 | `gold_experience_requiem` | 黄金体验镇魂曲 | https://jojowiki.com/File:GER_Infobox_Anime.png |
| 5 | `silver_chariot_requiem` | 银色战车镇魂曲 | https://jojowiki.com/File:Chariot_Requiem_Infobox_Anime.png |
| 5 | `pesci` | 贝西 | https://jojo-portal.com/anime/gw/character/19/ |
| 5 | `melone` | 梅洛尼 | https://jojo-portal.com/anime/gw/character/20/ |
| 5 | `formaggio` | 霍尔马吉欧 | https://jojo-portal.com/anime/gw/character/16/ |
| 5 | `illuso` | 伊鲁索 | https://jojo-portal.com/anime/gw/character/17/ |
| 6 | `anasui` | 纳西索·阿纳苏 | https://jojo-portal.com/anime/so/character/06/ |
| 6 | `emporio` | 恩波里欧·阿尔尼诺 | https://jojo-portal.com/anime/so/character/04/ |
| 6 | `gwess` | 古艾丝 | https://jojo-portal.com/anime/so/character/09/ |
| 6 | `versus` | 多纳泰罗·凡苏斯 | https://jojo-portal.com/anime/so/character/23/ |
| 6 | `rikiel` | 里奇艾尔 | https://jojo-portal.com/anime/so/character/22/ |
| 6 | `johngalli_a` | 约翰·格里·A | https://jojo-portal.com/anime/so/character/10/ |
| 6 | `miu_miu` | 缪缪 | https://jojo-portal.com/anime/so/character/20/ |
| 6 | `ungalo` | 盎格鲁 | https://jojo-portal.com/anime/so/character/21/ |
| 7 | `lucy_steel` | 露西·史提尔 | https://jojo-portal.com/anime/sbr/character/04/ |
| 7 | `ringo` | 林可·罗德艾根 | https://jojowiki.com/File:Ringo_Roadagain_Infobox_Manga.png |
| 7 | `wekapipo` | 威卡毕博 | https://jojowiki.com/File:Wekapipo_Infobox_Manga.png |
| 7 | `mountain_tim` | 曼登·提姆 | https://jojo-portal.com/anime/sbr/character/08/ |
| 7 | `sandman` | 砂男 | https://jojo-portal.com/anime/sbr/character/06/ |
| 7 | `pocoloco` | 波克洛克 | https://jojo-portal.com/anime/sbr/character/07/ |
| 7 | `steven_steel` | 史蒂芬·史提尔 | https://jojo-portal.com/anime/sbr/character/05/ |
| 7 | `blackmore` | 布拉克摩亚 | https://jojowiki.com/File:Blackmore_Infobox_Manga.png |
| 8 | `norisuke4` | 东方宪助（四代目） | https://jojowiki.com/File:Norisuke_Higashikata_IV_Infobox_Manga.png |
| 8 | `joshu` | 东方常秀 | https://jojo-portal.com/about/jl/ |
| 8 | `kei` | 虹村京 | https://jojowiki.com/File:Kei_Nijimura_Infobox_Manga.png |
| 8 | `kaato` | 东方花都 | https://jojowiki.com/File:Kaato_Higashikata_Infobox_Manga.png |
| 8 | `hato` | 东方鸠 | https://jojowiki.com/File:Hato_Higashikata_Infobox_Manga.png |
| 8 | `mitsuba` | 东方蜜叶 | https://jojowiki.com/File:Mitsuba_Higashikata_Noseless_Infobox_Manga.png |
| 8 | `yotsuyu` | 八木山夜露 | https://jojowiki.com/File:Yotsuyu_Yagiyama_Infobox_Manga.png |
| 9 | `charming_man` | 魅力男 | https://jojowiki.com/File:Charming_Man_Infobox_Manga.png |
| 9 | `lulu` | 露露 | https://jojowiki.com/File:Lulu_Infobox_Manga.png |
| 9 | `bobby_jean` | 鲍比·吉恩 | https://jojowiki.com/File:Bobby_Jean_Infobox_Manga.png |
| 9 | `acca_howler` | 阿卡·豪勒 | https://jojowiki.com/File:Hacca_Howler_Infobox_Manga.png |
