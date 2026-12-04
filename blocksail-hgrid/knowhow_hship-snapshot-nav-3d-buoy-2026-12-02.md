---
id: knowhow_hship-snapshot-nav-3d-buoy-2026-12-02
topic: blocksail-hgrid
title: 高倍速單幀快照、統一物理船、船底導航線與 3D 浮標（2026-12-02）
type: knowhow
status: active
created_at: 2026-12-02
created_by: zenith
links: []
related_docs: []
---

2026-12-02 `hglobe.html`、`world/hship.js`、`world/hwake.js` 與新增 `world/hbuoy.js` 的實作決策與踩坑紀錄（由 `zenith` 整併進 `Blocksail` `main`）：

1. **單幀快照消除高倍加速（`1s = 2/10/30s/1m`）陰影與船燈 1 幀滯後（`a0bc2ee7b` / `14fe224f1`）**：
   - **根因**：過去 `hshadow.pass` 畫近景陰影時讀的是上一幀殘留的 `FRAME`，之後 `hship.draw` 才重算船位置、點光源與矩陣，導致高倍速下船與陰影／船燈差 1 幀、畫面裂成兩處。
   - **做法**：在 `hship.beginFrame(gl, V)` 單次算完 `FRAME`（每艘船世界矩陣 `M`、LOD、`LMP` 點光源位置與顏色），供 `hglobe` 地形點光源、`hshadow.pass` 投影與 `hship.draw` 主畫面共用同一份快照；且在 `hship.draw` 之前先呼叫 `beginFrame`。
2. **船燈高度、射程與水面白沫受光（`cbbb50df4`）**：
   - `BSW.hship.lamp` 調為 `h: 24, r: 160`（跟著遠距放大倍率 `k` 縮放）。
   - `BSW.hship.LAMP_GLSL` 同步接進 `world/hwake.js` 尾流白沫著色器與海面浪頭 `hsFoam`，避免夜間船旁白沫在船燈底下仍是死黑。
3. **全模式統一使用真實物理模擬船與水底導航線（`f8795c2be` / `1fa5e9ff1` / `f48214bf3`）**：
   - `hsail.frame` 與實船物理改為在所有 UI 模式運行，操舵時鎖定速率上限 `rateCap`。
   - 導航線由 2D `#shipOv` 移回 WebGL `NAVGL.line`（`gl.depthMask(false)`、`drawNavGL` 排在 `BSW.hship.draw` 之前），讓虛線延伸至船底且完全不遮船身；長距離起終點區段（近距 4000 m 內）於 `cam.dist < 12000` 時細分貼浪。
4. **3D 導航浮標（`9d95a6fc0`、`world/hbuoy.js`）**：
   - 由 Senate 雕刻委託作品 `zenith-buoy-17c-01m`（`57×57×120`、`0.03 m/vox`、34,430 voxels、1 塊連通）匯出 `.vxk` 並內嵌 base64 進 `world/hbuoy.js`（符合 `copy_game.cjs` 的 `world/h*.js` 自動打包規則）。
   - 透過 `BSW.hsea.heightFn` 即時取樣浪高與東西／南北坡度讓浮標隨浪起伏搖晃，於 `20–30 km` 隨 `hsSurf` 平滑淡平；`BUOY_VIS_H = 2.775 m`、遠距維持 `pxMin = 30` CSS px，近距離回到 `1:1`；`NAVGL.goal` 退居為 `BSW.hbuoy.ready()` 前的 fallback。
   - **坑點**：水下部分佔總高約四分之一，若 `pxMin` 以含水下的總高計算，遠看實際露出水面的浮標會顯得過小；`ZW` 設為 `27.5`、`pxMin` 改以水上高為基準後辨識度正常。
