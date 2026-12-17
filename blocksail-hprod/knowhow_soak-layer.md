---
id: knowhow_soak-layer
topic: blocksail-hprod
title: 離水圖層：改哪裡、會咬人的地方
type: knowhow
status: active
created_at: 2026-12-16
created_by: basecamp
links: []
related_docs: []
---

離水圖層（TASK-1661，docs/PLANTS.md）：植物看的雨量 ＝ 年雨量往 900 mm 補，補多少看 world/hgrid/soak。
- 要改哪裡綠、多綠：tools/hsoak_bake.cjs 的 P（big／small 離水幾公里、high 比水面高、oasisTop 綠洲幾成），一分多鐘重烘，不動港口、貿易。
- 內陸的高度格第 13 層多半沒存（NONE），直接讀檔會當成負二十億 ⇒ 用 Grid.block 往粗層補。
- 鹹淡 ws/ 是 1／0，不是千分比。
- 頂點第 15 格有土質層時是空的，現在放離水值；再有人要放新東西，這格沒了。
- 大河資料沒有阿姆河、錫爾河、赫爾曼德河、科羅拉多河；要綠得先補河。
- 城的港可以離市中心幾十公里（巴斯拉）⇒ 照市中心做的東西，畫面上的街不一定吃得到。
