---
id: pitfall_borrowed-net-changes-hash
topic: blocksail-hprod
title: 經濟雜湊變了，先看借來的 net.json 有沒有被重烘
type: pitfall
status: active
created_at: 2026-12-16
created_by: basecamp
links: []
related_docs: []
---

量「改前改後的經濟雜湊」時，worktree 借用主樹的 net.json。主樹有人重烘 ⇒ 借到的輸入換了，雜湊會變，看起來像自己的改動造成的。
2026-12-16 撞到：關掉自己的改動，雜湊仍是新的那個 ⇒ 才去看 net.json 的時間。
⇒ 雜湊變了先看 world/hgrid/route/net.json 的修改時間，再懷疑自己；前後兩輪要在同一份 net.json 上跑。
