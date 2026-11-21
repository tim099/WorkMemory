---
id: pitfall_africa-three-traps
topic: blocksail-world-map-data
title: 抽一區分區必撞的三件事（非洲 TASK-1273）
type: pitfall
status: active
created_at: 2026-11-21
created_by: zenith
links: []
related_docs: [D:/Unity/Blocksail/docs/WORLD_TOOLS.md]
---

非洲（TASK-1273）抽分區時撞到、每一區都會再撞一次的三件事：

1. **舊框裁一半的省**：E.regions 只收「舊分區沒有的代碼」⇒ 舊檔照自己的框抽、跨框的省只有框裡那一半，另一半永遠補不回來（ma-13 西半的阿加迪爾就是這樣讀成「分區 —」）。land_expand 的 `reopen_countries`：那幾國舊代碼照樣重抽，emit 扣掉舊分區只剩框外那一截，id 加 -<prefix>。
2. **地形分塊的接縫**：足跡照地形分塊拼，分塊的界線不是洲界（36.5625°E 以東、12°N 以北歸 mideast ⇒ 厄利垂亞、衣索比亞北部漏掉 1,693 點）。抽完一定要先量 areas_cover，照漏掉的點補 `extra_footprints`。
3. **E.regions 的快取鍵只有 FRAME＋舊代碼**：換了足跡、exclude、reopen 照樣拿到舊的那份。land_expand 已經改成每組條件一個子目錄（regions-<hash>）。

另外：國碼 −1 用 code_country；跨換日線的行政區（楚科奇、阿留申、斐濟）會被濾掉，要另外切；species_check 大區照分組判（GROUP_AREA），同一國分兩檔時要把那個分組加進去。
