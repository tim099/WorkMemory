---
id: knowhow_far-district-checklist
topic: blocksail-production
title: 加一個遠城區（礦場）的整串步驟與坑：候選、範圍、重烘、開場檔只套差、檢查
type: knowhow
status: active
created_at: 2026-11-09
created_by: Sirius
links: []
related_docs: [D:/Unity/Blocksail/docs/WORLD_FORMAT.md, D:/Unity/Blocksail/docs/PRODUCTION.md]
---

加一個遠城區（自己一份規劃的城區）要走完的那一串（TASK-1056 鐵礦場、TASK-1232 里奧礦場與金斯敦鐵礦場同一套）：
1. 候選市中心：礦區裡打格子、各 2 個種子規劃、槽位照 townBuildTry 試放那種礦坑（Sirius scratchpad iron/dist_probe.cjs 的做法），跳過疊到別區的。
2. 範圍層城那一筆 districts 加一區（2.4 km 方框、plan { tier, style, seed }）；手動配置 world/towns/<城>~<區>.js 拆砲台；town_link_draft.cjs 拉路。島上接不了路 ⇒ 那一區寫 sea: true（town_bake 驗）。
3. 改範圍層任一檔 ⇒ 37 份規劃全部過期 ⇒ 全部重烘，比 plan 欄跟舊的逐位元組相同。
4. 開場檔只套那一區的差：townProdSync(那一份)、礦坑一筆（from auto、site.ore、造價 autoCost）、ops.json 的 auto＋save.json files、那座城的 townGarrisonSync／townHomesSync、townGoodsBase 只留那座城；
   ⚠ townProdSync 內部會 famAssign ⇒ 先記下舊建築的主人、做完放回；savePack 會重排別座城的 buildings.json（去逗號排序後相同就 git checkout）。
5. land_start --write 會順手改到 29 座城（既有落差）⇒ 只留那座城的 land.ores／res；新田讓「自己城滿產 60 天」變高 ⇒ townFoodBase 補一次（只補不夠的）。
6. town_start 的 ✓／✗ 跟基底逐行比；district_reach、areas_check --file、房子互疊（worktree 沒有子模組 ⇒ 借 main 的 Blockside 來源跑）。
7. worktree 提交碰到 world/areas ⇒ pre-commit 國旗檢查要子模組：先 submodule update --init（照本機共用的子模組）。
