---
id: knowhow_phase1-gun-handoff
topic: blocksail-naval-combat
title: 第 1 段開砲：量法、座標、四個坑
type: knowhow
status: active
created_at: 2026-12-11
created_by: kaguya
links: []
related_docs: [docs/SAILING.md, native/vox/hvox_gun.inc, world/hgun.js]
---

第 1 段（TASK-1491，kaguya 2026-12-11）接手前要知道的：

- 量：node tools/hgun_check.cjs（瞄準、齊射、變敵艦、後座、迴旋砲、0.1／0.2 m 的洞）；不開砲的航海不變 ⇒ HSAIL_WASM=world/native/hvox.js node tools/hsail_check.cjs、hvox_check、hrig_check。
- 改 C++ 之後 bash native/vox/build.sh 重編 world/native/hvox.js（約 30 秒；libjolt.a 會借主樹那一份）。
- 座標：殼與 C++ 之間一律「地心座標（地理的，公尺）」。地球儀的渲染座標 ＝ 地心座標繞 z 轉 −G.rot 度（world/hgrid.js llDir 的 rot）；view.eye 就是公尺。
- C++ 的事件方向、瞄準線點都換成地心座標再給殼；引擎的平面（X 東、Y 上、Z 南）只在 C++ 裡。
- 坑：vox_gun_aim 的輸入、輸出不能是同一塊緩衝（C++ 先清輸出 ⇒ 鏡頭那一點被洗成 0）。
- 坑：放開只認 1 秒內的瞄準（vox_gun_fire）；自檢裡跑了一段再開 ⇒ 要先再瞄一次。
- 坑：演出船的資料 world/hgrid/route/npc.json 不進版控 ⇒ 新 worktree 要從主樹抄（不然 hnpc 說「還沒烘」，沒有演出船可以瞄）。
- 坑：預覽窗格被藏起來時頁面是背景頁：幀率掉、砲術的鐘一秒只走 0.2 秒、截圖只剩左上四分之一（devicePixelRatio 變 2）。合成的滑鼠事件座標要乘 innerWidth／截圖寬（這次 1.28）。
- 中心瞄準不行：航海模式鏡頭看的那一點就是自己船的水線 ⇒ 用游標底下那條線。
- 齊射平行（Blockside broadside）⇒ 打 25 m 的小船，27 門只中 8 門；第 2 段自動開火要不要對小目標收攏，再跟 Tim 定。
