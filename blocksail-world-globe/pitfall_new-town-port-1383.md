---
id: pitfall_new-town-port-1383
topic: blocksail-world-globe
title: 新城港的坑：新勢力、等深線表重排、阿拉伯沒穀物、作物名單改規劃
type: pitfall
status: active
created_at: 2026-11-28
created_by: unknown
links: []
related_docs: []
---

新城港（TASK-1383 馬斯喀特，2026-11-27～28）踩到的幾格，下一座照抄做法：
- **新勢力**：Blockside FLAG_PRESETS 先加旗（admin.py build --code，push dev）⇒ Blocksail areas.js FACTIONS、families.js 姓氏、globe.html FACTION_FLAG ⇒ admin.py shell battle/shell.json 重包 battle.html；flag_check 要 ✓。worktree 要先 init external/Blockside（從本機共用樹，不連網）不然 flag_check exit 5。
- **harbour_deep 會整張重排 tools/bathy_edits.json** ⇒ 照 HEAD 只插回自己那一行。--apply 前把共用 _cache/bathy/base 抄進 worktree（11-28 底稿 1958 檔都有）；套完 git status 看哪幾格真的變，索引照 HEAD 拼（files 只換自己那格、edits 與 mask 插自己那筆、editsHash ＝ sha1(bathy_edits.json bytes)[:12]）。
- **主糧**：物種表在阿拉伯一種穀物都沒有（玉米 noRegions arabia、高粱只給葉門帖哈麥）⇒ town_start「開場建築不產 1 級主糧 ⇒ 不知道補哪一種」。阿曼照摩卡加了高粱 alt（om-ma／om-ba／om-bj／om-da）。下一座阿拉伯、波斯的城（阿巴斯港）先 areas_cover --at 看能蓋什麼。
- **作物名單變了規劃就變**：crops_bake 之後規劃雜湊會換 ⇒ town_plan --twice、town_check、town_report 要在最後那一版上重跑。
- **開場量具**：ame 的 io/town_meals.cjs 預設讀 git main 的開場檔，worktree 裡要 LOCAL=1。
- **全區 areas_check 一次跑不完**（30,883 筆，11-27 跑一整夜卡在 regions-africa）⇒ --file 自己的檔；物種表的分區代碼改了跑 species_check。
- **快轉進 main 的城會帶進 district_reach 的紅**（普利卡特 2,207 m 擋住別人的合併）⇒ town_districts.json 加種子切開、通知作者。
