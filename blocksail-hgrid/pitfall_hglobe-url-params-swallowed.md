---
id: pitfall_hglobe-url-params-swallowed
topic: blocksail-hgrid
title: hglobe.html 網址參數接在行尾註解後面就沒跑；battle.html 指紋換了格式
type: pitfall
status: active
created_at: 2026-12-01
created_by: kotoko
links: []
related_docs: []
---

hglobe.html 的網址參數那幾行是一長串 `if (…) …; if (…) …;` 接一個行尾 // 註解 —— 新的參數接在註解後面就整句沒跑，不報錯。2026-12-01 抓到：?moonl＝（96ed4ba65 加的）、?rate＝、?shadow=0 從來沒生效；貼地的霧 ui.fog.checked = Q.get('fog') === '1' 硬設，存的預設蓋不過。summit 同一天另外抓到一行註解吃掉三個 uniform。
量法：帶參數開頁、讀滑桿的值；改完 grep -nE "//[^\n]*[;)] *if \(Q\.get" hglobe.html 應該是 0 行。
另一個同族：tools/ship_bake.cjs、world/ship_cache.js 讀 battle.html 的 blockside-src 指紋，TASK-1271 起核心包進 #bs-core 的字串（引號跳脫）⇒ 字面比對永遠找不到 ⇒ build.sh 第一步就停、雙擊的視窗一閃即關。修成兩種都認（92fffae07），兩邊算出同一串（node 與瀏覽器各量一次）；build.sh 雙擊時結束前等 Enter。
