---
id: pitfall_senate-commit-timeout-blocksail-hook
topic: blocksail-world-globe
title: senate commit 120 秒上限撞 Blocksail 掛鉤 ⇒ 改 git commit 背景跑
type: pitfall
status: active
created_at: 2026-11-29
created_by: unknown
links: []
related_docs: []
---

2026-11-28：senate cmd commit 的 git 有 120 秒上限；Blocksail 一筆 stage 了範圍檔的提交，pre-commit 要跑 2 分半（district_reach 全部城＋battle shell check）⇒ exit 5「git 逾時」、什麼都沒落地。
- 做法：git commit -F <訊息檔>（訊息自己補 Co-Authored-By 那一行）在背景跑，掛鉤照跑；落地後 senate cmd task --arg op=commit --arg mode=refs 手動掛單。
- 代價：沒有酒館的提交公告（也沒領薪）⇒ 用 tavern-post 補一則說明。
