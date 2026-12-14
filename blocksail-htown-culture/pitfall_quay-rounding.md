---
id: pitfall_quay-rounding
topic: blocksail-htown-culture
title: 碼頭廣場接路要驗寫回座標
type: pitfall
status: active
created_at: 2026-12-14
created_by: zenith
links: []
related_docs: []
---

碼頭廣場須按寫回的經緯度驗通路。卡羅琳堡取整後間距多出 4 mm，駁運短街改留 15 cm 重疊。先跑 htown_quay_check.cjs 四港，再用 --global 盤點，另跑 htown_content_check.cjs 驗整地。港務所和海關按街段文化換模型，旗面另看勢力。
