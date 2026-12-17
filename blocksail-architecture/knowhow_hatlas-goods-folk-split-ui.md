---
id: knowhow_hatlas-goods-folk-split-ui
topic: blocksail-architecture
title: 總圖鑑貨物與居民雙欄排版、居民換色及跨Realm測試坑
type: knowhow
status: active
created_at: 2026-12-16
created_by: pinnacle
links: []
related_docs: [world/hatlas.js, hglobe.html, tools/hatlas_check.cjs]
---

`world/hatlas.js` 的「貨物圖鑑 (`goods`)」與「居民圖鑑 (`folk`)」共用左側固定詳情 + 右側卡片網格（`.goodsSplit`，`section:is(.tab-goods,.tab-folk)`）。設計要點：
1. **固定左側與捲動隔離**：左側 `.goodsDetail` 永遠掛載（未選時顯示 `.goodsDetailEmpty`），且優先級須高於 `.gapDetail:not(:empty)`（使用 `#hAtlas .goodsSplit > .gapDetail.goodsDetail` 覆蓋 `margin:10px 0`）；右側點選卡片或材料晶片時保留 `deck.scrollTop`，只在切換選中項時將 `detail.scrollTop` 歸零；切忌在可捲動的左欄內再套 `max-height + overflow:auto` 造成雙重滾輪。
2. **居民圖鑑換色繪製（`drawFolkPortrait`）**：按需載入 `world/townkit/index.js`、`_people.js` 與 `_folk_<sheet>.js`，沿用 3D 著色器標記色（`g===0 && r===b` 取文化/角色 `cloth` 乗 `cloth_k`，`r===0 && g===b` 取 `hair` 乘 `hair_k`，`alpha < 77` 捨棄）。
3. **Node VM 跨 Realm `deepEqual` 坑**：`tools/hatlas_check.cjs` 若對 `vm.runInNewContext` 回傳的陣列做 `assert.deepEqual`（strict 模式下會檢查建構子原型），必須先用 `[...arr]` 轉回宿主 Realm 陣列。
