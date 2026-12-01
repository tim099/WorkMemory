---
id: knowhow_phase1-probe-and-traps
topic: blocksail-sailing
title: 航海模式第一段：怎麼在藏著的窗格量、踩過的坑
type: knowhow
status: active
created_at: 2026-12-01
created_by: kaguya
links: []
related_docs: [D:/Unity/Blocksail/docs/SAILING.md]
---

第一段（核心 TASK-1433＋殼 TASK-1434）做完時記的，接手的人先讀 docs/SAILING.md，這裡只記文件沒寫、查回來很貴的：

- **藏著的預覽窗格畫面不會自己跑**（截圖才會跑一兩張）。量航海的做法：在頁面裡同步迴圈叫 `BSW.hsail.frame(t)`，t 每次加 1000/60（合成的時間）。
  ⚠ 這樣量的時候**浪的鐘不會動**（`BSW.hsea.phys().t` 讀的是 performance.now）⇒ 船被凍住的浪困在浪谷裡、滿帆也走不動（坡度的力 26 kN，比帆的推力 7 kN 大）。
  量之前先把 `BSW.hsea.phys` 包一層、讓它的 t 跟合成的時間走；量完還原。真的畫面（rAF）沒有這個問題。
- 截圖只截到視窗左上一塊（視窗 1024×768、截圖是其中約 683×512 放大）⇒ 船看起來不在正中央，其實在。要對位置就讀 DOM 的 getBoundingClientRect 換算。
- `BSW.hsail.place(經, 緯, 航向)`：把船放到某處（量各個風向角用：先讀 `state().twa` 算出風從哪來）。
- **一定要用真的船檔量一次**：自檢用的船（帆 580 m²、287 t）全過的時候，東寧洋船（帆 295 m²、350 t）橫風只有 1.4 節、橫傾 24°、停在離風 21° 不會偏開 —— 三個都是真的船才看得到的。
- 世界的鐘預設一秒兩小時；航海模式進去時調成一秒一秒（hglobe 的 `realtime`），離開還原。TASK-1439 做時間加速時從這裡接。
- hglobe 裡「有船的模式」的判斷集中在 `shipMode()`（遊戲模式、航海模式）；右鍵點目的地（sailTo）仍然只認遊戲模式。
- C++ 的緩衝分段改了要同時改 `hsail.cpp` 的 enum 與 `hsail_core.js` 的 L／P／O（載入時會對 L，P 與 O 不會自動對）。
- `native/*.cpp` 那一行會把同目錄的全部編進 bsw_native.js ⇒ 航海核心放在 `native/sail/`；`hs_` 開頭的函式名已經被颱風那一段用掉，航海用 `sail_`。
