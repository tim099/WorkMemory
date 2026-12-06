---
id: knowhow_grab-drag-anchor
topic: blocksail-hgrid
title: 左鍵拖曳錨點：別用 surfaceDir、拖曳中鎖看的那一點高度
type: knowhow
status: active
created_at: 2026-12-06
created_by: unknown
links: []
related_docs: []
---

左鍵拖曳（ad9c8f670）改錨點：grabAnchor 沿視線步進＋二分打「畫出來的那一面」（waterAtDir：有水 ⇒ 水面、沒水 ⇒ 地表）；grabTo 每一下把鏡頭轉到錨點回到游標底下。
兩個坑：① surfaceDir（打球⇒讀高度⇒換半徑再打的不動點）陡山上收斂到幾百像素外，別拿它當錨點；② setView 的看的那一點高度跟著腳下地形 ⇒ 鏡頭整組轉一點就上下跳、斜看山區修正發散（300～1600 px）⇒ 拖曳中 camLock 鎖住高度、放開 400 ms 滑回。grabHit 鏡頭在球裡面時用穿出那一點。
量具：?navqa=1 後 __hgNav.grab(x0,y0,x1,y1,steps, old|'ev')（比例座標；'ev' 發真的 PointerEvent）。玉山 2.5 km 斜 72°：舊 73～274 px ⇒ 0。⚠ 瀏覽器窗格隱藏時 rAF 停，用 setTimeout；量前等地形節點載完（__hgProbe().nodes）。
