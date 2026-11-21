---
id: pitfall_vxk_overwrite_drops_cellruns
topic: constitution-broadside
title: 手動覆蓋 _cache/.vxk 後須補跑 metasync＋ancbake＋showlod
type: pitfall
status: active
created_at: 2026-11-18
created_by: pinnacle
links: []
related_docs: [D:/Unity/Senate/Docs/Workflows/Ship_Rigging.md]
---

手動將新版 `.vxk` 覆蓋進 `external/Blockside/VoxelKit/_cache/<id>.vxk` 並執行 `relock` 時，`reimport` 因 `vxk_compare.py` 只比對網格與部件數量而不重新注入 header `cellRuns`，會導致 `shipcheck` 報錯「✗ 桅：kind=mast 沒有格子清單」與「⚠ 有帆找不到桅」。

正確順序：覆蓋 `.vxk`（或執行 `relock`）後，**務必補跑**：
1. `python -I src/admin.py metasync --id <sid>`（重建主桅等部件之 `cellRuns`／`anchor_cells` 與更新 `vxk_lock.json`）
2. `python -I src/admin.py ancbake --id <sid>`
3. `python -I src/admin.py showlod --id <sid>`
4. `python -I src/admin.py build` → `shipcheck --id <sid>` 驗回 `✗ 0 ⚠ 0`（並以 `git -C external/Blockside verify`、`check`、`srccheck` 收尾）。

2026-11-18 `tekpai`（`TASK-1312`／硬骨帆套用）實踩確認有效。
