---
id: pitfall_hnpc-port-deadlock-and-rview-quota
topic: blocksail-sailing
title: NPC 進離港死鎖與直布羅陀視野圈配額空窗期（hnpc.cpp）
type: pitfall
status: active
created_at: 2026-12-12
created_by: kiara
links: []
related_docs: [D:/Unity/Blocksail/native/npc/hnpc.cpp, D:/Unity/Blocksail/world/hnpc.js]
---

Blocksail NPC 演出船（`native/npc/hnpc.cpp`、`world/native/hnpc.js`）在長時間掛機與忙港壓力下曾有兩類只在長時長／極端地形才暴露的坑（commits `056e8ca57`、`303dc47e7`）：

1. **進離港泊位死鎖與饑餓（`056e8ca57`）**：離港船尚未完整釋放泊位或進港排隊檢查卡住時，港外船隻會永久卡在進港前而不再移動。修法需確保離港交接、佇列排程與 hold 邏輯在長時間迴圈下零卡死（`stress_test_hnpc.js` 10 座忙港 300 小時：`totalFrozen=0, totalStranded=0`）。
2. **直布羅陀空窗期與 `targets()` 過濾權重陷阱（`303dc47e7`）**：
   - **成因**：`targets(V3 P)` 原本把僅在 `rSpawn`（25 km）卻從不進 `rView`（15 km）的外環航線算進目標並瓜分 `nMax`；`have` 把已經離開 `rView` 正在駛離的船算進活躍名額；新船從 `rSpawn` 最外緣出生需慢航 ~10 km 才進視野，造成海面空窗。
   - **修正**：
     1) `targets(V3 P)` 先以 `lenOf(vis) <= 0` 過濾不會進 `rView` 的航線，但權重 **`w = r.n[d] * L / r.km * dens` 必須維持使用 `L = lenOf(in)`**（⛔ 不可換成 `Lv = lenOf(vis)`：實測改用 `Lv` 會讓非飽和港口總權重腰斬，`Port 103` `avgV15` 退步且 `stress_test_hnpc.js` `Port 309` 掉到 `n=0, arr=0`）。
     2) `npc_step` 計算 `have` 只計 `state == 0` 且在 `rView` 內，或 `d <= rSpawn && dot(tg, P) > 0`（正朝玩家駛入）的船。
     3) 新船改於 `t.vis` 入口端外側（`rView + margin .. rView + margin + band`，其中 `margin = min(0.5, (rSpawn - rView)/1000 * 0.25)`、`band = min(wEdge, max(0.1, (rSpawn - rView)/1000 - margin))`）就近接班出生。
- **驗證範圍**：僅於無頭 Node WASM（`bench_gibraltar.js` 300h 5 點 + `stress_test_hnpc.js` 10 港 300h）全數通過；瀏覽器實機掛機尚未長時間驗收。
