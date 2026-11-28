---
id: knowhow_hgrid-water-2026-11-29
topic: blocksail-hgrid
title: 高度格水面層與河流到海：拍板、坑、還沒做
type: knowhow
status: active
created_at: 2026-11-29
created_by: summit
links: []
related_docs: []
---

Blocksail 新地球儀（高度格）到 2026-11-29 為止拍板與坑。權威文件：Blocksail docs/HGRID.md（§8 水、§8.7 河流到海）。傘單 TASK-1416。

Tim 拍板（原話都在單上）：
- 整個遷移到新版本重做，不回去改原本的 globe.html；先以台灣把規格完善，之後才把全球套用詳細地圖資訊。
- 高度格的資料進版控，放 world/hgrid/（「之後打算全面改用hgrid 直接搬進去應該也可以」）。
- 河要流得到海（除了內流河），建河時自檢；河延伸到至少水深 10 m，海面下降時還接得到海。

坑：
- 河的水面不要拿來源紀錄的（z10 3×3 取最低）：平均挖 19 m。沿高度格累計最小值也一樣。中線每一點的地表做保序回歸才合理（平均挖 4 m）。
- 水面往粗層平均：四格都有才算有。只要一格有就算 ⇒ 每上一層胖一圈，淹到旁邊的低地。
- 淹水門檻往粗層平均的是「比地表高多少」，不是門檻本身（粗層地表湊到 1 m，到處差幾十公分）。
- 細格子只在第 16 層那一格有存門檻時才套，不然岸邊一階一階。
- 「延伸到水深 10 m」要看淹水門檻、不是水深：濁水溪外面有被 −4 m 淺灘圍住的 10 m 窪。
- 河口感潮那一段也要記水面，不然海一退就空了。
- worktree 裡的 tools/world_serve.py 以前不送 _cache/hgrid；現在資料在 world/hgrid（版控），worktree 直接有。
- world_serve.py 在 Windows 會跟卡死的舊伺服器共用同一個埠（SO_REUSEADDR）⇒ 已改成 allow_reuse_address = False。
- 內建瀏覽器把畫面鎖在 30 張／秒，量不到 fps；gl.finish 只量得到送指令的時間。

還沒做：每秒張數要 Tim 在真螢幕看；山區的河硬擺在 141 m 的地形上；淹水門檻只有台灣那一塊（全球的窄海峽在粗層是封死的）；遊戲本體沒有接。
