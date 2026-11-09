---
id: decision_plan-fingerprint-v2
topic: blocksail-resource-classes
title: 規劃新鮮度 v2：程式去註解、#tables 只剩結構、產量照每份用到的配方（dep）
type: decision
status: active
created_at: 2026-11-09
created_by: Sirius
links: [blocksail-resource-classes/decision_plan-fingerprint-tables]
related_docs: []
---

2026-11-08 起（Blocksail b58c6ef3；Tim「改名應該跟烘焙無關 且烘焙應該要分組 只重新烘焙改動的部分」「1~3 優化吧」）規劃的新鮮度＝ world/town_store.js townPlanFresh（Worker、IndexedDB、tools/town_bake.cjs 同一支）：
- 程式檔（TOWN_CODE_FILES：world、terrain、areas、species、town_sample、town、annex、bathy、water）照 townCodeText 去掉註解、縮排、空行再雜湊 ⇒ 只補註解 0 份過期；改程式本身照樣全部過期。
- '#tables' 只剩：建築的 cat、lot、annex、recipes、每級田上限；配方的 need、crop。建築名字不算（37 份規劃裡沒有建築名字）。
- 產量那幾格（in、per、out、days、產出的 food／kcal）照每一份規劃用到的配方記在 dep（townPlanDep）：開場的農莊第一輪每一種長得了的都試、主糧只照蓋了的算 ⇒ 改可可產量只有種可可的 13 份過期，放牧場 0 份。
- 指紋的算法換了 ⇒ node tools/town_bake.cjs --restamp：照舊算法（V0）對得上的才換新指紋、規劃不動。
查證：記憶體裡改的反向對照（改名 0/37、放牧 0/37、可可 13/37、地塊 37/37）；九支程式去註解前後 TypeScript 詞逐一相同。
⛔ 新的表欄位被 town.js／annex.js 讀到 ⇒ 加進 townTablesText（全部的城）或 townPlanDep（照用到的），改完 town_bake --verify。
⚠ 還整份算的：範圍層每一檔（改一個 areas 檔 37 份全過期）。
