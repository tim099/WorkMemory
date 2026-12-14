---
id: knowhow_npc-rig-loop-real-cloth
topic: blocksail-sailing
title: 演出船帆繩循環用玩家船同一套布錄（hrigloop）
type: knowhow
status: active
created_at: 2026-12-10
created_by: zenith
links: []
related_docs: []
---

演出船（NPC）的帆繩循環：⛔ 不要自己寫布（第一版 5e38ac7f1 照烘焙的四角雙線性帆面＋自寫格子布 ⇒ Tim「帆晃得太含蓄 以及感覺跟真實的繩帆效果差距有點大」）。
現行（c48c8928a）：world/hrigloop.js 在 tools/hship_bake.cjs 裡用玩家船同一支 world/hrig.js（node 載；Blockside 帆形＋rig_cloth.wasm）錄一圈：
- 帆桁不追風（烘的時候 B.braceYards 換成空的；演出船的帆桁模型固定）、B.GUST 歸零改由自己傳週期陣風（1／3／8 倍頻）。
- 週期 14π／5.5 ≈ 8 s：Blockside FLUTTER 的相位是 SIMT×5.5 ⇒ 一圈剛好 7 個漣漪，接縫才對得上。
- 真的布不收斂（首尾差 1～2 m）⇒ 不等收斂：暖機 2 圈、連錄兩圈、最後 1.5 s 交叉淡化接回開頭。
- 一般的繩帆桁不轉就不動；會動的只有 R.sheets（帆腳索）⇒ 只存它（ropes[].j 對 rig.ropes 第幾條，從靜止的繩拿掉）。
- 法線不存，載入時照 tris 算（檔案省一半）。loop.fp 自己的指紋、不進船的指紋（背景烘的 hship_worker 那一路才不會整批對不上）。
量法：world_serve 預覽、?set_npcRange=250,2500,3000＋擺在航線頂點上（BSW.hnpc.routes() 找最近的點）⇒ 船生在 250 m 內；BSW.hship.stat.loopSails、loopStat().baked；幅度用 BSW.hship.loopK 放大看。
