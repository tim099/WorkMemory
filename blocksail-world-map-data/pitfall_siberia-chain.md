---
id: pitfall_siberia-chain
topic: blocksail-world-map-data
title: 中亞西伯利亞：dateline_side、reopen_keep_old、CROSS_OK、足跡跟國家對不上
type: pitfall
status: active
created_at: 2026-11-22
created_by: zenith
links: []
related_docs: []
---

TASK-1344 中亞與西伯利亞做下來的新欄位與坑：
- 地形分塊跟「這一張的國家」對不上（西伯利亞南緣在 asia-mongolia、asia-manchuria 裡）⇒ extra_footprints 給那一條＋把別國的省全部 exclude，只抽本張的國家。開工先拿 30 個有名的地方跑 areas_cover --at：讀不到分區的就是這種。
- 跨換日線的省（楚科奇、阿拉斯加、斐濟、吉里巴斯）：land_expand `dateline_side={'ru-chu': 'east'}` 只留那一側的環；regions_extract 會長出 180.09 ⇒ 有 dateline_side 的套經度夾回 ±180。
- reopen 的分組預設是「舊＋新」；`reopen_keep_old=True` 整組只留舊的（烏拉山東坡那幾省因此帶 europe，歐洲物種會長到葉卡捷琳堡 ⇒ 逐種扣）。
- 一國跨兩個大區（ru、kz）而 species.js 直接寫國碼 ⇒ species_check CROSS_OK（② 也認），西伯利亞那側逐種扣。
- environment_cover --cache-only 探針在高緯可能錯 1 個（法蘭士約瑟夫地岸內 650 m）：快取已寫，assert 擋在後面 ⇒ 看距離判斷，記在單上。
- 隱藏窗格截圖：canvas 寬高 0 ⇒ resize_window 1024x768＋dispatch resize；一次 javascript_tool 只拍一張（45 秒上限）。
- senate cmd commit exit 7（公告逾時）：tavern-query kind=tail 看到公告就別補發，task op=commit mode=refs 手動推單號。
