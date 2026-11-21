---
id: pitfall_bridge-bank-shapes-1335
topic: blocksail-town-roads
title: 長路切段不改名、橋比整座、河堤打結（TASK-1334／1335）
type: pitfall
status: active
created_at: 2026-11-21
created_by: unknown
links: []
related_docs: []
---

TASK-1334／1335（2026-11-21）留下來的坑，下次碰城鎮的路、橋、河堤先看這幾條：
- 送給 Blockside 的長路照城區切段，段的 id 一律照原本那條路、多帶 sub ＝ [s0, s1]。Blockside 照路 id 找的東西（橋）都要連弧長一起看（townSubHas）；送出去的路 id 不唯一，唯一的是 id ＋ sub[0]（townDiff 照它比）。
- 橋要比「伸到坡頂之後的整座」（fullDeck），只比落水那一段會漏：Tette 落水段隔得開、伸完只隔 1.6 m。同一條路上的兩座也會伸完疊在一起（Pasqualigo）⇒ townBridgesOf 併成一座。
- bankLinks 在 waterCut 之後才補接頭路 ⇒ 它的橋以前完全沒跟別的橋比；而「不補」會讓那段河堤跟路網斷（Gorne 河口 4 塊地）。共用一個橋頭的 L 形是正常的：離角 r 公尺兩座只隔約 r，不算範圍要到 半寬 ＋ gap ＋ 2 m。
- 取樣的岸線（town_sample.js 平移＋斜接）在彎道內側會自我交叉打結 ⇒ town.js bankDeloop 剪掉；Blockside townBankJx 的「鉤」只抓單點轉 > 100°，抓不到多點累積的圈。
- 檢查：tools/town_lines_check.cjs（全部城：橋疊／擠／交叉、河堤海堤自我交叉）；城市報表的「地塊臨路」會抓到斷掉的河堤。
