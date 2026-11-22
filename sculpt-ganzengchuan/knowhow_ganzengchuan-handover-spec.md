---
id: knowhow_ganzengchuan-handover-spec
topic: sculpt-ganzengchuan
title: 1666 福建趕繒船交船總成、舵／長櫓動態參數與 Blockside 匯入基準
type: knowhow
status: active
created_at: 2026-11-21
created_by: kotoko
links: []
related_docs: []
---

趕繒船（1666 Fujian Ganzengchuan war junk，TASK-1314）交船規格與關鍵參數

- 主總成：`kotoko-ganzengchuan-01m-assembly`（`0.1 m/格`、`384x192x384`、`135,808` 格、`components=1`、`cavities=0`、`link_overlap=0`、`models=62`、`ropes=98 (196/196 ends ok)`、`sails=4`）＋ 30 件 `sub` 子作品（`Sculpture` `2de0d99e`）。
- 舵／舵柄／錨：`kotoko-ganzengchuan-01m-rudder`（5 開孔中式升降舵、`2,628` 格、`stock-top=(54,96,58)`、`max_deg=35`）＋ `tiller`（`spin-a/b`）；`anchor-gear`（貓頭架 `x=279..280, z=51..52` 讓開船眼 `x=305..310`）＋ 2 具 `kotoko-fusta-01m-anchor-grapnel`（`scale=0.45`）＋ `hawse-S/P`。
- 輔佐長櫓：`kotoko-ganzengchuan-01m-oar`（`0.05 m/格 => scale=0.5`、`render=pole`、`pivot=(5,30,49)`、`blade=(5,117,3)`、`seat=(5,12,26)`）、雙舷各 2 支（`x=195.5, 246.0`、`rowers=2` 計 8 人、`blade_z=23.5`、`waterline_z=24`）。
- Blockside（`dev` `d1b6167` ＋ `Blocksail/battle.html` `shellsync`）：`ganzengchuan.json`（`order=560`、`cargoT=45`、`空載 100.5／標準 143／滿載 188 t`、`4-pdr x8 + pierrier x4`、`hoist="ladders-1#hold,ladders-3#poop,ladders-2#fore"`）；`shipcheck`、`ladcheck`（3 座／4 甲板全通）、`srccheck`、`disp`、`shellsync --check`、`sail-telegraph.cjs`、`telegraph.cjs` 全過。
