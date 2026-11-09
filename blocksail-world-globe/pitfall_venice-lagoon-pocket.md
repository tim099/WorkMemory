---
id: pitfall_venice-lagoon-pocket
topic: blocksail-world-globe
title: 威尼斯：屋頂台地、潟湖假深坑被挑成入口點（淺區 shoal）、索引照位置拼接
type: pitfall
status: active
created_at: 2026-11-09
created_by: unknown
links: []
related_docs: []
---

TASK-1216 威尼斯（2026-11-08，gura）踩到的三個坑，地中海、潟湖、河口港都可能再撞：

1. 城裡的屋頂被當成地面：世界地圖把威尼斯本島墊成 16～25 m 的台地（同阿姆斯特丹）⇒ tools/relief_rings.py 加一框，10～40 m 一圈都抽不到 ⇒ 第 0 帶照離岸距離接（中位 1.4 m）。圖磚 z10 先看共用 _cache/terrain-raw/tiles10 有沒有（威尼斯本來就有，不用下載）。
2. ETOPO 在潟湖裡是 5～20 m、還有一個比 20 m 深、接不到外海的假坑：harbour_deep 沒給 --via 會鑽進去；nav_ports 只在港口 ±14 km 找「周圍 1 km 都 ≥ 20 m」的入口點 ⇒ 挑中假坑 ⇒ 那座城跟外面的邊在導航網上找不到、退回避陸航線（最淺 −1 m，穿陸）。
   修法：改線表 lines 帶 shoal: 1（淺區，WORLD_FORMAT §22.1）⇒ bathy_extract.py --apply 先墊淺、再彎水道；威尼斯是 tools/med_shore.py venice --shoal 產生。量法：nav_ports 的入口點座標要落在外海那一側（--png 看一張）。
3. 索引只接自己的：HEAD 的 world/bathy/index.js 本來就有一筆 lines（marmara-1453）被記成 depth 0、兩筆雜湊對不上表 ⇒ 拼接時照位置換自己那幾筆，⛔ 不要照 id 或 depth 重排整張 edits。coast、floor 這種只動索引的改動不必 --apply。

另：nav_ports、nav_bake 要 NODE_PATH 指 @napi-rs/canvas（同 nav_check）；合一次 main 只要範圍檔有變，所有規劃都過期（town_bake --all 14～20 分鐘），航線照 nav_stale 判。
