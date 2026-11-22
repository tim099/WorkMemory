---
id: pitfall_slivers-after-expand
topic: blocksail-world-map-data
title: 抽分區、補小島之後必跑 region_slivers（門檻、遊戲重疊的尺）
type: pitfall
status: active
created_at: 2026-11-22
created_by: zenith
links: []
related_docs: [docs/WORLD_TOOLS.md]
---

抽完分區（land_expand）、補完小島（environment_repair）以後**必跑** `python -I -X utf8 tools/region_slivers.py --write`（TASK-1349；docs/WORLD_TOOLS.md §5.3.2），把新舊邊界對不齊留下的細縫併回鄰區；有剩 ⇒ exit 1，每片帶原因。

查回來很貴的：
- 門檻 0.4／同代碼 0.3，不是 0.5：沿岸細條一邊貼省、一邊是海 ⇒ 貼邊比例幾何上就 ≈ 0.5（浮點一抖 0.4999）；三角形殘片 1/3。不同代碼 0.3 會開始把奧蘭、芬蘭補片併給隔壁的省。
- shapely 量重疊面積 0，不代表遊戲不判重疊：BSW.areaOverlap 用 segX＋邊往內挪 1e-6° 取點 ⇒ 扣第三片時要先多擴 1e-8°（同 --outline-m），併完照遊戲的尺驗（工具裡的 game_overlap）。
- 同一輪相鄰兩對各自搭橋 ⇒ 橋疊在一起。一輪裡兩片周圍都鎖住、下一輪重掃。
- 「對方頂點一個不能少」這條驗法會誤擋：零寬切口合上時，切口底的點進到裡面 ⇒ 改驗面積不能少。
- 改分區檔 ⇒ 只有範圍碰得到的城 `#areas` 過期（這次 5 座）；重烘比 plan 跟 main 相同，重烘好的抄回主樹 world/townplans。
- 跑一次約 10 分鐘（1,155 片、51 輪）；11 檔 areas_check --step 50000 並行 4 支約 30 分鐘（regions-europe 16 分最慢）。
