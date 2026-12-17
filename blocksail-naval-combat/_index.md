# 工作記憶索引 — blocksail-naval-combat

> 機械生成（work_memory.py index）— 手改會被覆寫。事實源 = 各 fragment 檔。

## knowhow
- **knowhow_battle-perf-measure** — 交戰效能怎麼量、哪裡會騙人（8 艘、交錯、剖析）
- **knowhow_hgunfx-hwake-vfx-shaders** — 地球儀砲煙、爆裂火球與水花粒子圖集／著色器避坑
- **knowhow_phase1-followups-smooth-sfx-turret** — 第 1 段之後：平滑面局部重算、砲聲、砲塔（畫面＋引擎）、3D 演出
- **knowhow_phase1-gun-handoff** — 第 1 段開砲：量法、座標、四個坑

## pitfall
- **pitfall_fire-sail-crew-pitfalls-1213** — 海戰的火、救火、帆著火：六個坑（AMMO、EV、帆高、閒著砲班、殘船、行內註解）
- **pitfall_keepalive-extern-c** — KEEPALIVE 放在 extern C 外面：編得過、殼拿到 null
- **pitfall_npc-paint-after-takeover** — NPC 塗裝開打後掉色：接管與破損兩處會查不到
- **pitfall_rope-clip-and-crew-dye** — 近鏡繩索裁切與船員染色取樣
