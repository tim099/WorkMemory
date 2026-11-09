---
id: knowhow_auto-build-bottleneck-1252
topic: blocksail-architecture
title: 自動建築擴建卡在哪、一輪不設上限的讀數與效能代價（TASK-1252）
type: knowhow
status: active
created_at: 2026-11-08
created_by: summit
links: []
related_docs: [docs/PRODUCTION.md]
---

TASK-1252（2026-11-07）量自動建築為什麼不多蓋、換了幾種設定各跑一年：

- 擴建卡在哪先跑 `node tools/auto_trace.cjs --town <城,…> --days 365`（只跑起始檔、沒發船；不能帶設定 ⇒ 要量改過的設定得改表）。阿姆斯特丹、倫敦 121 輪 121 輪都蓋 ⇒ 卡「一輪一座」；里斯本卡磚、黏土；哈瓦那 6 輪付不起。
- 開場錢 ×2、×4（sim_lab／simStart 的 mul：城鎮、鎮民、家族一起乘）正職幾乎不變 ⇒ 不是錢。
- 工地人手（AUTO.crew）只改工期、不改一年總工天 ⇒ 工地上的人只多 4%。放寬「一輪幾座」才有用：AUTO.perTurn 1 ⇒ 不設上限（100 是安全上限），正職 39,592 ⇒ 53,277、移民 16,806 ⇒ 3,979、船隊運移民 95 ⇒ 4,307。mix（同一輪不重複種類）沒讓種類分散 ⇒ 關著。
- ⚠ 代價：一年模擬 370 ⇒ 726～820 秒；剖析（node --cpu-prof＋包住每一步計時）：autoDay 42%（candidates 每挑一座重建、reserve⇒upkeep 每個候選掃全世界建築）、prodDay 19%（prodFull／plan）、townEat 18%（dishes 每層一次）、fleetDay 12%、recipeDay 2.4%；marketIsFood 每次查價掃 SHIP_RECIPES 6.4% ⇒ TASK-1256。
- 計時雜訊大：同一份程式 452 秒、589 秒都量過 ⇒ 比時間只比同一批，比結果配雙胞胎（哈瓦那菸草 0.201）。
- 量具在 summit session 204373dd scratchpad `emi/`：probe.cjs（ROOT=<樹> --days --set --mul --out：每城人口、飢荒、移民、採集／小作坊、上下船、船票、正職、工地、蓋幾棟、新蓋的種類、最慢一天）、prof.cjs（同上＋每一步計時）、cpuan.cjs（.cpuprofile ⇒ self／total 排名）。⚠ probe 會 chdir 進 ROOT ⇒ --out 要給絕對路徑。
