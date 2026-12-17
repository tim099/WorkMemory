# 工作記憶索引 — blocksail-sailing

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## decision
- **decision_tim-1201-sailing-mode** — 航海在 Blocksail 重做、核心 C++、自動調帆為主（Tim 2026-12-01）
- **decision_wake-world-clock-30x** — 高倍速白沫：留在海面、照世界的鐘加速最多 30 倍（不跟著船搬）

## knowhow
- **knowhow_clock-cap-hint-threshold** — 世界時間限速提示只在使用者倍速嚴格超過上限時顯示
- **knowhow_funnel-smoke-hsmoke** — 煙囪排煙 hsmoke：照主機出力；看不到煙先換角度
- **knowhow_native-picker-baked-draft** — 原生選船與雙玩法航行資料
- **knowhow_npc-rig-loop-real-cloth** — 演出船帆繩循環用玩家船同一套布錄（hrigloop）
- **knowhow_phase1-probe-and-traps** — 航海模式第一段：怎麼在藏著的窗格量、踩過的坑
- **knowhow_port-one-route** — 進出港接成一條航線：portSpliceIn／portSpliceOut／navHarbour
- **knowhow_port-trade-loaded-draft** — 城鎮交易與玩家載貨吃水
- **knowhow_real-vs-fun-speed-model** — 寫實照視風＋船體水阻、娛樂照 Blockside 真風表；水線長從體素量
- **knowhow_sail-hud-and-icons** — 左側航海 HUD 排版（SOG 優先／不斷行）、像素圖示與說明彈窗
- **knowhow_sail-roll-spread** — 帆捲住的原因、撐開約束與分組解算
- **knowhow_shipbake-staged-fp** — 演出船烘焙檔分段指紋（船殼／繩帆／路網各自對）

## pitfall
- **pitfall_hchart-3d-ship-offscreen-light-and-wrap** — 波托蘭古海圖 360° 無縫覆蓋、模式保持與離屏 3D 船模同半場採光
- **pitfall_hnpc-port-deadlock-and-rview-quota** — NPC 進離港死鎖與直布羅陀視野圈配額空窗期（hnpc.cpp）
- **pitfall_sail-mode-river-surface-height** — 航海模式內陸河湖（日月潭）水面高度基準（hsail.cpp／hsail.js）
- **pitfall_trade-map-port-marker-endpoints** — 貿易圖的港口選取圈與陸路端點
- **pitfall_voxelkit-double-load** — VoxelKit 被多支模組各自載入 ⇒ 船資料攔截失效、換船失敗
- **pitfall_wake-cost-measure-in-browser** — 白沫成本與空隙：node 量不到浪高的成本、每秒 60 張量不到空隙
