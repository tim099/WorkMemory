---
id: pitfall_hship-profiles-stale-fingerprint
topic: blocksail-world-globe
title: hship_profiles.json 指紋隨 hship.js 過期；--nav 烘焙頁要載 hshipbake.js
type: pitfall
status: active
created_at: 2026-12-10
created_by: unknown
links: []
related_docs: []
---

world/hship_profiles.json（選船卡的預設吃水與航速、換船不用現場量）的指紋包含 world/hship.js 等 SOURCES —— hship.js 一改，整份就不被採用（不報錯，只是卡片少吃水那一行、換船變慢）。2026-12-10 發現從 2c68058dbd 起就過期了。
- 檢查：`node tools/ship_bake.cjs --nav --check`（✗ ⇒ 重烘 `--nav`，11 秒）。
- 坑：bec0fc1ef 起 hship.js 的 build 要 BSW.hshipbake ⇒ --nav 的烘焙頁（tools/ship_bake.cjs NAV_HOST）要先載 /world/hshipbake.js，不然 56 型全部「讀不到 build」（b9381afb2 已補）。hship.js 再多依賴一支檔，烘焙頁要跟著加。
- 重烘 112 筆裡 111 筆逐位相同 ⇒ 改 hship.js 的畫法通常不動性能，重烘是為了指紋。
