---
id: pitfall_view-terrain
topic: blocksail-hgrid
title: 生成器量的地面不是玩家看到的地面
type: pitfall
status: active
created_at: 2026-12-17
created_by: apex-one
links: []
related_docs: []
---

港口、城牆產生器量的是原始高度；遊戲畫面還加了海岸剖面、程序細節、稜線銳利。兩者差到 60 m 以上、岸線也會往內縮 ⇒ 城牆爬上假山壁、蓋進海裡，而自檢全綠。
要量玩家看到的地面：tools/hgrid_view.cjs（跟地球儀同一支算；不含城鎮整地）。目前只有城牆用它，棧橋、道路、建築還是原始高度。
看到「城在山上、牆在水裡」先比原始高度與顯示高度（網址加 &pcoast=0 就關掉海岸剖面）。文件 HTOWN §43、HGRID §19.1。
