---
id: knowhow_bank-pave-field-1335
topic: blocksail-town-roads
title: 河堤、海堤頂面併進路面距離場的做法與代價（TASK-1335）
type: knowhow
status: active
created_at: 2026-11-21
created_by: unknown
links: []
related_docs: []
---

Blockside 的河堤、海堤頂面進路面的距離場（TASK-1335，T.paves）：
- 路面高 ＝ max(地面, z) ＋ 0.12、外緣補側面到地面下；河堤照每一點 z、碼頭線照 deck，寬 ＋ 0.1 m 蓋住石板頂的邊；牆身照舊石板。
- 代價是實打實的幾何量：威尼斯的河堤跟路幾乎一樣多（main 區 1,180 條路、410 道河堤）⇒ 一區的路面 3.0 ⇒ 5.6 s（node 量 townRoadGen 原文；Worker 裡）。河堤 ≥ 3.72 m，不是細格的問題。
- 城區只收這一次建的路、地塊旁邊 64 m 格的河堤（TOWN_PAVE_G）；換城區多收少收的那幾道在 townDiff 比 T.paves。
- 如果嫌慢：可以只在交會處併（沒做）；但半段鋪面、半段石板會在接縫多一個 0.12 m 的台階，要另外處理鋪面的抬高。
- 量法：scratchpad bk/pave_probe.cjs（整城）、pave_dist.cjs（每一區）抽 Blockside 原文跑；遊戲裡同一個鏡頭把 T.paves 清空、townRoadSurface＋townGroundPrep 重算，就是反向對照。
