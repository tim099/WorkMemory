---
id: pitfall_trade-map-port-marker-endpoints
topic: blocksail-sailing
title: 貿易圖的港口選取圈與陸路端點
type: pitfall
status: active
created_at: 2026-12-07
created_by: unknown
links: []
related_docs: []
---

Blocksail/world/hroute_view.js 以當年 CUR.by 的 port.at 當港口標記、選取圈、陸路端點及貨物流向標記的共同座標。trade.json 的 towns[].at 只作無港口的市中心位置，別直接餵給陸路。跨年／變更港口重建 PAIRS。1666 快照以巴拿馬驗證海路、馬車路、黃圈重合；墨西哥城仍用市中心。海路方向按 net.legs 的 by 排，舊資料缺 by 時比端點距離。
