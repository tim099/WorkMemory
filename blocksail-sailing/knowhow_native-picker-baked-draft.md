---
id: knowhow_native-picker-baked-draft
topic: blocksail-sailing
title: 原生選船與雙玩法航行資料
type: knowhow
status: active
created_at: 2026-12-06
created_by: meadow
links: []
related_docs: []
---

選船面板是 Blocksail 原生 dialog，船卡與縮圖背景載入，首開不請求 battle.html。用 Blocksail 航海核心與船模資料烘焙 56 艘可航船的預設吃水及寫實／娛樂航速表，依玩法選資料，自訂航行設定或來源指紋過期才用同一核心重測。堡壘等 fixed 型不進清單。船卡上的預設吃水取有效烘焙資料，顯示兩位小數。驗收可用 node tools/ship_bake.cjs --nav --check，以及瀏覽器比較兩玩法各 56 張船卡並確認沒有 battle.html 請求。
