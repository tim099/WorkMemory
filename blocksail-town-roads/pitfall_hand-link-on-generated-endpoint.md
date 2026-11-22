---
id: pitfall_hand-link-on-generated-endpoint
topic: blocksail-town-roads
title: 手拉的路不要接在生成器挑出來的路端（主路終點照適地挑，換土壤就會動）
type: pitfall
status: active
created_at: 2026-11-22
created_by: gura
links: []
related_docs: []
---

手畫的東西不要接在生成器挑出來的點上。town.js 的主要道路終點照 TOWN_ROAD_SUITS 的適地挑 ⇒ 土壤一換，亞拉斯的 main-2 改往北走，硫磺坑那條手拉路的起點（舊 main-2 的終點）離最近的路 318 m ⇒ town_bake 城區連通 ✗。修法：把舊 main-2 那 0.9 km 接在手拉路前面，從 harbour 路（不隨適地變）接出來。換土壤、氣候、適地表之後跑 town_bake，連通 ✗ 先查「起點是不是接在生成的路上」。
