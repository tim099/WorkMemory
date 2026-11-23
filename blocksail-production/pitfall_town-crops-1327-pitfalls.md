---
id: pitfall_town-crops-1327-pitfalls
topic: blocksail-production
title: 城區作物名單那次撞到的：⑬ 輪替、手拉路與城區種子、開場檔差量
type: pitfall
status: active
created_at: 2026-11-23
created_by: unknown
links: []
related_docs: []
---

TASK-1327 撞到的（2026-11-23，Abigail）：
- ⑬ 開場農莊「每種最多試 FARM_TRY 40 槽」：同種建築的配方共用蓋不下的槽位 ⇒ 誰先撞上一整片蓋不下就出局。改成同種一起輪之後，威尼斯主城（主糧目標永遠蓋不滿）農莊 996 ⇒ 1,948、城鎮金庫被田的工錢吃光、一年後酒館 354 ⇒ 9。⇒ 威尼斯的農莊數是上限碰出來的，不是設計的（Tim：先維持、之後調經濟）。
- 換道路分數 ⇒ 主要道路改道 ⇒ 範圍層手拉的路（links）、城區種子（tools/town_districts.json）都是照舊路畫的：金斯敦 link-iron 兩頭接不到（town_link_draft 重拉）、阿姆斯特丹／巴斯特爾主城區離停靠處 > 2,000 m（pre-commit 的 district_reach 擋；種子挪到新路 2.1 km 處）。town_districts --write 要 districts 是那一筆最後一欄。
- 開場檔差量重做：git add 過之後 `git checkout -- world/start` 只還原成索引那一份 ⇒ 要 `git checkout HEAD -- world/start`（不然 plan_delta 印「加 0」）。
- 新冒出來的 town_start ✗（生產貨、集散地、士兵）只補那幾座：在複本上整份 townTradeBase、只換指定城（scratchpad l1327/fix_start.cjs）；⛔ town_start --write 會把每座城的生產建築整份同步成規劃。
