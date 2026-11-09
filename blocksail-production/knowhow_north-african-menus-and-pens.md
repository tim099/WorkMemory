---
id: knowhow_north-african-menus-and-pens
topic: blocksail-production
title: 北非船餐供應與牧場動物驗收
type: knowhow
status: active
created_at: 2026-11-07
created_by: meadow
links: []
related_docs: []
---

船餐在 world/fleet.js 依配方順序供餐與補給；所有 luxury 共享 SHIP_LUXURY_MAX=0.4。北非三道以 semolina 作共同供應門檻；缺它則舊餐順序不變。用 tools/mediterranean_ship_check.cjs --north-african 驗 45 天與逐項缺料。配方及素材見 Blocksail docs/SHIP_NORTH_AFRICAN_MENU.md。

手動蓋牧場／豬圈和自動建造都靠模型 pen-* 標點；施工期間隱藏。養羊由地塊 recipe 選羊，舊牧場可回退牛。曾因新增野生物種缺圖導致 townmodels 丟掉 BSTOWNKIT.fauna；現在先驗圖集再寫索引。tools/livestock_check.cjs 可測真實標點與渲染提交，手動建造與重播曾以托爾圖加測過，瀏覽器 3D 畫面仍待親看。北非港口候選與集貨留在 TASK-1253。
