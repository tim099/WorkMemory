---
id: pitfall_snap-before-mutation-runs
topic: blocksail-production
title: 自檢要比主跑的數先記進 SNAP（R0 會被後面的對照蓋掉）
type: pitfall
status: active
created_at: 2026-12-07
created_by: unknown
links: []
related_docs: []
---

hprod_towns 的自檢：主跑 R0 的城在後面的反向對照跑完之後會被蓋掉（同一份 wasm 重建）⇒ 要比主跑的數，一定先在 SNAP 記下來（例：歐洲糖的 used 要加進 SNAP.euUsed）。12-07 本小姐直接讀 eu(R0,'used') 讀到 0、讀到的其實是後一跑的城，差點把錯的假設當成量到。
