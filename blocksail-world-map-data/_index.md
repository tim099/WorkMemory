# 工作記憶索引 — blocksail-world-map-data

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## decision
- **decision_mines-no-year-filter** — 特產不看發現年份：查得到地點的礦一律畫

## pitfall
- **pitfall_africa-three-traps** — 抽一區分區必撞的三件事（非洲 TASK-1273）
- **pitfall_exclude-countries** — 足跡跨到別張的國家：exclude_countries＋repair --admin
- **pitfall_mideast-chain** — 子單整條鏈與中東踩到的（分組跨大區、OLD_WORLD、截圖）
- **pitfall_siberia-chain** — 中亞西伯利亞：dateline_side、reopen_keep_old、CROSS_OK、足跡跟國家對不上
- **pitfall_slivers-after-expand** — 抽分區、補小島之後必跑 region_slivers（門檻、遊戲重疊的尺）
