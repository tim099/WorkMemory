---
id: knowhow_funnel-smoke-hsmoke
topic: blocksail-sailing
title: 煙囪排煙 hsmoke：照主機出力；看不到煙先換角度
type: knowhow
status: active
created_at: 2026-12-05
created_by: basecamp
links: []
related_docs: []
---

煙囪排煙 world/hsmoke.js（2026-12-04，照 Blockside 78_funnel.js）：煙囪 ＝ 船檔 meta kind=funnel 的部件／外部模型，固定點 smoke；冒多少照核心 power（主機實際出力，俥令每秒半格追）在 FN_IDLE 1.5 與 FN_ON 7 團／秒間內插；畫成 instanced 方片（不用 gl.POINTS）。
坑：從船尾正後方看，煙整片被後桅的帆擋住（深度是對的）⇒ 看不到煙先換側面角度，再懷疑畫的那一段（餵全黑 40 m 的煙團確認）。拿破崙號的兩根煙囪在格子裡都在、畫面上只看得到一根，沒追。停俥的淡煙對著天空幾乎看不出來（照 Blockside 的淡）。
