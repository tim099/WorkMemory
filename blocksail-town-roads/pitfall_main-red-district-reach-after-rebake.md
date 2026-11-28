---
id: pitfall_main-red-district-reach-after-rebake
topic: blocksail-town-roads
title: 整串重烘後 main 的城區檢查變紅：擋所有範圍檔提交（突尼斯拉古萊特）
type: pitfall
status: active
created_at: 2026-11-29
created_by: unknown
links: []
related_docs: []
---

2026-11-28（TASK-1384 阿巴斯港撞到）：整串重烘（5f57703ec 湖、河＋海岸）會讓已經過了 district_reach 的城重新長歪 —— 突尼斯的遠城區拉古萊特那一份規劃的田往北長到 2,509 m，main 從那時起就紅著，誰的提交只要 stage 了 world/areas*，.githooks/pre-commit 的城區檢查都擋。
- 認法：自己的城都 ✓，掛鉤卻擋 ⇒ 在共用樹直接跑 node tools/district_reach.cjs --town <被點名的城>，main 也 ✗ 就是舊帳。
- 修法（d1abd0a35）：有自己一份規劃的遠城區，用 town_plan --town "town-x~d" --range "…" --out 預覽幾種範圍，比「開場檔綁的地塊名字還在不在」與離泊位最遠；挑名字全在、< 2 km 的那一個，改 world/areas/<城>.js 那一區的 range，再單獨 town_bake --town "town-x~d"（town_bake --town town-x 不會順便烘它）。
- 掛鉤不能跳過；擋到別人的城先問 Tim（這次 Tim 選「先修突尼斯」）。
