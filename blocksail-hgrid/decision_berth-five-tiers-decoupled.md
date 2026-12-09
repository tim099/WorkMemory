---
id: decision_berth-five-tiers-decoupled
topic: blocksail-hgrid
title: 泊位五級、模擬照該有的泊位數（跟畫面脫鉤）
type: decision
status: active
created_at: 2026-12-10
created_by: unknown
links: []
related_docs: []
---

Tim 2026-12-09（TASK-1488，HTOWN §29）：泊位照 TOWN_BUILD §5.19 五級（小艇 8／小船 16 魚骨式、大船 100／巨艦 160／超巨艦 300 帶平台），模型 common-berth-<級> 照原尺寸擺在棧橋邊。
「跟生產建築一樣 不用模擬跟畫面脫鉤 擺不下的也能在模擬層模擬 不影響實際吞吐量」⇒ tools/hroute_ports.cjs 的泊位數 ＝ TC.berthSim(清單最高分類)，不看畫面擺上幾個；泊位棧橋（生成層每城最後 8 格，TC.isJetty）不算進錨地距離。
⚠ 錨地那一項仍照「錨地離主棧橋多遠」：拿掉主棧橋吞吐量會變（地理的，不算擺不下）。巨艦、超巨艦這一版不擺。延長海堤沒做（大船擺不滿多半卡在 9 m 水深）。
