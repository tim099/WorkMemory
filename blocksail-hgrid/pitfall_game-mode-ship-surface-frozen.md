---
id: pitfall_game-mode-ship-surface-frozen
topic: blocksail-hgrid
title: 遊戲模式船浮在舊水面：時鐘停著核心不走步
type: pitfall
status: active
created_at: 2026-12-06
created_by: unknown
links: []
related_docs: []
---

遊戲模式（hsail.js 的 show 分支）船照導航貼位置，核心照樣 core.step，但**時鐘停著（抵達自動暫停 nav.autoPause）⇒ n=0 不走步** ⇒ O_WSURF／O_GOUT 停在上一次：船畫在舊的水面（河往下游開 ⇒ 浮在坡上），gout 卡 1 還讓 bedKeep 每 100 ms 重烘水深格子。
修法（87a62442f）：show 模式每一張用 bedSurf(lon,lat) 自己從 bed.P.surf 雙線性讀，並覆寫 st.wsurf／st.gout。另：pollShipDepth 要排在 hsail.frame 前面（以前船畫在上一張那一點的水面）、細檔還在載時先照粗一層水面（以前留舊值）。
量法：?navqa=1&ship3d=gondola&shipat=121.416,24.968,60（大漢溪），__hgNav.go(121.44,25.008)，一秒 2 小時；比 BSW.hsail.surfH() 與 __hgNav.pick(ship).surf。headless 只有 1～4 fps，SURF_K 平滑收斂看起來慢是 fps 造成的。
