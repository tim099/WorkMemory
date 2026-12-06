---
id: knowhow_hglobe-shot-pitfalls
topic: blocksail-hgrid
title: hglobe 拍對照圖：藏窗格、play=0 不重畫、動畫蓋掉差異圖
type: knowhow
status: active
created_at: 2026-12-06
created_by: unknown
links: []
related_docs: []
---

hglobe 量畫面時的三個坑（12-06）：
- Browser 窗格藏著不畫 ⇒ 用有視窗 Chrome（CDP，scratchpad p_seaprec/seashot.cjs：url、等幾秒、拍前 js、SHOT2＋JS2 拍第二張）。
- play=0 時畫面不重畫：改了 BSW.hship.ptLampK 之類的值要 dispatch resize 或滑桿 input 讓它 dirty，不然兩張一樣。
- 同一頁開關對照拍差異圖，帆、繩、浪還在動 ⇒ 差異圖被動畫蓋掉；看方向性改用「同角度 main／改後／效果 ×5」三連圖。
- ?shipat= 的航向在測試裡會被蓋掉，想拍船尾得換角度，不是改航向。
