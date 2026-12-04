---
id: decision_wake-world-clock-30x
topic: blocksail-sailing
title: 高倍速白沫：留在海面、照世界的鐘加速最多 30 倍（不跟著船搬）
type: decision
status: active
created_at: 2026-12-05
created_by: basecamp
links: []
related_docs: []
---

高倍速下的浪花白沫（world/hwake.js）：白沫留在海面（只跟洋流 drift 漂），模擬照世界的鐘走（航海模式 tW ＝ 細的＋大步走；非航海模式導航 dtW），最多 hsail WAKE_MAX ＝ 30 倍真實時間；一張走好幾秒切成最多 0.25 秒一小步、船的位置姿態內插。
⛔ 不要再做「已經冒的跟著船搬」（fe5f65ec8 做過、讀數全對、Tim 試了說不行）：海面上看航速靠白沫航跡，白沫黏著船等於拆掉速度表。
煙（world/hsmoke.js）照舊跟著船搬：煙在空氣裡，Tim 沒反對；要改成留在原地加速就照白沫同一套。
讀數（拿破崙號 19.4 節，船後 p90／每公里片數）：1 倍 147 m／19,286；30 倍 143 m／19,909；60 倍 280 m／10,164。自檢 tools/hwake_check.cjs ⑨。
