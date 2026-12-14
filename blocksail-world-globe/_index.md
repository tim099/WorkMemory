# 工作記憶索引 — blocksail-world-globe

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## knowhow
- **knowhow_cache-borrow-framework** — worktree 借主樹的統一框架（cache.cjs LIST、src、cache_path.py、防漏 scan）
- **knowhow_europe-island-repair** — 歐洲小島補分區土壤：environment_repair --set europe 與安全閘
- **knowhow_globe-perf-measure** — 地球儀卡頓先量：卡的是整張重畫的點陣化，不是載入
- **knowhow_globe-town-plan-source-probe** — 地球儀上看城鎮規劃從哪裡拿、怎麼計時
- **knowhow_hglobe-ambient-audio** — 地球儀環境音 hamb.js：借 02_ambient、量法與 #seawx 的坑
- **knowhow_hglobe-i18n-admin-modal-2026-12-03** — 地球儀離線多語系（i18next）、後台統整彈窗與航海羅盤圖例對齊
- **knowhow_hglobe-nav-strait-regions-alt** — 海峽繞行的定位與分區、ALT、局部重烘驗證
- **knowhow_mode-switch-dock** — 遊戲裡換玩法、停靠出航（TASK-0867）的拍板、坑與量法
- **knowhow_nav-buoy-and-inspect-thumbs** — 海圖浮標同步與船廠／菜單圖示實作要點
- **knowhow_navmesh-block-reuse** — 導航網一塊一塊照用、城鎮規劃指紋只看碰到的、管線先後
- **knowhow_remote-unit-bake-and-districts-order** — town_bake 遠城區分開烘與 districts 須放最後一欄
- **knowhow_river-bank-ramp** — 河岸鋸齒是挖河丟掉的：改照離岸距離畫斜坡
- **knowhow_sail-entry-chunk-probes-1195** — 進航海與海圖塊的量法（Worker 量測版、階段時間點、對照組的坑）
- **knowhow_seam8-edit-pkl-tools** — 不重抽、直接改底稿的環：coast_edit／seam_scan／seg_join
- **knowhow_soil-grid-warn-ack-coast-gap** — 土壤全球格子、自檢確認不修、OSM 海岸後沿岸補片缺口（2026-11-22）
- **knowhow_water-mask-probe** — 遮罩與水體的量法：探針分類、湖整塊被跳過、三種水三條規則

## pitfall
- **pitfall_bathy-index-splice-edits-mask** — 拼等深線索引：自己的部分還有 edits 一筆、mask 一圈
- **pitfall_chunk-new-segment** — 海圖塊加新段：段 4 解碼讀過頭、包舊 chunks.js 的坑、快取指紋
- **pitfall_colombo-grid-yflip-and-worktree-submodule** — 可倫坡(1391)格網Y軸方向與含子模組worktree合入要點
- **pitfall_dateline-seam-layers** — 換日線接縫的六層與量法（切口在線上＋世界副本）
- **pitfall_full-reextract-memory** — 整份重抽：4,899 張圖磚的資料夾、兩小時、地中海那一框將近 20 GB（機器忙會 OOM）
- **pitfall_globe-save-ui-pitfalls** — 地球儀存讀檔與面板：同一物件比不出改動、details 收起還量得到高度、橫捲軸、進城按鍵太早
- **pitfall_greenland-ne-misdrawn** — NE 10m 在格陵蘭把峽灣畫偏 ⇒ 海岸照 ETOPO 2022 重畫的坑
- **pitfall_harbour-lines-far-interp** — 港口改線會讓幾公里外的海底跟著變深
- **pitfall_hship-profiles-stale-fingerprint** — hship_profiles.json 指紋隨 hship.js 過期；--nav 烘焙頁要載 hshipbake.js
- **pitfall_livorno-1666-shore-redo** — 利佛諾的岸照 1666 年重做：keep、--clip、還沒延伸的海底
- **pitfall_med-fine-extraction** — 地中海細區：疊兩套等高線、窄水道被封、原始圖磚在哪
- **pitfall_new-sea-area-set** — 新的一片海域另開一套（--set）分開抽：火山島、母岩分兩半、碎片、海洋分區
- **pitfall_new-town-port-1383** — 新城港的坑：新勢力、等深線表重排、阿拉伯沒穀物、作物名單改規劃
- **pitfall_night-seabed-shadow-and-grab-memo** — 夜間海面地底太陽假影與城鎮稀疏格拖曳 4^k
- **pitfall_parallel-region-claim** — 同一片海域兩個人同時做：開工前看 main 與看板，撞了以有單有出處的為準
- **pitfall_route-water-in-fingerprints** — route.js、water.js 在烘焙指紋裡：玩家行為放 globe.html，尋路圖缺邊補法
- **pitfall_seam8-measure-pitfalls** — 接縫第八輪的量法坑（畫圖裁切、cp950、量哪些邊、最粗層變動）
- **pitfall_senate-commit-timeout-blocksail-hook** — senate commit 120 秒上限撞 Blocksail 掛鉤 ⇒ 改 git commit 背景跑
- **pitfall_terrain-window-dependence** — terrain.js 框大框小會變（REACH 外的最近島嶼）—— 一塊單獨算＝整片一起算要量
- **pitfall_town-hash-baseline** — 重抽後比城鎮雜湊：基準要在同一個 commit 量（main 會被別人推走）
- **pitfall_venice-lagoon-pocket** — 威尼斯：屋頂台地、潟湖假深坑被挑成入口點（淺區 shoal）、索引照位置拼接
- **pitfall_wrapup-1303-202611281336** — 收工紀錄 TASK-1303：《Blocksail》地形：全球海岸線照台灣的做法（OSM 陸地當閘門）分批重建…

## state
- **state_hooghly-sagar-route-qa-20261128** — 胡格利河口靠泊、共用庫存與長途航線驗收

## pointer
- **pointer_atlantic-africa-cargo-1287** — 西非到好望角的貨物實裝與港鎮驗收
- **pointer_coast-fill-relief** — 補陸地（coast fill: 1）＋局部等高線表：在哪、怎麼畫、坑
