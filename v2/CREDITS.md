# 素材來源與授權（流言對決：對戰版，外殼沿用完整版D）

| 項目 | 來源 | 作者 | 授權 |
|---|---|---|---|
| assets/bgm_mystery.mp3（神秘曲：首頁、任務委託、第一關、結算、檔案庫） | OpenGameArt「Unsolved Investigation」 https://opengameart.org/content/unsolved-investigation （原檔 WAV，存在 `tools/music_src/`） | isaiah658 | CC0 |
| assets/bgm_tension.mp3（急促曲：第二關、第三關） | OpenGameArt「Suspicious Loop」 https://opengameart.org/content/suspicious-loop （原檔 sus_corner_loop.mp3，存在 `tools/music_src/`；沒有用 RPG原型 裡加過「老唱片」濾波的 case_paper.mp3） | Hazmat Harry | CC0 |
| 明體（內嵌在 index.html） | Noto Serif TC 可變字型 https://github.com/google/fonts/tree/main/ofl/notoseriftc （原檔與授權全文在 `tools/fonts/`），以 `tools/build.py` 固定成 400、700 兩個字重，只留頁面用到的字 | Google（Noto 專案；與 Adobe 思源宋體同源） | SIL OFL 1.1 |
| assets/scene_station_office.jpg（第二關場景圖） | Google Gemini 依 v2 原型的 SVG 構圖重繪（`../gemini生圖測試/結果/有給SVG參照的 Gemini.jpg`），以 `tools/make_assets.py` 縮成寬 1200 | AI 生成 | 依 Gemini 使用條款；沒有查證商用條款 |
| assets/cases/<案件 id>.webp（章節插圖 6 張，主畫面輪播；2026-12-01 起改用案件命名，例如 bannan.webp，內容沒動；第 2 關 xindian.webp 還沒生成，先用暫代圖） | 2026-12-01 由團隊用 Google Gemini 生成，提示詞見 `tools/case_art_prompts.md`；原圖和說明在 `tools/case_art/` | AI 生成 | 依 Gemini 使用條款；沒有查證商用條款 |
| assets/avatar_xiaoan.jpg（小安頭像） | 跟 v2 原型版本 C 一樣，從隊友的 mockup（`../image.png`）裁出，以 `tools/make_assets.py` 產生 | 隊友的 mockup（AI 生成） | 團隊內部素材 |
| assets/mascot/*.webp（時寶貼紙，12 個姿勢 × 3 套皮膚） | 團隊提供的貼紙圖（原檔存在 `tools/mascot_sheet.png`），以 `tools/make_mascot.py` 切成 12 張、白底改透明、補白色外框；黃色偵探裝、粉色兩套皮膚是程式只替西裝重新上色 | 團隊提供（原作者與授權請使用者補上） | 團隊內部素材 |
| 聖誕帽、6 種萌寵頭像 | 本專案用 SVG 自繪（在 index.html 裡） | 本專案 | — |
| 題目內容 | 改寫自 Taipei Times 1999.11.10、1999.12.20、1999.12.25 三篇報導（連結在遊戲結算頁）。第 2 關「新店線南段提前三週通車」只用 `../出題試跑/facts.json` 裡 usable 的事實（主要是 1999.11.10 那篇），每句都標事實編號，`tools/check_facts.js` 逐句比對數字和日期 | Taipei Times | 示範用，正式版改用時報資訊中文原報導 |
| 新手引導（第 1 關新手訓練的遮罩聚光、說明泡泡） | 新手引導的做法參考隊友的 World Café 版（`add-version-d` 分支的 `.coach`／`.coach-ring`／`.coach-tip`），改寫成每個新動作第一次出現時才引導 | 隊友 | 團隊內部 |
| 插圖（捷運、報紙、日曆、筆） | 本專案用 SVG／CSS 自繪（沿用正式版，改成夜色與紙本色票） | 本專案 | — |

倒數計時的等寬字、小安值班簿的楷書都用玩家電腦上的系統字型，沒有內嵌。

配樂注意（2026-11-30）：
- 兩首的授權頁面都在 2026-11-30 開過，確認是 CC0、作者如上。Spy Loop（wipics）授權有疑慮，沒有採用。
- `tools/make_music.py` 只做純增益（ffmpeg `volume`，不用 loudnorm，以免破壞循環接點），轉成 96 kbps MP3：
  - 神秘曲：原檔 −21.0 LUFS，−1.0 dB → −22.5 LUFS，真峰值 −10.6 dBTP，長 48.00 秒；
  - 急促曲：原檔 −21.9 LUFS，−0.1 dB → −22.4 LUFS，真峰值 −7.1 dBTP，長 44.36 秒。
- **只量過響度、沒聽過。** 時間壓力的滴答聲用 Web Audio 即時合成，沒有外部檔案。

## 對戰版新增

| 素材 | 來源 | 授權 |
|---|---|---|
| 對決場景（等角地板、捷運站擺設）、人形立牌、流言局剪影、線索圖示（`assets/battle/`） | 本專案 SVG 暫代圖，由 `tools/make_battle_assets.js` 產生；之後換正式美術 | 本專案 |
| 關卡內容（`cases/*.json`） | 改寫自 Taipei Times 1999 年報導（A2 1999-12-25、A3 1999-11-10）；人物台詞只用原報導寫到的內容，`tools/check_case.js` 比對 | 示範用 |
| 「自述／出示快訊／指路／依據」四種提問、損毀快訊的概念 | 沿用組內「事實特派員」原型 | 本專案 |

## 卡片版型參考
- 卡片的版面配置（左上數字圓圈＋旗子形卡名、滿版插圖、下方白底文字框）參考 M.A. GUAX 的 [Basic TCG Figma Template](https://maguax.itch.io/basic-tcg-figma-template)（作者註明「feel free to use as you want」）。只參考版型，沒有使用它的檔案或插圖；卡片全部用 CSS 畫。
