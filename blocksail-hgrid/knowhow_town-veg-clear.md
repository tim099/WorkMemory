---
id: knowhow_town-veg-clear
topic: blocksail-hgrid
title: 城鎮的植物退讓：記憶體現算、不寫磁碟
type: knowhow
status: active
created_at: 2026-12-12
created_by: unknown
links: []
related_docs: []
---

城鎮的植物退讓（HTOWN §32、PLANTS「城鎮的植物退讓」，main 4b3258dc3）。

- 拍板（Tim 2026-12-12）：只清有東西的地方，整過地、沒蓋東西照樣長樹；不要「擺建築、蓋路要延遲幾秒」。
- 做法：一塊植物（第 12 層節點）＝ 第 21 層一個檔 ⇒ htown_content.vegTile 每格離城鎮內容幾公尺 ⇒ hplant tileJob 照樹冠半徑跳過；hglobe：內容到齊才種、簽名換了先篩（同一張畫面）、變遠才重擺。
- 為什麼不寫磁碟：htown_tile_bake --tiles 一個檔量到 2.0 秒（資料 0.0 MB ⇒ 時間在啟動、載入）；vegTile 現算一塊 1～2 ms ⇒ 烘焙層就是記憶體那一份。
- 坑：
  - 光柵化照「整條路的外框」⇒ 長路外框大好幾倍、每格又跟每一段比 ⇒ 4～68 ms；一段一段框、不配置陣列 ⇒ 1～2 ms（逐格相同）。
  - hglobe plantSort 會重排 res.I／res.S ⇒ 每棵附加的欄位（VC、VP）要跟著一起排，不然篩錯樹。
  - 整地範圍 ≠ 要清的範圍：生成的路、廣場不整地。
- 自檢：tools/hplant_check.cjs ⑩（子集、樹冠內外、整塊路面 0 棵、沒有內容 null）。量具：scratchpad plaza/veg_time.cjs、shot.cjs（EXTRA="&plants=1"、LIVE=<item id> 即時蓋拆一條路）。
