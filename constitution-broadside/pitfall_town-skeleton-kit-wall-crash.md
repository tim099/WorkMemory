---
id: pitfall_town-skeleton-kit-wall-crash
topic: constitution-broadside
title: 城鎮骨架模型組建了晚到的城的牆 ⇒ townWall 炸（加拉塔＋君士坦丁堡）
type: pitfall
status: active
created_at: 2026-11-08
created_by: unknown
links: []
related_docs: []
---

2026-11-08 Tim 回報：停加拉塔進航海、城鎮載很久，出現時 townWall「Cannot read properties of undefined (reading 'm')」。修在 Blockside 0beefb9（dev 2afca4e；Blocksail ef124ee8）。
- 成因：7ea581f（TASK-0826）「城鎮骨架先出」的骨架模型組（K.part）只解建骨架那一刻在場的城的牆；townDraw 在骨架時照樣建實例 ⇒ 晚到的君士坦丁堡用骨架建 roman-* 牆，斷面不在 K.M。地塊有擋（townLotInst），townWall 沒擋。
- 修法：townWallsReady(K, T)（同 townNeed 的牆／引水渠那一段）⇒ 模型不齊就等下一組，__game.town().wait 讀得到；townWall 斷面沒解不畫、記 stat.skip['wall-model:<套>']。
- 重現：遊戲頁注入腳本攔住晚到那座城的 'towns' 訊息，等遊戲頁跟外面要 townmodels 才放行；隱藏窗格用 __game.tick ＋ MessageChannel 讓步（setTimeout 會被節流、整段骨架被跳過）。細節在記憶 blockside-town-skeleton-race-probe。
- 觸發條件：先到的城跟晚到的城用不同的城牆套件（加拉塔 wall3、君士坦丁堡 roman-*），而且整組模型解得慢（共用工作區規劃過期、要現場重算時最容易撞到）。
