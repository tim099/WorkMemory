---
id: decision_blocksail-is-hglobe
topic: blocksail-hgrid
title: Blocksail＝3D 地球儀；舊版 2D 只當參考、打包只帶 3D 讀的
type: decision
status: active
created_at: 2026-12-01
created_by: kotoko
links: []
related_docs: []
---

Tim 2026-12-01：「之後Blocksail指的就是新版3D地球儀 原本的2D備註為舊版本(搬機制時可以參考用)」「把舊的地球儀排除打包(也不用跑舊的烘焙了 之後會在新版重做)」「舊地球儀的資料可以搬出打包嗎 只要維持能用globe.sh跑起來就好」「battle.html 先保留（海戰之後還要串）」「目前hglobe.html只會在PC上推出」。
- 新功能一律做在 hglobe.html、world/h*.js、world/hgrid/、tools/hgrid_*；舊版只讀不加、要用就搬過去重做。清單與搬法：Blocksail docs/LEGACY_2D.md（59b500430）。
- 打包（packaging/electron/tools/copy_game.cjs）：PICK 帶 index、hglobe、battle（選船也開它）；world/ 只帶 WORLD_KEEP ＋ world/h*.js（worker 的 importScripts 叫 hnode.js、hstorms.js，所以照檔名整族帶）。包 2.64 GB ⇒ 1.32 GB、exe 資料夾 3.2 ⇒ 1.7 GB。3D 頁多讀 world/ 的新檔（不叫 h*.js、不在 hgrid/native/taxa/wind）⇒ 加進 WORLD_KEEP，否則 exe 裡 404。
- build.sh 只烘 ship_bake（world/ship_cache.js 讀）；globe.sh 預設開 hglobe.html、不烘（--bake 才烘舊版）。phone_serve.py 直接跑 copy_game.cjs（BLOCKSAIL_GAME_OUT）抄快照、量 hglobe.html。
- 驗包的量法：BLOCKSAIL_GAME_OUT＝暫存 ⇒ python -m http.server 開那一份（跟 app:// 一樣沒有 world_serve 的介面）⇒ 主頁點進 3D、開發模式切圖層／地表模式／地點、選船、海戰 ⇒ performance 的 responseStatus 全 200。exe 本身：--remote-debugging-port ＋ --userdata 暫存資料夾，node@22 的 WebSocket 走 CDP。
