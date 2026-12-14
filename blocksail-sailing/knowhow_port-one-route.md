---
id: knowhow_port-one-route
topic: blocksail-sailing
title: 進出港接成一條航線：portSpliceIn／portSpliceOut／navHarbour
type: knowhow
status: active
created_at: 2026-12-13
created_by: unknown
links: []
related_docs: []
---

進出港接成一條航線（Blocksail main 4b5970bcf，2026-12-13，Tim「進出港是否有辦法直接讓路線航行到泊位 目前兩段式很怪」）。

- 以前兩段：尋路（navWorker）只開到港口入口（lanes.json entries），抵達才 portLocal 換港道；出港港道開完、停在入口才 startNavRequest。
- 現在（hglobe.html）：
  - 進港 navResult 拿到航線 ⇒ portSpliceIn 把港道接在後面，同一條 nav.points；nav.portAt ＝ 港道那段起點。接頭時 nav.port.check() 再確認泊位。
  - 出港有目標 ⇒ portDepart(path, knots, toward)：港道照開，同時 portDepartRoute 從出口找路（startNavRequest 讀 nav.from）；回來 portSpliceOut 接上，nav.portEnd 過了就 resolve（算離港）。港道開完航線還沒回 ⇒ nav.port=null、nav.pending=true 原地等，回來走一般 navJoin。
  - 捷徑：泊位 1.5 km 內航線每 50 m 補點（navDensify），可切到同泊位任一入口港道（hport plans 的 alts）第 0..len-4 點；portWaterDir 夠深（吃水＋SAFETY）、portCrosses 不穿 pier/mole/seawall（寬/2＋1.5 m，同 tools/hport_lanes.cjs）。
  - 航速 navHarbour：接頭前／後 400 m 內在風帆航速與港內 4 節之間插值；離港後靠 nav.portKnots 接住。
- hport.js：departToward(dir, clipped)（停著挑「港道長＋出口到目標」最短出口；出港中 C.retarget）。出港鈕不帶目標＝照舊倒著走進港那條。
- 量具：?navqa=1 ⇒ __hgNav.portSplice（kind、saved 公尺、i/j、alt）。台南實測：進港不停、3.7→4.0 節；出港不停；出港中換目標 OK。
- 沒驗：滑鼠右鍵出港、出港鈕回歸、「港道開完航線未回」那支。台南捷徑只省 2 m，繞很大的港還沒找到樣本。
