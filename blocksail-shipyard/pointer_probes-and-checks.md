---
id: pointer_probes-and-checks
topic: blocksail-shipyard
title: 量船廠、倉儲、船隊的探針在哪；fleet_check 的時間與既有 ✗
type: pointer
status: active
created_at: 2026-11-12
created_by: basecamp
links: []
related_docs: []
---

探針（basecamp session 19e9bcc6 的 scratchpad，沒進版控）：econ/probe.cjs（--money、家族陸地倉庫、每季序列、船隊進出、自家倉庫取貨量）＋ econ/read.cjs 並排；yard/yard2.cjs（船廠開工率、卡在人手／料／錢、缺哪種料、帆布鐵件誰做誰用、織布坊鐵匠鋪配方組成）；yard/goods_base_patch.cjs（開場造船料補到起始檔，只改 state.json 那幾格）。
tools/fleet_check.cjs 要跑 30 分鐘以上；「兩次重看至少隔 30 天」在 main c4ba5592 上本來就沒過。
