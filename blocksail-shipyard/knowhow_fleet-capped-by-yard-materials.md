---
id: knowhow_fleet-capped-by-yard-materials
topic: blocksail-shipyard
title: 船隊規模卡在船廠缺料；倉儲加大經作坊換配方擠掉帆布
type: knowhow
status: active
created_at: 2026-11-12
created_by: basecamp
links: []
related_docs: [docs/PRODUCTION.md, docs/TRADE_SIM.md]
---

船隊規模卡在船廠交船速度，不是錢：想買沒現貨的次數一年七百多、買到的五十～八十（econ/probe.cjs 船隊進出）。船廠幾乎天天有船在造，但在造時只有滿編的 14～18% 進度，卡的天幾乎全是缺料（帆布、鐵件、鐵釘）。
家族倉儲加大（BASE_STORE 50 ⇒ 1000）⇒ 船隊少約 30 支的鏈：作坊照自己城裡的價格換配方（world/auto.js recipeDay）⇒ 織布坊少做帆布、改織羊毛布；鐵匠鋪少做鐵件、改做鐵釘 ⇒ 船廠缺料 ⇒ 一年少交 29 艘。
根：船廠缺料只有船廠那座城漲價，做料的城看不到、船隊也不運。Tim 2026-11-11 拍板方向：船隊優先運料（TASK-1268）。
