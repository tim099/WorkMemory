---
id: pitfall_float32-anchor-speckle
topic: blocksail-hgrid
title: 遠處一粒一粒的白點先懷疑 float32 錨點（hsea 12-06）
type: pitfall
status: active
created_at: 2026-12-06
created_by: unknown
links: []
related_docs: []
---

畫面上一粒一粒的白點、規則的花紋，先懷疑 float32：著色器拿「錨點 − 鏡頭」這種大數去減，再乘短波長。
- 量法：node 用 Math.fround 模擬著色器那一行（scratchpad 的 p_seaprec/prec.cjs 那一型），列「距離 × 波長 ⇒ 相位誤差」表。海浪實例：0.4 m 的細浪，離錨點 300 km 0.23 rad、1,000 km 0.8 rad（整片白點）。
- 解法（hsea.js 12-06）：畫面的錨點跟著鏡頭、物理的錨點跟著船；換錨點時舊那組在 JS 用倍精度換算成新錨點平面上的（轉 φ＋平移）給著色器，平移量很大也沒關係 —— 常數的捨入只讓整片移一點，不會一粒一粒。
- 順手抓到：切平面的「東」不能拿往東 0.01° 的弦算（往北偏 0.005° × sin 緯），要用 地軸 × 上；不然跟物理（heightFn 用解析的東）在離錨點 60 km 時差約 2 m。
- 雨、霧、陰天這種「鏡頭附近」的東西，座標軸也要取鏡頭附近的錨點：雨絲盒子借船的「上」，鏡頭在對蹠點時就往天空落。
