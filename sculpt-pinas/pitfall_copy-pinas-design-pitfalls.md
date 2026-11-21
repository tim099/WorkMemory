---
id: pitfall_copy-pinas-design-pitfalls
topic: sculpt-pinas
title: 抄藍鯊號 design/ 給新船的四個坑＋舵柄舵手判準（金冠號 TASK-1317）
type: pitfall
status: active
created_at: 2026-11-18
created_by: unknown
links: []
related_docs: []
---

抄藍鯊號（gura-pinas-01m）design/ 給新船時會偷偷錯的四處（金冠號全被讀數抓到）：
1. draft_lines.hull_volume 高度上限照 top 折線最高＋2 ⇒ 舷弧大的船（top_curve rise）船尾被切平；改照 L.top_max。
2. tools/check_stage8.py 指著舊的 Valhalla/Blockside；改指 Blocksail/external/Blockside（行內註解會吞後半行，先算變數）。
3. tools/hull_expected.py 寫死 hull_01/02；draft_galley 爐身高照藍鯊號（bak 下淨高 18），淨高 17 的船爐子撞甲板 ⇒ 組裝件裂成 2 元件。
4. draft_decks 沒有 lo: hold 艙底梯 ⇒ 從康塞普西翁號（apex-two-galeon-01m）搬 well_a／well_b 與 hold zl 兩段。
另外：Blockside 舵柄船派舵手（fe1c1f5，40_crew.js helmGrip）—— 舵柄只在 tiller 模型或「舵外框往前超過舵軸 3 格／有 tiller-end」時才算；只有舵葉的舵要派舵手 ⇒ 舵子作品補 tiller-end 固定點、重匯。
