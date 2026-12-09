---
id: pitfall_hcoast-carved-riverbed-cliff
topic: blocksail-hgrid
title: hc_bake 誤把 L17 下刻低於 0m 河道標為海蝕峭壁導致 52m 水壁（docs/HGRID §8.39）
type: pitfall
status: active
created_at: 2026-12-07
created_by: apex-one
links: []
related_docs: [D:/Unity/Blocksail/docs/HGRID.md]
---

`tools/hgrid_rsim_export.cjs` 依第 17 層河床下刻後，部分第 16 層內陸河道格高度落於 `0 m` 以下（台灣 14 檔共 5,293 格），在沒有海水遮罩時，`native/hcoast.cpp`（`hc_bake`）仍以 `height < 0` 掃岸線並把陡坡標成高 `cliff` 權重（95%），與平滑水面高度疊加後於 L20 岸邊（例如 `L20/1/1312/1621.bhg`）形成高達 52.0 m 的水面突起尖壁（commit `f1cc6fa52`、`docs/HGRID.md` §8.39）。

- **修法**：`native/hcoast.cpp` 與 JS fallback（`world/hgrid.js`）在 `hc_bake` 判斷海陸與 `riv_slope` 峭壁掃描時，對具有有效水面高度的內陸下刻河道格視為陸面／河道（略過海蝕峭壁標記），並重新建置 `world/native/bsw_native.js` 與重烘 `coast` 52 塊瓦片。
- **坑點與量法**：資料層跨模組（`river` 與 `coast` 各自烘焙但共用 L16/L17 高度門檻）不會在單一工具自檢中報錯；凡修改河床高度或岸線門檻後，務必重烘受影響的 `coast` 瓦片，跑 `tools/hnode_check.cjs`（12 項比對），並在真實瀏覽器 L20 拉近檢查先前異常岸線點。
