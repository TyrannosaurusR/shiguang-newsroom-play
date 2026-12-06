# 時光新聞局（遊戲 Demo）

時報資訊 STP 產學專案「AI × RAG 新聞歷史挑戰賽」的遊戲 Demo，部署在 GitHub Pages。目前有兩個版本並存，比較後再決定用哪一版：

| 版本 | 網址 | 內容 |
|---|---|---|
| World Café 版 | https://tyrannosaurusr.github.io/shiguang-newsroom-play/ | 開場卡、新手引導、查案提示；實習記者與吉祥物合為「時寶」 |
| v2 流言對決版 | https://tyrannosaurusr.github.io/shiguang-newsroom-play/v2/ | 卡牌對決玩法：點人物卡問話、蒐集線索卡，兩張合成線索鍊／鐵證，再用回合制卡牌否決流言局的假快訊；外殼沿用手遊介面（職涯地圖、存款、簽到、衣櫃、排行榜）；第 1 關是新手訓練（板南線），第 2 關是「新店線南段提前三週通車」 |

- 這個 repo 只放組好的遊戲檔。v2 的原始碼、建置與測試在私人 repo `duel-version` 分支的 `對戰版/`。
- 題目內容改寫自 Taipei Times 1999 年報導，僅供示範；正式版改用時報資訊中文原報導。排行榜是示範資料，存款與收集只存在玩家自己的瀏覽器，兩個版本各用各的存檔，不會互相覆蓋。
- 素材出處見各版本的 `CREDITS.md`。
