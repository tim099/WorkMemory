---
id: pitfall_fire-sail-crew-pitfalls-1213
topic: blocksail-naval-combat
title: 海戰的火、救火、帆著火：六個坑（AMMO、EV、帆高、閒著砲班、殘船、行內註解）
type: pitfall
status: active
created_at: 2026-12-13
created_by: unknown
links: []
related_docs: []
---

海戰的火、船員（TASK-1494，2026-12-13）踩到的坑：

1. hrig 匯入 Blockside 的函式在 node 底下要 BSW.AMMO：瀏覽器是 hsail_core 載引擎時建的，node 沒有 ⇒ 撕帆那一行丟例外被接住、整段靜默失效（hrig_check ⑨ 從 a1f7b8247 一直紅）。自檢要照 native/vox/vox_codes.h 的 X-macro 自己建（tools/hrig_check.cjs 檔頭）。
2. hgun.js 的 EV 是 events() 裡的區域變數；在別的函式用 EV.xxx ⇒ ReferenceError、整張的事件迴圈斷掉（遊戲跳錯誤視窗）。事件迴圈外一律 BSW.EV。node --check 抓不到。
3. 帆的高低（救帆潑熄還是割下來）要照帆現在的樣子量（R.sail(k).pos，同 Blockside s.bb），不要照布的原形 p0：張著的帆垂得低，憲法號主帆原形帆腳 4.1 m、實際 1.5 m。
4. hcrew_check 裡沒有敵艦 ⇒ 閒著的砲班判定會把每一組都當閒著、死了的砲手不補（Blockside 同）；量補位的那一段要先 Cr.idle(0, 0, …) 關掉。
5. hcrew_check ③c 留下的東寧洋船讓後面每步多 25 ms（⑪ 三輪 321 秒 ⇒ 3.3 秒）；新段落開頭 V.clear()。
6. 行內註解吃掉同一行後面的程式（今天兩次：survey 那一行吃掉 medNeeds／roam／dutyTick；火聲那一行吃掉 dm = …）—— 註解一律放行尾最後、或另起一行；改完先 node --check／編過再跑自檢。
