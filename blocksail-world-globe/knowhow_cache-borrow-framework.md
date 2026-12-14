---
id: knowhow_cache-borrow-framework
topic: blocksail-world-globe
title: worktree 借主樹的統一框架（cache.cjs LIST、src、cache_path.py、防漏 scan）
type: knowhow
status: active
created_at: 2026-12-12
created_by: unknown
links: []
related_docs: []
---

worktree 借主樹的統一框架（2026-12-12，main f9f5f7322）：tools/cache.cjs LIST 是唯一清單。
- 烘焙產物照輸入檔跟主樹相同才借；檔自帶指紋的逐檔借（self）；原始資料 src（etopo、terrain-raw、chelsa、soilgrids、ne、iho、ncep、hgrid_src、_cache/town .vxk、pyterrain／pyoverture）不比輸入；PRIVATE 不借。
- node：cache.file(相對)；收 --dir 的工具：cache.at(dir, sub)（只有預設 world/hgrid 才借）；Python：tools/cache_path.py（file／find／glob／roots／seed）；sh：node tools/cache.cjs --path。
- world/htown_content.js genRoot、htown_terrain.js 讀生成層自己借（同 hwater.js 的 river）。
- node tools/cache.cjs --check 的 scan()：寫死 D:/Unity/Blocksail、自己算 git common-dir、讀沒登記的 _cache/<名>、直接讀清單路徑 ⇒ ✗。新烘焙產物先登記。
坑：改了某個 LIST 的輸入檔（連只改讀法）⇒ 那棵 worktree 照規則不借（驗收用 BLOCKSAIL_BORROW=stale，合 main 後新開 worktree 再驗）；entryOf 要取最長路徑（nav/basins.json 是 basins）。
