---
id: pitfall_town-nightlight-zoom-jank
topic: blocksail-hgrid
title: 縮放卡頓：夜燈 key 帶 ex、內容清單每張重排（htown_content 在指紋裡別改）
type: pitfall
status: active
created_at: 2026-12-09
created_by: unknown
links: []
related_docs: []
---

2026-12-08 Tim「700 km 縮放嚴重卡頓」：城鎮夜燈 nlBuild 的 key 帶 ex（自動高度誇張，縮放時每張都變）⇒ 每張重算 14 萬盞燈＋查高度。改成 B＋U×ex 畫時乘、每道燈各記一份、重算排 requestIdleCallback（一段 3 ms）。CT.list／reachOf 的快取放 htown_kit（ctList／ctGeo），⛔ 不改 world/htown_content.js —— 它在 htown_port_gen SIG_FILES 與 towntop 的指紋裡，改一字 713 座城過期。Blocksail main 171c1da25；HTOWN §21.0。
量法：無頭 Chrome --use-angle=d3d11 ＋ CDP Profiler；hglobe 停住時鐘要 &play=0；頁面靜止不重畫 ⇒ 放在畫面裡的增量工作會停。
