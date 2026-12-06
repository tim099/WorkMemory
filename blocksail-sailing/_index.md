# 工作記憶索引 — blocksail-sailing

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## decision
- **decision_tim-1201-sailing-mode** — 航海在 Blocksail 重做、核心 C++、自動調帆為主（Tim 2026-12-01）
- **decision_wake-world-clock-30x** — 高倍速白沫：留在海面、照世界的鐘加速最多 30 倍（不跟著船搬）

## knowhow
- **knowhow_funnel-smoke-hsmoke** — 煙囪排煙 hsmoke：照主機出力；看不到煙先換角度
- **knowhow_native-picker-baked-draft** — 原生選船與雙玩法航行資料
- **knowhow_phase1-probe-and-traps** — 航海模式第一段：怎麼在藏著的窗格量、踩過的坑
- **knowhow_real-vs-fun-speed-model** — 寫實照視風＋船體水阻、娛樂照 Blockside 真風表；水線長從體素量
- **knowhow_sail-hud-and-icons** — 左側航海 HUD 排版（SOG 優先／不斷行）、像素圖示與說明彈窗

## pitfall
- **pitfall_hchart-3d-ship-offscreen-light-and-wrap** — 波托蘭古海圖 360° 無縫覆蓋、模式保持與離屏 3D 船模同半場採光
- **pitfall_trade-map-port-marker-endpoints** — 貿易圖的港口選取圈與陸路端點
- **pitfall_wake-cost-measure-in-browser** — 白沫成本與空隙：node 量不到浪高的成本、每秒 60 張量不到空隙
