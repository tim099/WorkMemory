---
id: knowhow_road-raise-drawn-terrain
topic: blocksail-town-roads
title: 路面墊到畫出來的地表（節點服務）＋路面被蓋自檢
type: knowhow
status: active
created_at: 2026-12-09
created_by: unknown
links: []
related_docs: []
---

路面照「資料」的高度算（htownEdit.hAt，基隆第 21 層 4 m 一格），地球儀一般只畫到第 20 層（hglobe.html splitOf：深度 < 14；資料不足的地方 Worker 補程序細節）⇒ 畫出來的地表比路面高（基隆 13%、最多 1.6 m；豐沙爾最多 13 m）。
2026-12-09 做法：htown_kit layout 的 gndV 取節點服務快取裡第 20 層以上最細的節點（BSW.hnodes.sample，就是畫出來那一份）、路面取兩者高者；鏡頭 4.5 km 內才量、缺節點就 want 再重擺；1.5 km 內每 2 秒抽查路緣高度。?roadv=0 對照。Blocksail main 40c96458e／合併 2c42deee2；HTOWN §26.1。
⛔ 不要在主執行緒用 heightFace＋程序細節重算第 20 層：跟節點只差 1e-5 m，但 JS 一條 1.5 km 的路要 17 秒。
自檢：node tools/htown_road_bury_check.cjs（無頭 Chrome d3d11、頁面裡 htownKit.bury()）；--control 應該報 ✗。已知殘留：麻六甲 #2239 路尾斜接海堤 8 點 0.33 m（接點順序，relayout 就好）。
