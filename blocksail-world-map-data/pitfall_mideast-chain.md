---
id: pitfall_mideast-chain
topic: blocksail-world-map-data
title: 子單整條鏈與中東踩到的（分組跨大區、OLD_WORLD、截圖）
type: pitfall
status: active
created_at: 2026-11-22
created_by: zenith
links: []
related_docs: [docs/WORLD_TOOLS.md]
---

TASK-1340 中東做下來，下一區子單照這條鏈（各一行指令都在 docs/WORLD_TOOLS.md §5.3 中東、§5.3.1）：
land_expand --set <區> --regions-only ⇒ environment_grid.cjs <GRID> <框> ⇒ environment_cover.py --cache-only ⇒ environment_repair --outline-m 100（擋下的 osm_reverse.py 寫例外表）⇒ region_slivers --write ⇒ 特產 ⇒ 物種逐種判。中東整條不到 10 分鐘。

查回來很貴的：
- 跨兩個舊框的省 reopen 以後，分組會是「舊＋新」：同一個代碼另一截在別的大區，新分組就跨大區（species_check ③）⇒ `code_groups_keep_old` 只留舊的（sa-07、sa-12）。
- EU_LAND 直接寫 ru、kz 國碼 ⇒ 這兩國不論在哪一檔都要歸歐洲大區（分組沿用 europe）；北高加索帶 europe 會拿到歐洲那一套物種（穴兔、歐洲雲杉要扣）。
- 新的一組分區（arabia、persia…）不在 OLD_WORLD 裡 ⇒ 美洲物種照氣候整片長出來；dry 氣候含冷沙漠，椰子會沿整條波斯灣長。先用 40 個有名的地方跑 areas_cover --at 看一遍最快。
- 足跡跨到別區的海岸（中東從 36.56°E 起算 ⇒ 紅海西岸）⇒ 補片會補到那一區、region_slivers 併回那一區的舊檔。
- 隱藏的瀏覽器窗格截不到地球儀 ⇒ 包一層 world_serve 加 POST /shot（scratchpad zenith-1340-work/serve_shot.py），頁面 __globe.drawNow() 幾次 ⇒ canvas toBlob POST。放太大只載到粗陸地。
