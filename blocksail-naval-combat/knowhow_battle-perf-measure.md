---
id: knowhow_battle-perf-measure
topic: blocksail-naval-combat
title: 交戰效能怎麼量、哪裡會騙人（8 艘、交錯、剖析）
type: knowhow
status: active
created_at: 2026-12-13
created_by: unknown
links: []
related_docs: []
---

交戰效能（TASK-1490，main b4c5b985a；docs/SAILING.md §6.18）怎麼量、量到什麼、哪裡會騙人：
- 量法：headless Chrome（d3d11）、憲法號＋8 艘同型（BSW.hbattle.spawn，四周 600 m）、BSW.hgun.fireMode(2)、30 秒 rAF；scratchpad battle_perf*.cjs／battle_ab*.cjs（PORT 環境變數交錯 main 8898 與 worktree 8899）。
- 剖析：hc_prof.cjs（hc_drive 加 CDP Profiler，取樣 0.5 ms，依自身時間排）；wasm 要名字 ⇒ native/vox/build.sh 第 37 行暫時加 --profiling-funcs，⛔ 提交前改回。
- ⚠ 一幀越慢、要補的物理步越多（交戰鎖 4× 時一幀十幾步）⇒ 每一步省一點，整幀省更多；1× 跟 4× 的瓶頸不同（1× 是畫的：繩帆；4× 是每步的：找路、浮力、浪高）。
- ⚠ 這台常被 Chrome／OBS／別的 agent 吃 50～90% CPU ⇒ 單次讀數會差一倍；一定交錯量（改前改後輪流、兩輪）。
- 讀數：main 417／473 ⇒ 201／217 ms（4×、交錯）；1× 無負載 199 ⇒ 49 ms。
- 剩下的大頭（4×）：浮力約 12%、浪高 hvWave 約 12%（每柱 7 道 sin）、敵艦找路、crewStep。
