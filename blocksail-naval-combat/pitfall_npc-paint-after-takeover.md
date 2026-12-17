---
id: pitfall_npc-paint-after-takeover
topic: blocksail-naval-combat
title: NPC 塗裝開打後掉色：接管與破損兩處會查不到
type: pitfall
status: active
created_at: 2026-12-17
created_by: trailhead
links: []
related_docs: []
---

NPC 船的塗裝是畫的時候換色，`world/hpaint.js` 照「船型＋NPC 編號」挑哪一款。開打時有兩個地方會查不到，退回原廠色：
- 船被接管時 `npc` 拿掉。現在多一格 `paint` 記原本的編號，接管、被俘、存檔都跟著船的資料走。
- 第一次挨打後型名變成「型#vox:編號」。選色前要先去掉 # 後面那段。任何照 `sh.type` 查表的新功能都會踩到這一格。

格子裡存的是原色，所以照格子上色的東西（碎片、斷開的船塊）要另外經過 `coat()`。水面倒影是自己的著色器，也要套 `voxel()`。新增畫船的地方時，這三條路都要想到。

實機驗過：演出、接管、挨打、入隊四段的色值相同。換旗艦、讀檔、斷開的船塊只讀過程式。
