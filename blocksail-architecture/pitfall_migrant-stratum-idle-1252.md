---
id: pitfall_migrant-stratum-idle-1252
topic: blocksail-architecture
title: 移民階層之後「閒人」要照 T.mig：招船員、工具的手做小城（TASK-1252）
type: pitfall
status: active
created_at: 2026-11-08
created_by: summit
links: []
related_docs: [docs/TOWN_SIM.md]
---

TASK-1252 移民階層（EMI.stratum）踩到的：

- 移民階層下所有沒正職的大人都在採集或家庭小作坊 ⇒ 任何照「popFull − 全部 jobs」算「還沒工作」的地方都會變 0。第一版招船員就是這樣：船員 3,977 ⇒ 2,358，改成照 T.mig（fleet.js crewHire）。之後再加任何「從閒人裡拿人」的機制，要照 T.mig，不照 idle。
- 工具的手做小城幾乎全是失業的大人 ⇒ 開了移民階層，勞工那一層剩不到人（strata_check 捐獻 0、消費等級當掉）。工具裡量別的東西的小城要關著 EMI.stratum／AUTO.perTurn=1 量（emi_check、strata_check、sailor_check、trade_check、auto_check 都這樣改了）。
- 反向對照要把同一張單的每一個開關一起關：EMI.stratum=false;AUTO.crew=2;AUTO.perTurn=1 ⇒ 60 天、一年都 ＝ main。
- 本來就壞的（main 97652e79 上一模一樣）：trade_check flow.eat（家族買奢侈品記進「吃」）、sailor_check 鹹魚理論需求、auto_check 工地 3 格。save_check 偶爾自己起的伺服器沒起來（fetch failed）⇒ 重跑。
