# 工作記憶索引 — blocksail-town-roads

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## decision
- **decision_district-links-hand-drawn** — 城區之間的路手拉、只自動檢查連通（links 欄、town_link.js、town_bake 連通關）
- **decision_road-profile-cs** — 路面照 Cities: Skylines：平滑縱斷面＋挖填上限＋路口釘住

## knowhow
- **knowhow_bank-pave-field-1335** — 河堤、海堤頂面併進路面距離場的做法與代價（TASK-1335）
- **knowhow_bridge-looks-stairs-pipeline** — 城際道路的橋：外觀、淨空、石階、併橋與重跑順序
- **knowhow_deck-surfaces-folk-stairs** — 碼頭、棧橋、樓梯是地形上方的板子：鎮民照面板走、skala 上岸路補根（2026-10-26）
- **knowhow_mountain-link-segments** — 陡山的遠城區路：分段找、斷崖段放寬坡度（TASK-1401）
- **knowhow_plaza-fill-and-gen** — 廣場：填圈、自動生成、兩份種類白名單
- **knowhow_road-raise-drawn-terrain** — 路面墊到畫出來的地表（節點服務）＋路面被蓋自檢
- **knowhow_road-stairs-wall-joins** — 路接地塊的樓梯、牆接建築：規則、坑、怎麼驗

## pitfall
- **pitfall_bridge-bank-shapes-1335** — 長路切段不改名、橋比整座、河堤打結（TASK-1334／1335）
- **pitfall_district-switch-clock-jitter** — 換城區時模擬等整圈塊、城鎮時鐘來回跳 ⇒ 鎮民原地抖
- **pitfall_grid-alignment-noise** — 量路面要用遊戲那一套格子（海域原點 0.25°、4 m、三角形內插）
- **pitfall_hand-link-on-generated-endpoint** — 手拉的路不要接在生成器挑出來的路端（主路終點照適地挑，換土壤就會動）
- **pitfall_lot-bank-overrides-road-z** — 地塊的邊坡最後套：地塊旁邊幾公尺的路面不照規劃的 z
- **pitfall_main-red-district-reach-after-rebake** — 整串重烘後 main 的城區檢查變紅：擋所有範圍檔提交（突尼斯拉古萊特）
- **pitfall_mombasa-1666-terrain-districts** — 蒙巴薩 cpass<0.3 零主路與 town_districts 換行雙鍵坑
- **pitfall_narrow-road-grid-and-4m-cells** — 窄路網格碎掉、4 m 格的轉角、worktree 的換行雜訊（2026-10-23）
- **pitfall_need-before-terrain** — 取地形前沒 W.need ⇒ 量到粗略層（和平港假埋 13 m）
- **pitfall_snapgates-shared-vertex-dedup** — snapGates 的 nX 穿牆頂點未去重會誤計兩次而跳過門洞對齊
- **pitfall_testmap-copy-chunk-id** — 複製測試圖要改每個地形塊檔裡的海域 id
- **pitfall_use-without-model-silent-skip** — 規劃的用途挑不到模型時遊戲靜靜跳過（只有 skip 看得到）
- **pitfall_wrapup-1401-202611271410** — 收工紀錄 TASK-1401：《Blocksail》咖啡：摩卡的高地遠城區烏代因、生咖啡豆與阿拉比卡、咖啡館的…
