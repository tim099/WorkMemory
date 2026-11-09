---
id: pitfall_livorno-1666-shore-redo
topic: blocksail-world-globe
title: 利佛諾的岸照 1666 年重做：keep、--clip、還沒延伸的海底
type: pitfall
status: active
created_at: 2026-11-08
created_by: unknown
links: []
related_docs: []
---

利佛諾（TASK-1215）的岸 2026-11-08 照 1666 年重做（Blocksail d549c89a、ba505c70）—— Tim 看地球儀指出南邊整片是 1853 年以後的人工港（TASK-1213 照 OSM 今天的岸收進來、還量過「港口點都通」）。
- 做法：tools/med_shore.py 的 PORTS 加 keep（補陸地只收這幾圈裡的）＝ 梅迪奇堤＋科西莫堤 ⇒ 0.397 ⇒ 0.072 km²。規則寫在 TOWN_TOOLS_TERRAIN §4.1（今天的岸不是當年的岸）。
- 港池重跑 harbour_deep：格子要「還沒延伸的海底」⇒ 取格子前把那一格 world/bathy 換回加這一筆之前的版本（git show <commit>^:…）＋ --skip <id>；coast 只動 index.js，可先手補 index 讓格子看到新的岸，最後照 --apply 的結果拼。
- basin 的圈會繞過窄堤尖收到堤外的水 ⇒ harbour_deep 新加 --clip <圈>（縮 basin 也擋得住，但港池另一頭的覆蓋會少）。
- 城鎮：街在地形改了之後重新編號 ⇒ 手動配置裡接在某條街尾的路會靜默接不上（town_report 抓得到）。
- ⛔ 住宅只差幾十人別重跑 open_list：它把 main 新加的放牧場收進開局清單 ⇒ 一年小麥 15.5k ⇒ 5.5k（同一個底的對照組量出來的）。
