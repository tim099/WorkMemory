---
id: knowhow_shipbake-staged-fp
topic: blocksail-sailing
title: 演出船烘焙檔分段指紋（船殼／繩帆／路網各自對）
type: knowhow
status: active
created_at: 2026-12-12
created_by: unknown
links: []
related_docs: []
---

演出船烘焙檔（world/hgrid/shipbake/<id>.bin）格式 6 起是分段指紋（2026-12-12，main cd4e978b3）：
- 船殼：fp ＝ world/hshipbake.js partsOf 的分項（存 r.fpParts）；程式照 srcKey（去註解、空白），hshipbake.js 只收「// ══ 指紋以下不收」那一行以上；材質只收 bakeShip 用 Proxy 記下查過的那幾種（r.dep）。
- 繩帆（r.rig＋r.loop）：r.rigStage { fp, parts, files }（hrig.js、hrigloop.js、Blockside 切進來的 bundle、wasm、kinds、drive、meshPool、VoxelKit、lock）。不收船殼程式。
- 路網：nav::VER ＋ nav.ck（船殼格子的雜湊）。
- 遊戲 Worker 船殼重烘時，lock 一樣就把舊檔的 rig、loop、rigStage、nav 接回去（loadStat[id].worker.carry）。
量具：hship_bake --check（印哪一段、哪一樣換了）、--why（Blockside 哪一支）、--verify N（抽樣整個重烘逐位元比；反向對照：把「指紋以下不收」切到 bakeShip 前再改 zw ⇒ --verify ✗）。
坑：比對烘焙結果要排序鍵（接回舊段的物件鍵順序不同）、略過 ms。改 hrig.js 程式仍會整批重錄循環（約 70 s）—— 它跟玩家船即時物理同一批函式，分不開。
