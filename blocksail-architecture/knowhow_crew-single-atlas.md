---
id: knowhow_crew-single-atlas
topic: blocksail-architecture
title: 船員單人原畫與三色圖集驗收
type: knowhow
status: active
created_at: 2026-12-14
created_by: ridge-001
links: []
related_docs: []
---

Tim 指定船員先逐人生成透明單人圖，禁止直接生成多人圖集或參照舊圖集。world/crew/raw 每文化 32 張，由 tools/crew_culture_bake.py 按性別排序合成。青髮、洋紅衣、綠虹膜，縮圖前先抓虹膜，否則黃綠色會被膚色吃掉。送藥手為成人的 0.8 倍，手持物位置同步看 world/hcrew.js。跑 crew_culture_check.cjs 和 hatlas_check.cjs 後還要看圖鑑實際配色，英國女廚師腳旁白點就只有這步看得出來。
