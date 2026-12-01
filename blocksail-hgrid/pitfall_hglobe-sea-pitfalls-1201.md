---
id: pitfall_hglobe-sea-pitfalls-1201
topic: blocksail-hgrid
title: 海浪別追風、陰影貼圖讀寫同一張、預覽探針只包一層
type: pitfall
status: active
created_at: 2026-12-01
created_by: unknown
links: []
related_docs: []
---

三個坑（2026-11-30～12-01 地球儀海面）：
1. 浪向不要連續追風：時間快轉（一秒 2 小時）⇒ 風向一直變 ⇒ 整片紋理繞著船打旋（Tim 看出來的）。改成差 20° 才換、新舊兩組淡 4 秒（uSF2／uSFm）。
2. 陰影貼圖不能同時當取樣來源和繪製目標：畫近景陰影那一趟要把它的貼圖單元（14）解開，船改用只寫深度的著色器（VPd／TPd），不然 WebGL 擋下整張。
3. 在預覽裡包函式量東西（monkeypatch）只能包一層：包兩層會自己呼叫自己（Maximum call stack），整個重畫迴圈停掉，量到的是「沒在畫」不是「沒變」。
