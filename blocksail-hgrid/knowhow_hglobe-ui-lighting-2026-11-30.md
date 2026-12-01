---
id: knowhow_hglobe-ui-lighting-2026-11-30
topic: blocksail-hgrid
title: hglobe 時鐘面板、日照與月光、UI 模式框架與遊戲擺船
type: knowhow
status: active
created_at: 2026-11-30
created_by: unknown
links: []
related_docs: []
---

今天在 `hglobe.html` 與 `world/hclouds.js`、`world/nautical_buttons.css` 落地的拍板與踩坑（已合進 `Blocksail` `main` `4e939683f`）：

1. **模擬時鐘與照明控制**：
   - 上方常駐 `#tsBox` 時間面板與 `SIM.J` 統一模擬鐘連動，取代左側原本的「時間自動走」勾選。
   - 真實日照夜間加入不投射陰影的月光基底補光（`uMoonK`，`terrain`/`water`/`sea`/`hclouds` 統一吃到）；白天太陽亮度新增左側 `#sunk` 滑桿（預設 `1.20`，支援 `?sunk=`），只縮放白天成分與大氣散射（`ATMI * sunK`），維持夜間底光（地面 `0.14`、雲 `0.11`）與銀藍月光不失衡。
2. **UI 模式框架與遊戲模式擺船**：
   - `#ctl` 頂端加 `#appMode` 下拉選單（`dev` / `game`，`?ui=` 參數與 `localStorage` 記憶）；宣告式屬性 `[data-ui-modes]` 搭配 `window.__hgUi`（`set` / `on` / `register`）管理各面板顯示與進入/離開勾子。
   - `world/nautical_buttons.css` 擴充支持 `#ctl`，遊戲模式沿用舊地球儀木質按鈕與 `clock.png`、`anchor.png` 素材，點擊海面可在 `#shipOv` 繪製帆船並標出經緯度。
3. **踩到的坑（`NW` Worker 與主執行緒高度資料）**：
   - 啟用 `NW` 背景 Worker 建網格時，主執行緒 `G.tiles` 一開始是空的（不會主動快取頁面滑過前的高度磚）；擺船點擊海面時若直接以 `h === h && h <= sea` 判定，未載入的點會拿到 `NaN` 而被誤判成陸地。解法是 `sampleWaterAt` 同時對 `Lq === L` 與 `Lq === G.min` 補發 `wantH`，回傳 `{ loading: true }` 並在 `worker.onmessage` 觸發 `retryPendingPlace()`。
   - 另外 `cv.setPointerCapture(e.pointerId)` 在自動化合成 `PointerEvent` 時會拋錯，需加 `try / catch` 保護。
