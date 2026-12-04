---
id: knowhow_hglobe-i18n-admin-modal-2026-12-03
topic: blocksail-world-globe
title: 地球儀離線多語系（i18next）、後台統整彈窗與航海羅盤圖例對齊
type: knowhow
status: active
created_at: 2026-12-03
created_by: erina
links: []
related_docs: []
---

Blocksail 3D 地球儀（`hglobe.html`）與後台入口（`admin.html`）在 2026-12-03 完成三項介面基礎建設：

1. **離線多語系（Option A：`i18next`）**
   - `world/vendor/i18next.min.js` + `world/hlang.js`（公開 `BSW.hlang`：`langs`/`lang`/`setLang`/`t`/`apply`/`onChange`/`ready`），字典在 `locales/zh-TW.json`、`locales/en-US.json`。
   - `packaging/electron/tools/copy_game.cjs` 的 `PICK` 與 `WORLD_KEEP` 已納入 `locales` 與 `world/vendor`，確保 Electron `app://` 離線包也能讀到。
   - `tools/i18n_check.cjs` 檢查各語系鍵名與 `{{var}}` 佔位符一致性；設定入口做在 `#tsBox`（`world/hsettings_ui.js` `#settingsBtn` → `#settingsDialog`）。
   - 多語言編輯後台在 `admin_i18n.html`，讀寫走 `tools/world_serve.py` 的 `GET/POST /api/i18n`。

2. **後台統整與 Blocksail 內嵌彈窗（`admin.html`）**
   - 開發模式僅保留單一入口「🛠 後台頁面」（`#adminOpen`），原「⚙ 後台參數」與「🗺 地形版本」改由 `admin.html` 卡片開啟。
   - 將參數純定義抽出到共用檔 `world/hsettings_defs.js`，`world/hsettings.js` 新增 `regDefs()` 讓 `admin.html` 在沒有 WebGL 的環境下也能顯示並編輯全部參數（`hchart.js` 與 `hglobe.html` 僅補各欄 `apply` 回呼）。
   - `hglobe.html` 以 `<dialog id="adminDialog">` 內嵌 `admin.html`（上方標題列帶 `#adminClose` `✕ 關閉`，隔離滑鼠／滾輪／鍵盤避免透傳給地球儀）；內嵌時點 `admin.html` 的「🌍 地球儀」改以 `postMessage({ type: 'blocksail:closeAdmin' })` 關閉彈窗，`world/hera.js` 的「🔄 重新整理」改用 `G.top || G`。

3. **航海左側面板（`world/hsail.js`）**
   - `?` 教學彈窗沿用羅盤向量函式（`windArrow` / `currentArrow` / `turnArc`）繪製圖例，並於羅盤下方補上吃水與即時水深讀數 `#sailDepth`。
   - 羅盤 `dial()` 真風與視風統一由外緣 `R - 8` 向內畫，並修正 `windArrow()` 的 `sideLen = Math.min(length * 0.62, Math.max(8, length - head - 8))` 避免低風速時兩側副線擠壓箭頭。
