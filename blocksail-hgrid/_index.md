# 工作記憶索引 — blocksail-hgrid

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## decision
- **decision_berth-five-tiers-decoupled** — 泊位五級、模擬照該有的泊位數（跟畫面脫鉤）
- **decision_blocksail-is-hglobe** — Blocksail＝3D 地球儀；舊版 2D 只當參考、打包只帶 3D 讀的

## knowhow
- **knowhow_grab-drag-anchor** — 左鍵拖曳錨點：別用 surfaceDir、拖曳中鎖看的那一點高度
- **knowhow_hglobe-sea-skyrefl-wakefbo-20261206** — 海面 Seascape＋星空反射抗閃爍（uRefl）＋船尾 FBO 波動／世界鎖定（uWkOff）／雙翼長航跡（ARMS）
- **knowhow_hglobe-sea-weather-shadow** — 地球儀近看的海、海上天氣、船燈、近景陰影（hsea／hship／hshadow）
- **knowhow_hglobe-shot-pitfalls** — hglobe 拍對照圖：藏窗格、play=0 不重畫、動畫蓋掉差異圖
- **knowhow_hglobe-ui-lighting-2026-11-30** — hglobe 時鐘面板、日照與月光、UI 模式框架與遊戲擺船
- **knowhow_hgrid-water-2026-11-29** — 高度格水面層與河流到海：拍板、坑、還沒做
- **knowhow_hship-snapshot-nav-3d-buoy-2026-12-02** — 高倍速單幀快照、統一物理船、船底導航線與 3D 浮標（2026-12-02）
- **knowhow_mask-fractop** — 遮罩的幾成是水照這一帶存到的最細層（全球湖拉近不見）
- **knowhow_port-gen-regen-sharding** — 港口生成：清單重跑、Build 分片、兩個快取與坑
- **knowhow_river-lake-seascape-and-estuary** — 河湖接回 Seascape 波浪與河口封堤清除（docs/HGRID §8.38）
- **knowhow_surface-wind-surfwind** — 船吃到的風改成海面的風：觀測海面月平均＋擾動照緯度正規化成觀測 σ
- **knowhow_town-coords** — 城的位置怪，先查清單座標的精度
- **knowhow_town-veg-clear** — 城鎮的植物退讓：記憶體現算、不寫磁碟

## pitfall
- **pitfall_bake-manners** — 跑重算別卡死 Tim 的電腦，場別開太大
- **pitfall_falls-shading** — 瀑布演出的判斷與坑（湖岸白點、fdbg、藏著的面板）
- **pitfall_flat-spikes** — 平的海岸上幾十公尺的單格尖刺
- **pitfall_float32-anchor-speckle** — 遠處一粒一粒的白點先懷疑 float32 錨點（hsea 12-06）
- **pitfall_game-mode-ship-surface-frozen** — 遊戲模式船浮在舊水面：時鐘停著核心不走步
- **pitfall_gen-layer-swap-others** — 換生成層會蓋掉別人後來重跑的那一份；港口重跑後連線要重接
- **pitfall_hcoast-carved-riverbed-cliff** — hc_bake 誤把 L17 下刻低於 0m 河道標為海蝕峭壁導致 52m 水壁（docs/HGRID §8.39）
- **pitfall_hglobe-sea-pitfalls-1201** — 海浪別追風、陰影貼圖讀寫同一張、預覽探針只包一層
- **pitfall_hglobe-url-params-swallowed** — hglobe.html 網址參數接在行尾註解後面就沒跑；battle.html 指紋換了格式
- **pitfall_legacy-header-fingerprints** — 舊版程式加註解前先分：指紋去註解算的才加
- **pitfall_town-nightlight-zoom-jank** — 縮放卡頓：夜燈 key 帶 ex、內容清單每張重排（htown_content 在指紋裡別改）
- **pitfall_view-terrain** — 生成器量的地面不是玩家看到的地面
