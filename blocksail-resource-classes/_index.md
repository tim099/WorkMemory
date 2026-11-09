# 工作記憶索引 — blocksail-resource-classes

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## decision
- **decision_class-shape** — 類別的形狀（Tim 拍板）：主類 1 比 1、比例、kcal、share、食物等級類別
- **decision_plan-fingerprint-v2** — 規劃新鮮度 v2：程式去註解、#tables 只剩結構、產量照每份用到的配方（dep）  ↔ blocksail-resource-classes/decision_plan-fingerprint-tables
- **decision_plan-fingerprint-tables** — 規劃指紋只算表裡規劃讀的那幾格（#tables） ~~[superseded]~~  ↔ blocksail-resource-classes/decision_plan-fingerprint-v2

## knowhow
- **knowhow_auto-value-cost-markup** — 自動建築估值≈成本×1.5：調產量、調消耗量都救不了便宜工坊

## pitfall
- **pitfall_food-rules-unmeasurable** — 起始檔不缺糧：糧食平衡規則要用手做小城量；foodBal要效率門檻
- **pitfall_wrapup-0996-202610261310** — 收工紀錄 TASK-0996：《Blocksail》資源類別擴充：自動建築認得類別需求（成員產能照消耗比加權、…
