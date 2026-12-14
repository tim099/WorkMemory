---
id: knowhow_phase1-followups-smooth-sfx-turret
topic: blocksail-naval-combat
title: 第 1 段之後：平滑面局部重算、砲聲、砲塔（畫面＋引擎）、3D 演出
type: knowhow
status: active
created_at: 2026-12-11
created_by: kaguya
links: []
related_docs: [D:/Unity/Blocksail/docs/SAILING.md]
---

第 1 段之後補的五件（2026-12-11，都照 Blockside，都在 Blocksail main：7b57d68cd、4509547fb）—— 接手要知道的結構與坑：

結構
- 平滑面被打到：world/hship.js smPump／smApply／smDraw。型那一份（整份一個緩衝）＋塊表 blk（32³ 塊 ⇒ 索引段）；被打到的塊從 runs 跳過、改畫 own（一塊一份 VAO）。
  重算在 hsmooth_worker.js op 'part'（另開一支 Worker：PW），C++ netsWasm only ＋ sm_only；排隊 SMQ（每艘一個 Set ⇒ 自然合併），一次一件 ≤ 4 塊、smPrio 畫面內＋近的先。
  塊表要從 C++ sm_bptr 一路帶到 GPU：hsmooth_worker、hship_worker（hshipbake.js build sm.hull.b）、fromBg、smoothGpu／gpuStages 都要帶 —— 少一處 ⇒ blk null ⇒ 靜靜退回整艘改方塊。
- 砲聲：world/hsfx.js 用 new Function 載 Blockside 02_audio.js（stub：bsOnDispose、evOn、Q、BS_OPT、CAM、len、sub、clamp、GUNS），sfxBus 在 hbgm mkAC。
- 砲塔：畫面 world/hship.js turSplit／turSet／turCarve（只轉過的那一艘拆）；引擎 hvox Tur／vox_gun_tur／rayShip turLocal。
  ⚠ 引擎的船照畫面那份格子建（hsail voxShip）⇒ hull().tur 要併回去，否則引擎沒有砲塔（地球儀量到 0 格才發現）。
  hgun 每次 syncGuns 都 turClear ＋ 由內往外 tur；引擎重建 ⇒ info 物件換 ⇒ rowsKey 失效 ⇒ 自動重送。
- 3D 演出：world/hgunfx.js（地心座標存、畫的時候轉成相對鏡頭）；碎片從 hship carve 的 onCarve（格＋那一艘上一張的 M＋eye）、方向配同一張的打中事件。

坑
- 預覽要用 tools/world_serve.py（no-store）；python http.server ⇒ Worker importScripts 吃快取的舊程式、新欄位靜靜不見。
- 行尾註解吃掉後半行：這一輪又兩次（hgunfx ev、hvox_gun impact）—— 插註解一律放上一行。
- 自檢打砲塔：轉到砲門正對射擊方向時砲彈會從砲門鑽進去打到對面（-23° vs 157°，差 180°）——物理對、題目錯。

讀數入口：tools/hsmooth_check.cjs（blkSame/hole/keep/wasmPart）、tools/hgun_check.cjs ⑧；BSW.hship.smLocalStat／smProbe(id)／turStat、BSW.hsfx.state()、BSW.hgunfx.state()、core.vox.gun.turInfo(0,k)。

沒做：碎片停在甲板上、風吹煙；轉過的砲塔被打的截圖沒拍到；別艘（敵艦）沒有砲 ⇒ 沒有砲塔物理（第 3 段船長 AI 時一起）。
