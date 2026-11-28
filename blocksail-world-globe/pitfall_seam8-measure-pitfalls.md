---
id: pitfall_seam8-measure-pitfalls
topic: blocksail-world-globe
title: 接縫第八輪的量法坑（畫圖裁切、cp950、量哪些邊、最粗層變動）
type: pitfall
status: active
created_at: 2026-11-28
created_by: unknown
links: []
related_docs: []
---

TASK-1303 第八輪（2026-11-28）踩到的量法坑：
1. **畫陸海對照不要用 clip_by_rect 裁大陸再 ax.fill**：GEOS 裁幾百萬點的大陸環會塗錯（蘇伊士那張把 Manzala 潟湖整片塗成陸，資料其實是海）。改成格子逐點判「包住它的最深那一圈是陸是水」（grid_sheet.py）。
2. **框裡判寬窄（開運算）要在大一圈的框裡做**：只在框裡判 ⇒ 框邊把寬的潟湖切成細條、被當成窄水道一起填掉，留一條直邊。
3. **python -I 一定加 -X utf8**：seams_tiles 跑了 2 小時 8 分，最後 print 撞 cp950 沒寫出 json。照舊指令抄要先看有沒有 -X utf8。
4. **edge_local 量 247 處跑超過 2 小時**；只量要看的那幾處（hits 子集）十幾分鐘。全範圍邊改用 seam_scan.py（讀底稿、7 分鐘、所有範圍檔目錄一起算，含第七輪的圓、早期補批 fix-*）。
5. **seams_tiles 只量 OSM 批的邊**：早期補批 fix-* 邊上的 776 段、183 km 從來沒量過。「接縫剩多少」要說清楚量的是哪幾份範圍檔。
6. **在 pkl 上改環、再重建世界 ⇒ 最粗那層（tiles/0/0/0.js）也會變** ⇒ 規劃、導航、海圖塊指紋全部過期、整串重烘 6 小時。小改也一樣。
7. GEOS 重組大陸環會順手清掉「去了又折回來」的零寬尖刺（coast-1 少 2,054 點）⇒ 斷點讀數會無故變 0，不是改壞，查 ring_near.py 前後逐點比。
8. 背景在跑世界重建時，別讓另一支同時讀 world/ 圖磚（seams_tiles 讀到一半世界被換掉）。
