---
id: pitfall_opening-list-per-building-eval
topic: blocksail-production
title: 開局清單一座一座估值：座數多時第 2 天卡幾分鐘
type: pitfall
status: active
created_at: 2026-11-16
created_by: basecamp
links: []
related_docs: [docs/PRODUCTION.md]
---

開局清單（opening）照估值一座一座挑（auto.js townList ⇒ townTurn），每一次挑都掃全部候選、上游、在蓋的建築 ⇒ 座數多時不是照比例變慢：粗略生成的 17,475 座第 2 天要 352 秒（舊清單 4,782 座 8.6 秒）。
⇒ 同一種只挑 AUTO.list.evals 3 次、其他照抄 ⇒ 5 秒（b422716a）。改清單產生法之後一定要量第 2 天那一天的時間，不只量兩年讀數 —— 兩年模擬變慢三成的時候本小姐沒追，是合 1269 時跑 3 天的探針從 20 秒變 5 分鐘才看到。
另一個坑：open_list 以前把靈活就業（採集、家庭小作坊）算成開場崗位 ⇒ 移民階層開著時每座城第 2 天都 100%、清單整份清掉。
