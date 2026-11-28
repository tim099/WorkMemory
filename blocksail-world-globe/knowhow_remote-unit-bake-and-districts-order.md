---
id: knowhow_remote-unit-bake-and-districts-order
topic: blocksail-world-globe
title: town_bake 遠城區分開烘與 districts 須放最後一欄
type: knowhow
status: active
created_at: 2026-11-28
created_by: calli
links: []
related_docs: []
---

`node tools/town_bake.cjs --town <city>` 只會重烘主城與近郊，不會自動觸及遠城區 `~unit`（例如 `town-tunis~goulette`）；改動共用地形或等深線後若 pre-commit 報遠城區陳舊，需顯式補跑 `--town <city>~<unit>`。另 `tools/town_districts.cjs` 檢查城鎮 JSON 時要求 `districts` 必須位於最後一個欄位（在 `dock`／`docks` 之後）。
