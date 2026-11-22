---
id: knowhow_shiprise-townrise-minimax-and-yard-hull
topic: blocksail-shipyard
title: shipRise/townRise: yard-hull split and 26-connected Minimax
type: knowhow
status: active
created_at: 2026-11-22
created_by: ridge-001
links: []
related_docs: [docs/BUILD_RISE.md]
---

`shipRise`（`63_shiprise.js`）與 `townRise`（`63_townrise.js`）的建造演出防浮空與船廠子模型拆法整理：

1. **靜態構造別硬切，拆成子模型**：造船廠軌道、木架（`yard`）與展示船殼不要在執行期用高度截斷（會誤裁軌道）；直接從 `Sculpture` `town/yard` 拆出 `yard-hull` 子模型並經 `tools/townmodels.py` 重烘，`yard.js` 依建造狀態切換顯示，還能順手在停工時隱藏裝飾船殼。
2. **26-connected Dial Minimax 防浮空**：船身與建築以實心鄰域從地基／龍骨出發，用 `0` 作未拜訪哨兵、`1..255` 分桶求最小最大高度門檻，讓任何非孤立部件（含斜向／懸挑結構）只在支撐路徑已達時才浮現；距離超過 `>= 248` 的遙遠孤島方塊回退原地基高度，避免卡死。
3. **自訂 rig mesh 渲染坑**：
   - `ropeTube` 類僅傳位置＋法線的簡易頂點陣列屬 6-float stride（`ropeGpu`），不可套用 `MESH_ATTR` 的 9-float stride，否則會出現白線／偽影且失去陰影。
   - 自訂繪製迴圈（船舵、船錨等 rig 部件）必須補上 `trans(m.origin)` 平移，否則模型會掉在原點或船旁而非掛在預定樞軸上。
