---
id: knowhow_river-bank-ramp
topic: blocksail-world-globe
title: 河岸鋸齒是挖河丟掉的：改照離岸距離畫斜坡
type: knowhow
status: active
created_at: 2026-11-09
created_by: unknown
links: []
related_docs: []
---

河岸的鋸齒是挖河時丟掉的（2026-11-08，Blocksail main 827f1a64，WORLD_FORMAT §21「河岸線」）。

- 根源在 world/terrain.js carveWater，不在 Blockside 渲染：以前每個取樣點只分「在河裡」（水面 − 0.3）和「在岸上」（水面 + 0.6）⇒ 水線一律落在濕乾兩點之間固定的位置，跟著格子一格一格折。渲染端的對角線、Hermite 細分、雜訊、水面網格外擴都只是在磨這份階梯。
- 解法：岸線兩側各 R = max(4 m, 1.5 × 格距) 內，高度照離河道邊的有號距離畫直線斜坡（水裡到 −RIM、岸上到 +RIM）。湖照舊。
- 量法：scratchpad rv/edge_probe.cjs（node 生一片格子、沿列沿行找水線、量離向量岸線的有號距離；Q=1 模擬分米存）。奧薩馬河 4 m 格 sd 0.75 ⇒ 0.4 m，16 m 格 2.8 ⇒ 1.5 m。
- 實測不用重烘：遊戲的海圖塊是 mapgen_worker 執行時照 terrain.js 生的、快取指紋抓的是檔案內容 ⇒ 測試伺服器把 /world/terrain.js 換成實驗版就看得到（換一個 origin 避開瀏覽器的 HTTP 快取）。
- 收進來要整輪重烘（terrain.js 在城鎮取樣、深海層、導航網的指紋裡）：3 h 25 min；航線逐點不變、只換指紋；規劃只有聖多明哥變（plan_delta 補開局檔）。
- 還沒看：Tim 在航海模式的近景；渲染端河岸那幾層雜訊之後可以考慮減弱。
