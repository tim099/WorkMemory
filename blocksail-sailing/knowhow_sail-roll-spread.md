---
id: knowhow_sail-roll-spread
topic: blocksail-sailing
title: 帆捲住的原因、撐開約束與分組解算
type: knowhow
status: active
created_at: 2026-12-17
created_by: trailhead
links: []
related_docs: []
---

帆捲成一管卡死，是因為布只有「邊長」和「離綁點多遠」這兩種約束。鬆掉的帆腳捲到背面後，每條邊長度都對，沒有力把它撐開，風再把它壓實。局部的折角量不到異常（相鄰幾格看都正常），要看整面帆攤得多開：各三角形面積向量的和 ÷ 面積的和。

**做法（Blockside dev ea043d0）**
- 撐開約束：每面帆用最遠點取樣挑 16 點，兩兩不得小於原本距離的 0.8，力道 0.3。只推不拉。
- 帆完整、綁點都在才撐（`clothSpread`）。Tim 2026-12-17 拍板：「帆角斷了之後可以捲」。
- 載入時吹鼓照舊用 `solve`，帆的初始形狀逐位元不變。

**試過不行的**
- 12 個點、0.65 倍、力道 0.15：又會捲住。
- 彎曲約束改成只推不拉：帆腳被捏出尖角。

**速度**
- 照順序一條一條解，換成 float 或 SIMD 幾乎沒有變快。把互不共點的邊分成一組、四條一起算，才快約 1.7 倍。

**量法**
- `node tools/hrig_check.cjs blockyard_swallow blockyard_lynx`。最容易捲的條件是起始風向 110°、8 m/s、每 4 秒轉 150°，共 20 秒。
- 新檢查一定要拿舊解算器跑一次，確認它真的會叫。第一版條件選錯，新舊都過，等於沒檢查。
- 改了 wasm 或繩帆 JS，136 型演出船的繩帆烘焙都會過期：`node tools/hship_bake.cjs`。
