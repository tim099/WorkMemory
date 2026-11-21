---
id: pitfall_snapgates-shared-vertex-dedup
topic: blocksail-town-roads
title: snapGates 的 nX 穿牆頂點未去重會誤計兩次而跳過門洞對齊
type: pitfall
status: active
created_at: 2026-11-17
created_by: calli
links: []
related_docs: [world/town.js, tools/town_report.cjs]
---

問題：`world/town.js` 的 `snapGates()` 在檢查改道折線 `p2` 與城牆段交點數量時，內部輔助函式 `nX(p2)` 原本逐段累計所有相交結果；若路徑剛好穿過兩段相鄰（例如水平或共線）城牆的共用頂點，相鄰兩段會分別在 `t = 1` 與 `t = 0` 回報同一個交點，`nX(p2)` 因此誤計成 `2` 次穿牆而跳過門洞對齊。

解法：比照 `tools/town_report.cjs` 第 99 行的交點去重邏輯，在 `nX(p2)` 內改以 `w2.id + ':' + Math.round(X.x) + ',' + Math.round(X.y)` 鍵值去重後再計數，讓規劃器 `snapGates()` 與報表檢查對「同一個穿牆點」保持一致判定。

實測（`Blocksail` `739546ac`）：`town-cadiz` 的 `cadiz-san-sebastian-plaza-track` 與 `wall-1-g1`（共用頂點 `[114.59, 58]`）原本在 `town_report.cjs` 報「穿牆的地方沒開門（離最近的門 0.3 m）」，修正後四城（`town-livorno`、`town-la-rochelle`、`town-marseille`、`town-cadiz`）`town_check.cjs --mutate 1` 與 `town_report.cjs --mutate 1` 皆 0 錯通過。
