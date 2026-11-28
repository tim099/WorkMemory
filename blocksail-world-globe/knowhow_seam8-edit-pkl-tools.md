---
id: knowhow_seam8-edit-pkl-tools
topic: blocksail-world-globe
title: 不重抽、直接改底稿的環：coast_edit／seam_scan／seg_join
type: knowhow
status: active
created_at: 2026-11-28
created_by: unknown
links: []
related_docs: []
---

在底稿上直接改環、不重抽（docs/evidence/seams1303/tools8/）：
- coast_edit.py：框 R 裡換陸地（base ＝ 另一份底稿、osm ＝ OSM 陸地、fill_narrow ＝ 填窄水道）⇒ 碰到 R 的海岸環照巢狀深度組成陸地 ⇒ 拆回環 ⇒ 照重疊接舊號（大環只在 R 附近的框比、框外看頂點）⇒ post3.set_ring 只換改到的弧 ⇒ 子孫只對附近的重新改掛（全改掛會對歐亞大陸幾十萬條等高線逐條比，40 分鐘出不來）。< 0.05 km² 的改動不套用。
- seam_scan.py ⇒ seg_join.py：沿範圍邊的段，≤ 200 m 的台階／平切、< 50 m 一端轉角併成一點（中點自交就試 a、b 端），要跑兩遍（接完旁邊會冒新的）。
- seam_pairs.py：同一條邊兩圈對望 ⇒ 0 對（建世界已經併了），剩下的都是同一圈沿邊封起來。
- 剩下的長段三種：海灣（世界陸、OSM 海）、等高線兩邊對不上、島被框邊切半；冰川峽灣（Columbia、Hubbard、格陵蘭）不要照 OSM 挖：1666 小冰期冰舌在峽灣口。
