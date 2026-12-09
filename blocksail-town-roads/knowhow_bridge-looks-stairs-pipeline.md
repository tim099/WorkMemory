---
id: knowhow_bridge-looks-stairs-pipeline
topic: blocksail-town-roads
title: 城際道路的橋：外觀、淨空、石階、併橋與重跑順序
type: knowhow
status: active
created_at: 2026-12-09
created_by: unknown
links: []
related_docs: []
---

**城際道路的橋：外觀、淨空、石階、併橋（TASK-1486；HTOWN §27.7；main 607567bcb）**

**做法**
- 外觀表在 world/htown_content.js 的 BRIDGE_LOOKS：wood、arch。一筆橋可以寫 look；沒寫的話，橋長 15～40 m 用 arch，其他用 wood。
- 對照：網址加 ?brlook=wood|arch，全部的橋換成那一種。
- 橋面算法 bridgeProf／bridgeZ，CT.deckAt 用的是同一條：兩頭抬到「水面 ＋ 淨空 ＋ 板厚」。
- 產生器 tools/htown_link_gen.cjs 的 stairsPass：
  - 存 stairs: [起點那頭, 終點那頭]（公尺）。
  - 資料裡的路線停在石階腳，最後一段是三次曲線，到石階腳時對準橋軸。
  - 一段路兩頭都接橋、放不下兩個彎 ⇒ 兩個石階腳直接連直線。
  - 兩座橋之間的陸地短過 ISLE（--isle，20 m）⇒ 併成一座。
- 自檢 ⑧ 量端點對端點（不量離中線）。

**改 bridgeProf、BRIDGE_LOOKS、stairsPass 之後的重跑順序**
1. node tools/htown_link_gen.cjs --only bangka,changhua,chiayi,dagou,fengshan,hsinchu,kalihing,keelung,lukang,sinkan,tainan,tamsui（約 25 分鐘）
2. node tools/htown_river_gen.cjs（因為上一步會換渡口的編號）
3. htown_content_check（約 10 分鐘）＋ htown_check
4. 合併後，主樹的 gen/content 換成 worktree 重跑的那一份（生成層不進版控）。換之前先看主樹 gen/content/index.json 的時間，確認抄出去之後沒人動過。
5. node tools/htown_top_bake.cjs --only <道路連線的編號>：俯視圖畫的是路，不重烘的話遠看還是舊路線。

**坑**
- 抬高的橋跟路併在同一張距離場路網裡會出問題：端面切平之後，距離場照樣沿線往外延，跟路搶格點，混著的格子不照端面切，結果連出一片斜的三角面。
  ⇒ 用 world/htown_kit.js 的 netKey，讓抬高的橋自己一張路網。
- 生成的連線每段只記上一段（ends[0]），所以橋終點那頭的路不會被橋的 ends 點到。
  ⇒ 石階由橋自己沿軸蓋，不靠 ends。
- 截圖上的經緯度是游標指的那一點，不是橋的位置；連線還有年份（例：佳里興 1661～1704）。
  ⇒ 先用 node 從資料找最近的橋，再查那條連線的年份。
