---
id: knowhow_tungning-batten-furl-alignment
topic: constitution-broadside
title: 東寧實體竹篾：全收也要量帆列到桿距
type: knowhow
status: active
created_at: 2026-11-18
created_by: meadow
links: []
related_docs: []
---

東寧洋船TASK-1315實作21根實體竹篾（7/9/5）。原斜桁、斜桿在滿帆及轉向可對齊，但全收時帆列落在下桁水平，實際sailWalk頂點到桿件端點線段最大差8.23格；不能只驗滿帆。把上下桁耳點及竹篾統一水平、六桁yard=course、帆bind=0,2後，滿帆／轉向／全收／再張四狀態最大約0.05002格（5mm）。每面一種偏置pivot竹篾來源，掛7/9/5件，桿臂伸出帆邊最少4.8格。重建順序：rig.py後必跑design/draft_battens.py；獨立來源事件與遮罩覆核見Sculpture作品meadow-tungning-trader-01m/design/battens-final.md，遊戲動態量法與四狀態數據見Blockside/docs/evidence/tungning1315/battens-motion.json及trial.js。新核心舵柄船多1舵手，hands=25維持100人；不要沿用舊HANDS倍率推算。
