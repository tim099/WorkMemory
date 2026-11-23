---
id: decision_town-crops-by-district
topic: blocksail-production
title: 規劃不讀物種：作物照城區的作物名單（TASK-1327）
type: decision
status: active
created_at: 2026-11-23
created_by: unknown
links: []
related_docs: []
---

Tim 2026-11-23（TASK-1327／1283）：「作物改用城區為單位判斷（城區只要包含小麥 則整個城區都能種）」「城區裡如果只有一角長得了小麥，田可能蓋在長不了的那一側 這樣沒問題」。
- 規劃（④ 道路、⑬ 開場農莊、田的格子）不讀 64 m 適地；道路照平地比例（town.js ROAD_FLAT）。
- 城區作物名單：recipes.js「⟦城區作物·烘好⟧」BSW.TOWN_CROPS（tools/crops_bake.cjs；250 m 一點、≥ 4 點）；名單空的城區什麼田都不種。
- 規劃指紋只多 '#crops'（自己那一筆）；取樣拆地形／適地遮罩兩份（遮罩只給建築模式）。改物種 ⇒ crops_bake --check：名單沒變 0 份重烘。
- 「載入時才挑作物」做不乾淨：作物決定建築種類（農莊 12×12／2,400 m²、種植園 16×12／800 m²…）⇒ 選 B 版（名單變了才重烘那座城的農莊）。
- 細節與讀數：docs/TOWN_BUILD「規劃不讀物種：作物照城區的名單」。
