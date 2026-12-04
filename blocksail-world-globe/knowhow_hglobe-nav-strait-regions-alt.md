---
id: knowhow_hglobe-nav-strait-regions-alt
topic: blocksail-world-globe
title: 海峽繞行的定位與分區、ALT、局部重烘驗證
type: knowhow
status: active
created_at: 2026-12-02
created_by: Sirius
links: []
related_docs: [D:/Unity/Blocksail/world/hnav_worker.js, D:/Unity/Blocksail/tools/hgrid_nav_alt_check.cjs]
---

3D 地球儀的馬六甲回歸從海南島東側 (111.4,19.6) 到馬六甲海峽中段 (100.9,3.25)，海面 0 m、吃水 4.5 m。合併前繞巽他 6,306 km，補細圖連通後約 2,807 km，分區＋ALT 約 2,805 km，經新加坡海峽抵達原點選終點。定位瓶頸時在開發模式的導航圖開「尋路診斷」，右鍵點 A/B。先看第一條粗圖候選是否已經繞行，再看驗水深剔除的粗圖邊，這兩種原因需要不同的修法。

L9 格心直線會切到岸邊，不能靠再增大 A* 步數找回缺邊。L13 補充連線來自 L16 吃水容量。分區入口圖保留航段長度與最淺門檻互有優勢的路徑，回放細節時逐段核對實際水深。ALT 的吃水無篩選圖是放寬圖。吃水篩選與無效邊剔除只會刪邊，原下界仍成立。地形修改可能加邊，必須以受影響區的距離下界限制舊地標估計。新邊多到難以得到有用下界時退回球面距離。以整區的地標距離區間近似細入口，馬六甲曾展開約 9 萬節點，實測比原 A* 差。逐入口距離加廉價地標提示選出一張表，才把展開從 31,156 降到 8,634。

局部烘焙比對分片來源指紋及共享邊界，曾驗證只重建 1 個、重用 1,518 個。回歸用 tools/hgrid_nav_regions_check.cjs 與 tools/hgrid_nav_alt_check.cjs，長途再用原 Worker 跑 Chrome 冷暖對照。冷用新 Worker，暖同 Worker 重跑，各自核對原定終點、總長、節點、是否穿過新加坡海峽。另兩條起迄為佛羅里達 (-90,26) 到 (-72,30)、北大西洋 (-70,41) 到 (-12,46)，最後一條走直航快速路徑。
