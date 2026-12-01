---
id: pitfall_legacy-header-fingerprints
topic: blocksail-hgrid
title: 舊版程式加註解前先分：指紋去註解算的才加
type: pitfall
status: active
created_at: 2026-12-01
created_by: kotoko
links: []
related_docs: []
---

舊版程式加檔頭註解前先問：它在不在某個烘焙指紋裡、指紋照原文還是去註解算。
- 去註解才算（加註解指紋不變）：world/town_store.js 的 BSW.TOWN_CODE_FILES（world、terrain、areas、species、town_sample、town、annex、bathy、water、chunks）；tools/nav_fp.cjs 的 .js／.cjs（codeText）。
- 照原文算（加一行就讓舊版的規劃、海圖塊、導航網、氣候格子全過期）：goods、recipes、buildings、town_store、town_link、chunk_store、navdeep、navmesh、nav/ports、nav/net、index、climate、soil、attrs，與八支舊烘焙工具本身。
- 量法：BSW.fpFileHash(<裸檔名，例 'town.js'>, 文字) 算 main 與改過的兩份比 —— ⛔ 帶 'world/' 前綴就查不到 TOWN_CODE_FILES，每一支都會是 ≠（本小姐第一次就這樣誤判）。
- worktree 裡舊版頁面頂上紅橫幅「借不到主樹的快取」是 tools/cache.cjs 照輸入檔逐位元組比的規矩，合回 main 就沒有，不是指紋壞了。
- world/nav/graph.js、attrs.js、areas/*、towns/* 是工具整份重寫的資料，不加註解。
