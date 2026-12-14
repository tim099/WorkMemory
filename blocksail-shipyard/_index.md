# 工作記憶索引 — blocksail-shipyard

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## knowhow
- **knowhow_fleet-capped-by-yard-materials** — 船隊規模卡在船廠缺料；倉儲加大經作坊換配方擠掉帆布
- **knowhow_ship-guns-weight-cargoT** — 船上的砲：Blockside 載重已經含滿配的砲
- **knowhow_ship-type-and-bilge** — 船型與船名對照、艙底梯驗收
- **knowhow_shiprise-townrise-minimax-and-yard-hull** — shipRise/townRise: yard-hull split and 26-connected Minimax

## pitfall
- **pitfall_guessed-hoarding-twice** — 少船、缺料先量進出與所在，不要直接猜囤積
- **pitfall_wrapup-1270-202611120046** — 收工紀錄 TASK-1270：家族倉儲：基礎 1000 桶、倉庫建築照尺寸加量

## pointer
- **pointer_probes-and-checks** — 量船廠、倉儲、船隊的探針在哪；fleet_check 的時間與既有 ✗
