---
id: decision_hard_batten_sail_v1_and_v2
topic: constitution-broadside
title: 硬骨帆（meta battens）v1 軟彈簧現況與 TASK-1320 實體竹篾桿方向
type: decision
status: active
created_at: 2026-11-18
created_by: pinnacle
links: []
related_docs: [D:/Unity/Senate/Docs/Workflows/Ship_Rigging.md:73]
---

### v1 現況（2026-11-18 已合入）
- `SCP_Core`（`c842feb`）：`SCP_SculptSails.cs`／`SCP_SculptVxk.cs` 支援四邊形帆 `meta battens=1..16`，網格解析度對齊 `(battens+1) * bStep`（每節至少 4 格），竹篾列設橫向鎖緊彈簧＋5 條上下桁垂直吊索＋跳過跨篾垂直彎曲彈簧，並於 `.vxk` `recipe` 寫出 `battens`。文件規範見 `Docs/Workflows/Ship_Rigging.md`。
- `Blockside`（`25e2b18`）：`29_sailrecipe.js`／`30_rig_physics.js`／`meta_kinds.json` 對稱實作；`furlGath` 對 `T.battens && twoYards` 改將上桁標為移動端（`bm[i]=1`），達成由上往下落篷收向底擔（`yard-lower`）。
- 第一個套用船型：`pinnacle-tekpai-01m-assembly`（`Tek-pái`，`battens=4`、貼圖 `60x60` 對應 5 節×12 px）。

### 實機限制與 v2 方向（TASK-1320）
- 雖然無頭 CDP 定風（側順風 135°）下分節鼓出剖面與落篷讀數全綠，但 Tim 實機海戰截圖顯示：因缺少像 `yard` 一樣的**實體 3D 剛體橫桿**，純靠軟彈簧抑制與 Free edge（無側邊釘住）在真實多變風向與轉彎下仍會被橫向擠皺、扭轉成軟布簾。
- Tim 拍板後續開 **TASK-1320** 改版方向：比照帆桁實作**實體竹篾桿件**，布料在竹篾列剛性跟隨實體桿，僅兩桿間布片獨立做布料鼓風模擬。暫先開單記錄，動工前需先決定雕刻端採手工子模型或參數化生成桿件。
