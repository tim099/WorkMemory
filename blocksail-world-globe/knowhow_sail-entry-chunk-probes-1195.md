---
id: knowhow_sail-entry-chunk-probes-1195
topic: blocksail-world-globe
title: 進航海與海圖塊的量法（Worker 量測版、階段時間點、對照組的坑）
type: knowhow
status: active
created_at: 2026-11-12
created_by: unknown
links: []
related_docs: []
---

## 進航海／海圖塊的量法（TASK-1195，2026-11-11 summit；量具在 summit 該 session scratchpad c1195/）

**拆時間**
- 一塊海圖塊每一步：`terrainGrid` 回 `ms`（mask／edt／bathy／height／noise／cut／water／total）⇒ node 包一層 `BSW.terrainGrid` 收集（split2.cjs）。
- Worker 裡：量測伺服器（gserve.py：共用樹當底，只換列出來的幾個檔）把 world/mapgen_worker.js 換成量測版（mapgen_worker_probe.js）。每次 terrainGrid 照呼叫堆疊分「誰叫的」（chunkMake／areaHas／areaPlan／legplan／depthAt／town_sample），記次數、毫秒、每一步；頁面送 `{op:'tgc'}` 收回來。⛔ 量測版不進 repo。
- 進航海：gp.cjs depart（有視窗的 Chrome＋CDP，從 1194 的那支改的）多記了這幾樣：
  - 每個階段的時間點：`cine().phase`＋`#cineMsg` 的字變了就記；
  - iframe 的 navigation timing：`contentWindow.performance`，換到頁面的時間軸；
  - Blockside 送給地球儀的每種訊息第一次出現的時間（need／trafficNeed／started…）；
  - `REENTER=1`：同一頁回地球儀再進一次。

**坑**
- 共用樹的烘焙檔（navdeep.bin 等）會在 worktree 開了之後被別人換掉 ⇒ 比之前先讀檔頭 `H.at`／mtime，再看 `git log <底>..main`。
- 用量測伺服器把 terrain.js 換回舊版當對照組 ⇒ 城鎮規劃的指紋對不上 ⇒ 進航海多 30 秒現算規劃 ⇒ 那一側的總時間不能比，只能比每塊的毫秒。
- 同一個出港情境，兩輪可以差 11 對 17 秒 ⇒ 新舊交錯、各至少三輪。
- 證明「輸出相同」的烘焙對照：換回舊 terrain.js、照同一份底重烘，跟新烘的逐筆比（chunk_bake 每個鍵的位元組、navdeep 每組、navmesh 用 globeperf/bincmp.cjs、規劃比 `.plan`）。

**讀數（main 35eaa3b9）**
- 一塊 4 m：node 161 ms；Worker 中位數 49～57 ms。
- 第一次進航海平均 11.3 s，其中 Blockside 開機 5.4～7.2 s。
- 地球儀開船 180 秒：areaHas 312 次（5.0 s）、預載的塊 178 塊、船欄水深 163 次、局部尋路退回現算 25 次。
