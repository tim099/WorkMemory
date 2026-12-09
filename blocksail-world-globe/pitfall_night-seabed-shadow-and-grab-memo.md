---
id: pitfall_night-seabed-shadow-and-grab-memo
topic: blocksail-world-globe
title: 夜間海面地底太陽假影與城鎮稀疏格拖曳 4^k
type: pitfall
status: active
created_at: 2026-12-09
created_by: unknown
links: []
related_docs: []
---

1. **夜間海面節點亮暗直線（hglobe.html）**：太陽在地平線下時，`shadowPass` 與 `nearTerrain` 仍會繪製陰影，且 `deepSea(nd)` 只在深海節點跳過繪製海床；鄰近靠岸節點的海床擋住從地底往上照的陽光，而 `FS` 裡 `deepN` 直接乘 `mix(0.72, 1.0, shd)` 未乘地平線遮罩 `sunVis0`，導致非 `deepSea` 節點在夜間吃進 28% 假陰影。修法：在 `FS` 計算 `sunVis0 = uReal > 0.5 ? smoothstep(-0.02, 0.06, cz) : 1.0`，地平線下將 `shd` 混回 `1.0`。
2. **城鎮／道路初次左鍵拖曳卡頓（hglobe.html `grabAnchor` / `surfaceDir`、world/htown_edit.js `pick`）**：`waterGrid` 與 `heightAt()` 把 `proc` 設為 `null` 時，`Grid.prototype.cell()` 不走 `_pc`，若未包 `memo()` 也不傳 `o.lv`，遇上城鎮 L20–L23 大量 `NONE` 稀疏整地檔會退回 `4^k` 遞迴（單次拖曳逾百萬次 `cell()`、112–271 ms）。修法：`grabAnchor()` 優先用 `BSW.hnodes.sample()` 對齊渲染節點，fallback 與 `surfaceDir()` 一併包進 `waterGridNow().memo()` 並共用 `o.lv` Map；`htown_edit.js` `pick()` 亦包進 `G.memo()`。
