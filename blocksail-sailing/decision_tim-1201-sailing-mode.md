---
id: decision_tim-1201-sailing-mode
topic: blocksail-sailing
title: 航海在 Blocksail 重做、核心 C++、自動調帆為主（Tim 2026-12-01）
type: decision
status: active
created_at: 2026-12-01
created_by: kaguya
links: []
related_docs: []
---

Tim 2026-12-01 拍板（原話）：
- 「目前打算新增一個 航海模式(左側面板下拉選單) 在這個模式下可以實際操控船隻航海」
- 「實際上打算徹底重做(手感以及其他都不用跟Blockside一樣 海戰才切到Blockside 環球航海在Blocksail航海模式)」
- 「目前想法是大部分核心都用c++寫」
- 「自動調帆為主 另外可以先規劃好架構 逐步處理細節(開一張管理的單 其他大的細項掛在底下當子單 例如海面真的起伏等)」

架構全文在 TASK-1432 的描述（三層：C++ 核心 native/hsail.cpp 獨立 wasm／殼 world/hsail.js／畫面 hglobe＋hship＋hsea；船的位置存球面單位向量；固定步長、確定性；平面三自由度＋推出來的姿態）。

還沒定、不要自己選（各寫在子單上）：跨洋怎麼過（TASK-1439）、現有遊戲模式跟航海模式的關係（TASK-1440）、TASK-1428 要不要縮成只管海戰。

子單：1433 核心、1434 殼、1435 擱淺、1436 貼近的畫面（先拍再定）、1437 海面起伏、1438 帆與航跡、1439 跨洋、1440 進出港與自動駕駛。

開單當下只讀了程式，沒量過任何東西：「鏡頭最近 400 m」是 world/hsea.js 檔頭寫的；「岸邊最細約 9 m」是從第 16 層 141 m 往下推到第 20 層算的，沒拉近看過。
