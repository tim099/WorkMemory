---
id: pitfall_na-oceania-chain
topic: blocksail-world-map-data
title: 北美、大洋洲的坑（slivers --seq、OSM 國家級、reopen 帶舊分組）
type: pitfall
status: active
created_at: 2026-11-24
created_by: zenith
links: []
related_docs: [docs/WORLD_TOOLS.md]
---

北美、大洋洲（TASK-1345／1347）踩到、查回來很貴的：
- region_slivers 預設一輪一個省只動一次 ⇒ 補片上千片的省（努納武特 3,127）要上千輪、每輪重掃全世界 ⇒ 一律 `--seq`（就地更新、4 輪）。仍然每片要對 4000 點的大省跑 areaOverlap：3,000 片約 3 小時。
- 覆蓋要用整個開單外框量，別只抽點：北美 extra_footprints 只畫到 68°N，抽點沒抓到、覆蓋量到 9 點（楚科奇北岸、弗蘭格爾島）⇒ 另一組小 SETS 補，不重抽整組。
- build_rules 在 OSM 只回到國家一級時挑「那一國最近的分區」⇒ 法國的海外屬地會挑到留尼旺、瓜德羅普，美國的礁挑到夏威夷 ⇒ 每次看 why 欄「行政區對不到同一級」那幾條，手改。
- 重抽別國的省（reopen）會把舊分組帶過來：復活節島（cl-vs）帶了智利的 south-america ⇒ species_check ③ ⇒ code_groups_own。
- environment_repair 偶爾 GEOS TopologyException ⇒ 已改成出錯那片才 make_valid。
- Blocksail worktree 提交 world/areas* 前要先 init 子模組（國旗檢查讀 77_colours.js；exit 5）。
- 背景 `(A) & (B) & wait` 在 Bash 工具裡第二組沒跑 ⇒ 兩條要寫 index.js 的鏈一律串成一條。
- 空快取 sha1：在提交上另開 detached worktree 跑 rerun.sh（照原本順序），git status 乾淨 ＝ sha1 相同；不擋主線。
