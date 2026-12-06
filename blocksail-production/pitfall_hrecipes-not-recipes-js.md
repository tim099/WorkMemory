---
id: pitfall_hrecipes-not-recipes-js
topic: blocksail-production
title: 新配方放 world/hrecipes.js，不進 recipes.js（舊 2D 規劃指紋）
type: pitfall
status: active
created_at: 2026-12-07
created_by: unknown
links: []
related_docs: []
---

新地球儀生產模擬要加配方／改建築的配方清單：⛔ 不要寫進 world/recipes.js、world/buildings.js —— 舊版 2D 城的規劃指紋（world/town_store.js townTablesText）把每一條配方的 key、need、每棟建築的 recipes 清單都算進去，加一條就讓所有舊城規劃過期。新地球儀專用的放 world/hrecipes.js（BSW.HRECIPES：taxa 配方⇒物種樹的種、recipes 新配方、buildings 掛哪棟、town 換清單 id），只有 tools/hprod_towns.cjs loadBSW 讀。
