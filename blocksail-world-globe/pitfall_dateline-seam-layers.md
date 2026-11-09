---
id: pitfall_dateline-seam-layers
topic: blocksail-world-globe
title: 換日線接縫的六層與量法（切口在線上＋世界副本）
type: pitfall
status: active
created_at: 2026-11-09
created_by: trailhead
links: []
related_docs: []
---

換日線接縫（TASK-1242，2026-11-08／09；WORLD_FORMAT §10.14）：環照 RFC 7946 在 ±180° 切開、切口剛好在線上，讀的時候另一邊平移 ±360°（world.js wrapBoxes、terrain.js near()／cutEdge、globe.html hcCut）。Tim 拍板不改格式跨線。

量法：sa/antimer_check.py <world.pkl> —— 線兩側離線 1e-5° 各取一條、緯度每 0.0005° 一點比在圈裡沒；只看 1e-5° 那幾列（0.01° 是線斜穿過線的正常差）。
六層一層一層量出來：① simplify 刪掉線上的點 ② 塊外圍讀不到另一邊圖磚、ETOPO 不繞回 ③ 照經緯度的框不繞回（clip_wrapped）④ NE 兩半在線上不一樣長（dem_coast 鏡射閘門＋dateline_fill 只補缺的那幾段，整條鏡射會在每個斜過線的岸長 V 角）⑤ 切開的半塊被 CONTOUR_MIN_KM2 當小丘丟（cut_edge 豁免）⑥ 比容差窄的半塊簡化成零面積（補最遠點）。
⛔ 先把抽取（expanded_vectors.pkl 的 merged）跟展開後的世界分開比，才知道是哪一步弄的（楚科奇：抽取兩邊對得上 ⇒ 是展開）。
⛔ dem_coast 的 merged 本來就帶跨框環的框外那一段 ⇒ 新規則只裁自己補的那幾塊（第一版整片 .intersection(inner) ⇒ 亞洲北美被切掉，特徵 81.5 → 41 萬）；每一輪展開完先比特徵數、找不到父環。
等深線：bathy_extract 的 Etopo.grid 繞回之前抽的群（亞洲、大洋洲、南極碰 ±180° 的 8 群）要重抽；global_bathy_seams 的換日線取樣線要往裡 3e-5°（世界解回在 ±179.9999987，正好在線上扣不到冰棚）。
反向對照：rc_build 要先 T.hint 再 T.build（不然 1,703 檔挑點不同）；main 本來就有 2 檔（tiles/5/20/27、28）解回再建不回去。
