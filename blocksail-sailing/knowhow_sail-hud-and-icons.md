---
id: knowhow_sail-hud-and-icons
topic: blocksail-sailing
title: 左側航海 HUD 排版（SOG 優先／不斷行）、像素圖示與說明彈窗
type: knowhow
status: active
created_at: 2026-12-05
created_by: ridge-two
links: []
related_docs: [D:/Unity/Blocksail/world/hsail.js:508, D:/Unity/Blocksail/world/ui_icons.js:118]
---

左側航海面板（`world/hsail.js`）與 `locales/{zh-TW,en-US}.json`（commit `3123dac7f`）：

1. **對地優先＋不換行版面**：`#ctl` 總寬僅 `min(258px, calc(100vw - 20px))`（`.sail-readings` 內寬約 212px）。主行改以對地航速（SOG）為主字：`航速 <b>{{sog}}</b> 節`，僅在對水（STW）與對地小數點後一位不同時於後方括註 `（對水 {{stw}}）`。航向與 `洋流偏左/右 X° → 對地 XXX°` 拆成獨立行（`white-space: nowrap`）；真風改 `風 XX X.X 節 · X 級`（不用括號避免跟下一行 `（視風 右舷 XX° X.X 節）` 雙括號相撞）；帆裝／舵與傾角／吃水與水深各自成列；`#sailHelp` 改用 3 列 `<kbd>` 徽章。
2. **圖示規範與註冊**：新增 3 張 `128x128` 像素圖（`img/ui/globe/{speed,wind,current}.png`）並與既有 `compass`／`helm`／`sail`／`draft` 一同綁在 `.sail-row`（`data-ui-icon` + `src` 雙設，`filter: brightness(1.12)` 避免深木色在深藍底上過暗）。新增語意 key `speed`、`wind`、`current` 於 `world/ui_icons.js`。
3. **自檢提醒**：`tools/ui_icons_check.cjs` 第 21 行仍寫死 `assert.equal(pages.length, 8)`（根目錄 `.html` 已成長到 12 支，為既有問題）；改完語系或圖示要跑 `node tools/i18n_check.cjs`、`node tools/hsail_check.cjs` 以及逐項驗證 `UIIcons.icons` 與 `Blockside/src/art/battle/icons.json` 一致性。
4. **明鄭一號大鳥船繞帆固定**：前案併入 `7f605474a`——靠 `tethOf` 固定在帆上的繩索須綁隨帆旋轉之基準，`tools/hrig_check.cjs` 已補繞帆旋轉驗證。
