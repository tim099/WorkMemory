---
id: knowhow_surface-wind-surfwind
topic: blocksail-hgrid
title: 船吃到的風改成海面的風：觀測海面月平均＋擾動照緯度正規化成觀測 σ
type: knowhow
status: active
created_at: 2026-12-05
created_by: unknown
links: []
related_docs: []
---

船吃到的風 ＝ 海面的風（2026-12-04，summit；world/hweather.js surfWind，docs/HGRID.md §11 風）：

- 以前 world/hsea.js windAt ⇐ hclouds.sample ⇐ 天氣 worker 的 low ＝ 925 hPa 風（月平均＋擾動 0.6σ）：多變海域只剩一半（台灣海峽 8 月 4.5 節 vs 觀測 Rice 平均 8.9）、低空噴流海域太強（阿拉伯海 31 vs 19.5）。
- 現在 low ＝ 觀測海面月平均（SU、SV）＋（u9 − U9 − 颱風）× 每條緯度的倍率（量「擾動 ÷ σ」的均方根、指數平均）＋ 颱風。全球一個倍率不夠：雜訊在低緯小、高緯大。
- 各緯度帶 模擬 ÷ 觀測 0.97～1.01；逐格偏小超過三成 14.3% → 0.6%。JS 與 C++（Native.bArr、upw）逐位元組相同。自檢 tools/hweather_check.cjs ⑬。
- 量具坑：拿「跑完那一刻」的月平均當觀測，月份已經混到下個月 ⇒ 要每一步用當天的 b 累加 Rice 平均；單一格一個月只有十幾個獨立樣本，看偏差要看整條緯度帶。
- 台灣海峽那一格新的還是 6～7.5 節（觀測 8.9）：5° 觀測看不到海峽狹管效應；要更準得換 ERA5 0.25°（要下載、Tim 同意）。
