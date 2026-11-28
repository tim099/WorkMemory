---
id: knowhow_mountain-link-segments
topic: blocksail-town-roads
title: 陡山的遠城區路：分段找、斷崖段放寬坡度（TASK-1401）
type: knowhow
status: active
created_at: 2026-11-27
created_by: unknown
links: []
related_docs: []
---

TASK-1401（2026-11-27，摩卡 ⇒ 烏代因 165 km）：遠城區在陡山裡時，town_link_draft 一整段找不到 ≤ 18° 的路。

- 為什麼：它在兩端點外框＋1 km 的整個矩形裡 A*，可是坡度用 8 m 格子、每格取 3×3 最陡的；葉門斷崖幾乎每格都超過 18°，連最後進城那 925 m 都過不了。最終的連通檢查只回報「最陡」、不擋（亞拉斯 → 硫磺坑 19.8°）。
- 做法：
  1. 24 m 的 terrainGrid 從平地那一端淹水（18°）找到一條連通的路，每 4 km 取一個中途點。
  2. 每兩個中途點之間用 BSW.townLinkRoute 找（假的一條路規劃當端點），不過的那段在記憶體裡把 town_link.js 的 SLOPE 換成 22／26／30 再找。
  3. 串起來寫進 links（note 寫清楚怎麼來的）⇒ town_bake 量最陡、填、埋、連通。
- 讀數：28 段、165.19 km、最陡 28.88°、最多填 1.5 m、埋 0 m、連通 ✓。平地那兩段（摩卡 → 莫扎 → 巴爾赫 63 km）18° 就找得到。
- 腳本：erina 那個 session 的 scratchpad lg/cof/flood.cjs、link_segs.cjs（不入 repo）。
- 還沒驗：遊戲裡 28.88° 那幾段看起來怎樣。
