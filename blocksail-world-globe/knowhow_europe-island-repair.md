---
id: knowhow_europe-island-repair
topic: blocksail-world-globe
title: 歐洲小島補分區土壤：environment_repair --set europe 與安全閘
type: knowhow
status: active
created_at: 2026-11-09
created_by: unknown
links: []
related_docs: []
---

歐洲小島補分區、土壤（TASK-1239，2026-11-08，Blocksail main ed64aa60，WORLD_TOOLS §5.3.1）。

- tools/environment_repair.py --set europe：遊戲陸地 − 三層聯集 ⇒ 每 0.1° 切開 ⇒ 照最近那一筆補；補片另外放 regions-europe-coast、nature-europe-coast-soil／-climate（land_expand 的舊檔不動）。土壤照 land_expand 歐洲那一套規則逐點重算。
- 安全閘（GATE_KM 15）：另一國比最近那一國遠不到 15 km ⇒ 不補、整次不寫。擋下的照例外表 tools/environment_repair_europe.json：每片用 OSM Nominatim reverse（zoom=10，User-Agent 只寫工具名、⛔ 不放信箱）查國別＋ISO 3166-2，對到遊戲的分區代碼；src 是那個 relation。
- 坑：最近的分區常常錯 —— 阿加索尼西、法爾馬科尼西最近是土耳其（其實希臘）、帕拉格魯扎最近是義大利（其實克羅埃西亞）、托爾訥河口幾片最近是芬蘭（其實瑞典）。奧蘭在 OSM 是 FI-01，Natural Earth 是 ax。
- 1 km 全範圍 cover 會剩取樣點正好落在共用邊上的格（缺口面積 0），不是洞。
- 第一次 environment_cover --set europe 建陸地幾何約 40 分鐘（2,323 萬格）；grid 匯出 30 秒。
- 加勒比回歸：Sirius 的 game-grid 與 raw（D:/Unity/Valhalla/scratchpad/sirius-caribbean-nature-20261023）拿來跑新舊兩版比 sha1。
