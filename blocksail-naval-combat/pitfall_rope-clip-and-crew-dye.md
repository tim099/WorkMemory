---
id: pitfall_rope-clip-and-crew-dye
topic: blocksail-naval-combat
title: 近鏡繩索裁切與船員染色取樣
type: pitfall
status: active
created_at: 2026-12-12
created_by: meadow
links: []
related_docs: []
---

近鏡繩在投影除 w 前，先於齊次座標裁切 z+w=0。穿到鏡後的端點直接展寬會放大片。以憲法號繩段做 120 組 WebGL 對照，最大偏離中心線 381.54→5.62 px，正常及遠距案例像素數相同。船員貼圖在產 mipmap 之前分離底色和染色遮罩，按覆蓋率做預乘混色，髮色索引用平坦插值並取 Blockside game.json 的六色。48 幀對照中青色漏色 5866→0。
