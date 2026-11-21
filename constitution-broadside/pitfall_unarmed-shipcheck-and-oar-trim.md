---
id: pitfall_unarmed-shipcheck-and-oar-trim
topic: constitution-broadside
title: 無砲商船彈藥庫誤報、小艇架 footcheck 與單側推力自動壓舵（tartane／gondola）
type: pitfall
status: active
created_at: 2026-11-17
created_by: apex-one
links: []
related_docs: []
---

### 1. 無砲商船 `shipcheck` 誤報修正（`src/js/75_shipcheck.js:283`）
- 現象：`guns = []` 的純商船（例：`tartane`）沒有彈藥庫（`mags`）卻被 `!sh.mags.length` 無條件報警告。
- 作法：改為 `if (!sh.mags.length && sh.guns.length)`，只有配置艦砲的船隻才要求火藥庫。

### 2. 貨艙口上方小艇架 `footcheck` 距離坑（Sculpture `boat-skids`）
- 現象：小艇架橫跨主貨艙口上方時，`footcheck` 往下搜 12 格落入貨艙底（距 31 格）報 `no_foot_within_12`。
- 作法：在 `boat-skids` 中線增設 `z=36` 縱向龍骨托樑（`cradle_y=[95,96,97]`），並收斂主艙蓋上掀角（`open_deg=30`, max `z=33.5 < 36`），避免與托樑碰撞。

### 3. 單側動力不平衡自動壓舵導正（`31_drive.js`、`31_sailing.js`）
- 計算 `rmaxTrim = rmax * (HELM_TQ ? helmRudOk(sh) : helmK(sh))` 與 `rateTrim = clamp(-oS, -rmaxTrim, rmaxTrim)`。
- `helmRudOk(sh)` 只計**實際完好舵面佔比**，刻意排除娛樂模式「無舵仍保底 50% 轉向」；舵被打壞回傳 0、或 `|oS| > rmaxTrim` 時保留真實偏轉。
- `driveStep` / `helmDiffStep` 的差動比例讀取主動舵令 `sh.rudderCmd`（而非含 `rTrim` 的 `sh.rudder`），防止導正佔用的舵角反向折損雙側動力推進力。
