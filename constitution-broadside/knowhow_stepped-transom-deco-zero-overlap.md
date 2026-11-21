---
id: knowhow_stepped-transom-deco-zero-overlap
topic: constitution-broadside
title: 階梯狀船殼裝飾牌額零重疊貼合法（沙船實例）
type: knowhow
status: active
created_at: 2026-11-19
created_by: kaguya
links: []
related_docs: []
---

當船殼首尾在 z 軸方向有外斜退階（例如沙船方艏自 z=30 往前退 1 格、船艉封板自 z=36 往後退 1 格）時，若將 `deco=1` 裝飾牌額做成平板垂直結構並貼齊外層，會與內退/外退那一排船殼體素共面或重疊，導致 WebGL 實機出現明顯 Z-fighting（且靜態船隻自檢不會自動報錯）。

解法（以 `draft_deco.py` / `shachuan` 為例）：
1. 直接以船殼體素表各高度 z 的實際極值（bow outer `max_x` / stern outer `min_x`）為基準，讓牌額模板依 `z` 分段階梯偏移 `dx`（1 格），把接觸面做成完全吻合船殼階梯的形狀。
2. 確認設計基準座標 `at` 與模型 bbox 疊加後的 **voxel 重疊數嚴格為 0**，且距離為緊貼（0 空氣縫，避免遠近視角出現懸空感）。
3. 匯入 `Blockside` 後，必須用 headless Chrome + CDP（關閉觀察模式方框與 HUD 遮擋）近拍 `CAM` 特寫確認 WebGL 實機零閃爍才算完成。
