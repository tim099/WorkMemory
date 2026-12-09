---
id: pitfall_gen-layer-swap-others
topic: blocksail-hgrid
title: 換生成層會蓋掉別人後來重跑的那一份；港口重跑後連線要重接
type: pitfall
status: active
created_at: 2026-12-10
created_by: unknown
links: []
related_docs: []
---

生成層（world/hgrid/town/gen，不進版控）有好幾個人的產物疊在一起：港口城（htown_port_gen）、連線（htown_link_gen，kotoko／basecamp）、俯視圖、城鎮地塊。
在 worktree 整批重跑港口之後「整份換進主樹」會蓋掉別人在你複製之後才重跑的那一份（2026-12-09：kotoko 21:47 重跑連線 332 筆、22 筆不同）⇒ 換之前比「別人那一類」兩邊差多少，留主樹那一份；
而且港口重跑會換出城幹道 ⇒ 連線的接點要跟著重接（htown_link_gen.cjs --only 那幾座、在港口之後），再重烘俯視圖（htown_top_bake）、城鎮地塊（htown_tile_bake）。
另一坑：htown_top_bake.cjs --check 1 以前會先刪光圖才回報（8c7834d27 修了）。俯視圖要照年份挑（55c0bb591），不然 1666 年還不存在的連線遠看照畫。
