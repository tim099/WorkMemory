---
id: knowhow_port-gen-regen-sharding
topic: blocksail-hgrid
title: 港口生成：清單重跑、Build 分片、兩個快取與坑
type: knowhow
status: active
created_at: 2026-12-11
created_by: unknown
links: []
related_docs: []
---

港口生成（tools/htown_port_gen.cjs）怎麼重跑、怎麼量（TASK-1488，2026-12-10～11，main 0bb104aee）

- 拍板（Tim）：規則還會改很多次 ⇒ 平常只跑驗證清單 `node tools/htown_regen.cjs --set qa`（docs/towns/port_sets.json，12 座）；全部 712 座只在 Build（`--all`）；不做遊戲裡即時生成；反向對照（--mutate 1）只在發布或改了自檢本身。
- 量到的：清單整條 6.7 分鐘（帶 --links 1 是 32 分鐘，連線 25 分鐘）；Build 港口生成 5 個同時 50 分鐘（一支 155）；反向對照縮範圍後 20 條約 20 秒。
- 分片（--shard i/N --part、--parts）：城跟城不互讀 ⇒ 生成層逐筆跟一支跑完相同（清單、全部都比過，比對工具先餵已知同／不同校過）。⚠ 分片檔的整地（Int32Array）寫旁邊的 .bin：base64 進 JSON 一段 89 座就超過 V8 字串上限（RangeError）。
- 快取：外海可達（NG.reach）存 _cache/seareach/<導航網指紋>-<hnav_graph.js crc>/，每次省約 5 分鐘；H0 同點快取只省約 1 分鐘（大頭在 world/hgrid.js Grid.cell 的字串鍵與往上層遞迴，那是遊戲共用碼，沒動）。
- 坑：背景鏈用 `{ …; } >> log` ⇒ bash 會分一個同名子殼；TaskStop／只殺 node 都會留下它繼續跑後面幾步（還寫進同一份 log、改到 towns.json）⇒ 每一個 gen4.sh 的 PID 都要停、再列一次。
- 坑：等「log 多久沒動」判卡住不能用在只在結尾才寫的 log（港口生成的 stdout 跑完才出）⇒ 看 CPU 時間有沒有在加。
- 坑：清單重跑後 content_check 報 ⑧「連線的道路起點離城的路中線 1 m」⇒ 清單上的城重排了路、連線沒跟 ⇒ --links 1。
