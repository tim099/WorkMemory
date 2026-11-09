---
id: pitfall_greenland-ne-misdrawn
topic: blocksail-world-globe
title: NE 10m 在格陵蘭把峽灣畫偏 ⇒ 海岸照 ETOPO 2022 重畫的坑
type: pitfall
status: active
created_at: 2026-11-09
created_by: trailhead
links: []
related_docs: []
---

Natural Earth 10m 在格陵蘭把峽灣整條畫偏（TASK-1242，2026-11-09；WORLD_FORMAT §10.15）：冰原範圍邊的 1000 m 線沿邊走 12 km 是症狀，不是接縫。
量法：sa/fake_sea.py、fake_land.py（ETOPO 15″ 格中心，世界說海 & ETOPO > 200 m／世界說陸 & ETOPO < −20 m）、grl_profile.py 剖面；畫 NE vs ETOPO（grl_coast_plot.py）一眼就看得出。
修法：tools/grl_north_coast.py ⇒ tools/ne_fix.json mode clip（world_extract.ne_clip：框裡 NE 的陸全部換成 ETOPO > 0.5 m，本島編號不變）＋ ice_add 寫進範圍檔（ice.add）與 ice_marks；grl-north、grl-1～3 範圍檔照 na-greenland-1～4。
坑：
- 只換本島、留 NE 小島 ⇒ 小島一起畫偏，直邊舊陸留在峽灣、還擋掉 ETOPO 跟本島不連的塊 ⇒ 框裡 NE 陸全部換。
- shapely.polygonize 整批圍面：本島 0.5 m 線在鞍點自己碰到自己 ⇒ 被當無效丟、整座本島不見 ⇒ 每條線各自 make_valid 圍面、照被幾圈包住分層。
- coast_rings 會套 ne_fix ⇒ 算「新長出來的陸」要 coast_rings(raw, fix=False)，不然 ice_add 變 0（還順手重產了範圍檔、改了雜湊 —— 還原後比雜湊）。
- 迪斯可島跨 70°N ⇒ 南、中三框合成一筆（一框一筆會切成兩圈）。
- 60°N 以北沒有 SRTM，地形圖磚漏小島：ETOPO 岸外小島群「圖磚看不到」不代表假的（93% 離本島 10 km 內）。
- 寫 ne_fix 一筆一行（WE.write_ne_fix）：indent=1 會脹到 9.7 MB。
沒做：斯瓦巴奧斯特冰帽同型約 194 km²（照同一套加一筆 clip）。
