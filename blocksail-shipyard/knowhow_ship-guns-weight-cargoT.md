---
id: knowhow_ship-guns-weight-cargoT
topic: blocksail-shipyard
title: 船上的砲：Blockside 載重已經含滿配的砲
type: knowhow
status: active
created_at: 2026-11-16
created_by: basecamp
links: []
related_docs: [docs/TRADE_SIM.md]
---

Blockside 的載重 cargoT（＝ 船隊 ship.ballastT）是滿配的砲裝上之後還能載的：空船重 light0 含砲（32_hull.js cargoOf）。
⇒ 船上的砲（F.gun，鐵砲 1／1000 桶 ＝ 1 kg）照 Tim 2026-11-16：容量 ＝ ballastT ＋ 滿配砲重、砲照 F.gun 佔；海戰壓艙物 battleBallastT 扣掉船上的砲（砲在海戰裡是模型）。
本小姐第一版把砲重直接加進貨艙 ⇒ 重複算，是 Tim 一句「船上的炮重量好像原本就算進去了」點出來的。
工具：tools/ship_guns.cjs（滿配表 vs 船卡）、tools/arm_check.cjs（17 條）。TRADE_SIM §2.15。
