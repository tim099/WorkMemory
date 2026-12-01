---
id: pitfall_falls-shading
topic: blocksail-hgrid
title: 瀑布演出的判斷與坑（湖岸白點、fdbg、藏著的面板）
type: pitfall
status: active
created_at: 2026-12-02
created_by: unknown
links: []
related_docs: []
---

瀑布的演出（TASK-1444，docs/HGRID.md §8.27）只換著色器：照畫出來的水面坡判（湖接河的牆 vLv 介於 0、1 照畫面法線；河照頂點地表坡）；坡上一格半要是水、沒湖面的水要是窄的河（左右 25 m 有岸）、湖岸往上斜那條（vHd 比 vLfH/vLf 高）不算。崖下白沫、水霧走 world/hfalls.js（falls.json ＋ falls_lake.json，鏡頭 6 km 內 16 座）。

坑：
- 湖面上照「頂點地表坡」＝湖底的坡 ⇒ 湖岸整圈急流白點。湖面上一律照畫出來的面。
- 判斷類的著色器先加 ?fdbg=1 塗色模式再調，靜態截圖看不出是哪一層判錯。
- 預覽面板藏著時 rAF 不跑：頁面開之前沒換 setTimeout ⇒ __hg 一直沒有；先換再等。
- 網址直接給山裡近景 ⇒ 以前高度檔沒載就當 0 m、鏡頭在地底（已修：setView 去載）。
- 水霧用「視線穿過的長度」⇒ 半徑處斷掉，一顆硬邊球；改高斯。
- hgrid_rsim_export.cjs 重匯出會整個換掉 water.json ⇒ lakes、flood、fallsLake、n 要各自重跑補回。
