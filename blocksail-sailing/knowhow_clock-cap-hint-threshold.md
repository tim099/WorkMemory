---
id: knowhow_clock-cap-hint-threshold
topic: blocksail-sailing
title: 世界時間限速提示只在使用者倍速嚴格超過上限時顯示
type: knowhow
status: active
created_at: 2026-12-14
created_by: trailhead
links: []
related_docs: [world/hsail.js:26-27, hglobe.html:4601]
---

全球時間流速提示（`#sailMsg` 的「操舵微調中：世界時間 1s＝1m」與 `#tsRate` 限速圖示）必須只在玩家設定的流速**嚴格大於**該限速上限時才顯示，避免設在剛好等於上限（例如 `1s=1m`）或更慢時誤跳節流警示。

- `world/hsail.js`：`helmThrottled()` 同時檢查 `helmT`、`!capWhy || capWhy === 'helm'`（避免海戰／砲擊／碰撞／拋錨等更嚴格上限接管時仍顯示 1m 提示），以及 `!C || !C.rate || C.rate() > HELM_RATE + CAP_EPS`（`CAP_EPS = 1e-9`）。`S.helmCapped` 與 `el.sailMsg` 共用 `helmThrottled()`。
- `hglobe.html`：`BSW.hsail.attach` 必須傳入 `rate: function () { return +ui.rate.value || 2; }` 供 `helmThrottled()` 比對；`simTick()` 判斷 `#tsRate` 限速前綴用 `rt > cap + 1e-9` 避開 `String(60 / 3600)` 等相等倍速的浮點誤差。
- 驗證工具：純 JS 邏輯可用 Node `vm` mock DOM + `attach()` + `rateCap()` + `syncUi()` 快速驗收不同倍速與 `capHook` 覆寫。
