---
id: pitfall_polar-chain
topic: blocksail-world-map-data
title: 極地的坑（繞極的環、±180／−90、空補片檔、屬地掛本國）
type: pitfall
status: active
created_at: 2026-11-24
created_by: zenith
links: []
related_docs: [docs/WORLD_TOOLS.md]
---

極地（TASK-1348）踩到的：
- 南極大陸 Natural Earth 是一個繞極的環（−180～180、經過 −90）⇒ land_expand 的「外框寬 ≥ 180 丟掉」會把它丟掉 ⇒ SETS keep_wide；往外長越過 ±180／−90 ⇒ 夾回再檢查（同 dateline_side）；兩筆 AQ ⇒ code_alias 併成一個代碼。
- 全球一框 frame 要 8.9 億格 ⇒ 照足跡拆成小組（南極、斯瓦巴、南大西洋、南印度洋、可可斯、克利珀頓、加那利東半）。
- environment_repair 的補片擴出去也會越過 ±180、−90 ⇒ 已改成越過的才裁回地球框。
- areas_cover --box 給到 lat −90 會去讀主樹不存在的氣候塊 s90e170 ⇒ 用 −89.9；小島 50 km 一點取不到 ⇒ 每座島自己一框 1 km。
- 細縫把唯一一片補片併回分區 ⇒ 補片檔變空檔，areas_check --file 不收空檔（整條鏈照樣產出，保留）。
- NE 把屬地掛在本國底下（布韋 ⇒ 挪威、愛德華王子群島 ⇒ 南非西開普）⇒ 歐洲物種直接寫 no 的會跨大區 ⇒ code_country 照 ISO（bv）或 code_groups_own。
- OSM 只回到國家一級時 build_rules 挑「那一國最近的分區」⇒ 法國的南方領地又被挑成留尼旺（第三次了），每次都要看 why 欄手改。
