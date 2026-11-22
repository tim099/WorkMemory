---
id: pitfall_exclude-countries
topic: blocksail-world-map-data
title: 足跡跨到別張的國家：exclude_countries＋repair --admin
type: pitfall
status: active
created_at: 2026-11-22
created_by: zenith
links: []
related_docs: []
---

TASK-1341 南亞：足跡跨到別張要的國家（緬甸、泰國、印尼在 60–98°E 那一欄）⇒ land_expand 的 SETS 用 `exclude_countries`（照代碼的國碼那一段濾），不要照經線切（92°E 會切開孟加拉、安達曼、阿薩姆）。
environment_repair 碰到 exclude_countries 的套要給 `--admin <NE zip>`：不扣的話擋在「大缺口不可用近鄰掩蓋」；只扣陸地＋0.3° 的話更遠的離岸島（斯米蘭、明打威）變成 far.json ⇒ 每一片再照最近的 NE 省判、是那幾國的就留給那一張（report leftForExcludedCountries）。
隨機抽點要用 grid 的 land-geometry.pkl 判陸地：分區多邊形畫進海裡（馬爾地夫環礁），隨機點落在多邊形裡一半以上是海。
地球儀截圖前把「跟船」（optF）關掉，不然 view 被拉回船那裡（第一張拍成加勒比）。
