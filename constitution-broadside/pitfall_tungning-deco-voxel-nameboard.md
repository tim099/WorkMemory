---
id: pitfall_tungning-deco-voxel-nameboard
topic: constitution-broadside
title: 東寧字牌共面與艏飾逐格破壞：看近景、驗裝飾開關
type: pitfall
status: active
created_at: 2026-11-18
created_by: meadow
links: []
related_docs: []
---

東寧船交船後近看，平面nameboard和彎曲stern-carving同在最小X28，造成字面Z-fighting。量實際mesh bbox後將atX28改26.5，面板背面27.5到艉雕28留下0.05m；不要只憑遠景驗收。艏眼、浪花與獅面原為deco模型，要求逐格破壞時改成普通voxel關聯，而不是只取消deco（取消後仍是一件血量模型）。原151格×2直接轉實體有浮空14/14/2/2小片，另有10格與吊錨架相交；補66格木底，既有10格只換色，形成新增358格、總176209格、checksum2221512735。原生__game.shot打一發long6，裝飾開關各reset後都損11格艏飾、餘347格，證實可局部破壞且不依附畫質。圖與fixture住Blocksail及核心docs/evidence/tungning1315/fittings；雕刻fittings_voxels.py須在gear.py後跑。
