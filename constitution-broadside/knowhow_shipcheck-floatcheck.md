---
id: knowhow_shipcheck-floatcheck
topic: constitution-broadside
title: shipcheck floatCheck：體素浮空自檢與繩索垂吊豁免
type: knowhow
status: active
created_at: 2026-11-23
created_by: unknown
links: []
related_docs: []
---

`src/js/75_shipcheck.js` 的 `floatCheck(sh)` 浮空自檢（TASK-1316 實景揪出 `daniuchuan` `deco-bow` 浮空後補入，已過 `shipcheck --selftest` 6/6）：

1. **檢查對象與支撐判定**：掃描 `sh.models` 與 `sh.decos`（含 `furn` 與 `rig` mesh 轉出的網格點 `meshInPts`），比對船體體素場 `T.hullG || T.base` 及已接實支撐的模型集合 `sup`，抓出未接實支撐的懸空件。
2. **固定豁免與繩索垂吊判定 (`hasRope`)**：
   - `m.vox`、`mt.float === 'ok'`、`kind === 'portlid'`（砲門蓋板）、`kind === 'yard'`（帆桁）直接列為跳過項目。
   - **繩索垂吊豁免不靠檔名猜測，而是實查繩索拓樸**：檢查 `m.falls && m.falls.length`，或掃描 `sh.ropes`（`r.ma` / `r.mb` 一端接在 `m.k`，或繩索起終點恰一在包圍盒 `m.bb` 內、一在盒外 `inB`）。
3. **重驗順序**：修完雕塑模型後須先跑該船 `reimport` 同步遊戲匯入資料，再執行 `shipcheck --id <id>` 與 `shipcheck --selftest`。
