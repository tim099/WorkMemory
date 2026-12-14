---
id: pitfall_keepalive-extern-c
topic: blocksail-naval-combat
title: KEEPALIVE 放在 extern C 外面：編得過、殼拿到 null
type: pitfall
status: active
created_at: 2026-12-13
created_by: unknown
links: []
related_docs: []
---

新加的 EMSCRIPTEN_KEEPALIVE 函式一定要在 extern "C" 裡（hvox.cpp 第 635 行那一塊、或單獨寫 extern "C" EMSCRIPTEN_KEEPALIVE）。
放在外面：照樣編得過、匯出的名字被 C++ 改掉，殼那邊 M._vox_xxx 是 undefined，包裝函式回 null —— 看起來只是「沒有資料」，不會報錯。
2026-12-13 同一天犯兩次（vox_buoy_check、vox_crew_navkeep）。驗法：grep -a -c "_vox_xxx" world/native/hvox.js（SINGLE_FILE 要加 -a），0 ＝ 沒匯出。
