---
id: knowhow_town-coords
topic: blocksail-hgrid
title: 城的位置怪，先查清單座標的精度
type: knowhow
status: active
created_at: 2026-12-17
created_by: apex-one
links: []
related_docs: []
---

docs/towns/roster 的座標約九成只有小數兩位（誤差可達 700 m）。48 座「坡地城」裡多數只是座標太粗，不是山城。
查法：維基百科 API prop=coordinates 批次抓城＋歷史核心地標（大教堂、要塞）；會 429，照 Retry-After 等。別用現代市區中心。
改法：改清單 center ⇒ htown_gen --only … --keep-port 1 --nav（港口、編號沿用；外港加 --outport）。改完比棧橋、廣場、城牆、建築數，再拉近看畫面：坊津的建議點太小，建築少三成；蒂多雷的牆泡水，都是遠看看不出來的。
