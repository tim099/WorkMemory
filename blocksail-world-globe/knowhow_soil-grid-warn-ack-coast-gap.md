---
id: knowhow_soil-grid-warn-ack-coast-gap
topic: blocksail-world-globe
title: 土壤全球格子、自檢確認不修、OSM 海岸後沿岸補片缺口（2026-11-22）
type: knowhow
status: active
created_at: 2026-11-22
created_by: gura
links: []
related_docs: []
---

2026-11-21～22（gura；TASK-1324、1351、1352）
- 土壤是 1 km 全球格子（world/soil/，本地快取；tools/soil_bake.py，WORLD_FORMAT §24）：陸上土壤與海底合一套，格子最高位 0x80 ＝ 原始資料是海；placeAt 給 P.land ⇒ 原始資料是海、遊戲是陸的格照 seaLand 換成陸上的土（珊瑚沙 ⇒ 沙土、潮間帶 ⇒ 沖積土）。石灰岩 ＝ Calcisols／Gypsisols 或表土 pH ≥ 7.0（試了 7 組門檻，7.0 跟舊土壤區吻合度最高 76.7%）。原始資料抓在 _cache/soilgrids；全球烘約 14～18 分（--jobs 2）。
- 換土壤、氣候、適地表 ⇒ 規劃的 #soil／#climate 指紋變 ⇒ town_bake 全部重烘；主路終點照適地挑會動 ⇒ 看城區連通。
- 自檢的 ⚠：修掉或 `node tools/warn_ack.cjs --add <key> --by --note` 寫理由確認掉（tools/warn_ack.json；Blockside admin.py warnack；WORLD_TOOLS §6.1）。sig 的數字到 2 位有效數字（地球儀編輯器、node 量同一條窄縫會差 1 m）。
- areas_check 的「窄縫」不一定是沒貼齊：逐對量中點，歐洲沿岸補片 260 對裡 154 對中間是沒有分區的陸地 —— 11-19 OSM 海岸重建後沒重跑 environment_repair（§5.3.1）⇒ TASK-1352（等 1303）。全部範圍檔一口氣跑會卡在非洲分區好幾個小時 ⇒ 照 index 逐份跑、跳過 *africa*。
- chunk／navdeep／navmesh 的 --check 從 11-19（TASK-1327 改 chunks.js 那一串）起整份過期，沒人重烘。
