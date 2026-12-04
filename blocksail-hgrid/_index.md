# 工作記憶索引 — blocksail-hgrid

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## decision
- **decision_blocksail-is-hglobe** — Blocksail＝3D 地球儀；舊版 2D 只當參考、打包只帶 3D 讀的

## knowhow
- **knowhow_hglobe-sea-weather-shadow** — 地球儀近看的海、海上天氣、船燈、近景陰影（hsea／hship／hshadow）
- **knowhow_hglobe-ui-lighting-2026-11-30** — hglobe 時鐘面板、日照與月光、UI 模式框架與遊戲擺船
- **knowhow_hgrid-water-2026-11-29** — 高度格水面層與河流到海：拍板、坑、還沒做
- **knowhow_hship-snapshot-nav-3d-buoy-2026-12-02** — 高倍速單幀快照、統一物理船、船底導航線與 3D 浮標（2026-12-02）
- **knowhow_mask-fractop** — 遮罩的幾成是水照這一帶存到的最細層（全球湖拉近不見）
- **knowhow_surface-wind-surfwind** — 船吃到的風改成海面的風：觀測海面月平均＋擾動照緯度正規化成觀測 σ

## pitfall
- **pitfall_falls-shading** — 瀑布演出的判斷與坑（湖岸白點、fdbg、藏著的面板）
- **pitfall_hglobe-sea-pitfalls-1201** — 海浪別追風、陰影貼圖讀寫同一張、預覽探針只包一層
- **pitfall_hglobe-url-params-swallowed** — hglobe.html 網址參數接在行尾註解後面就沒跑；battle.html 指紋換了格式
- **pitfall_legacy-header-fingerprints** — 舊版程式加註解前先分：指紋去註解算的才加
