---
id: pitfall_voxelkit-double-load
topic: blocksail-sailing
title: VoxelKit 被多支模組各自載入 ⇒ 船資料攔截失效、換船失敗
type: pitfall
status: active
created_at: 2026-12-13
created_by: unknown
links: []
related_docs: []
---

換船失敗「ship-xxx.js 載進來了，裡面沒有船」的根因（修在 Blocksail main 7736e1074）：hship.js、hbuoy.js、htown_kit.js 各自「沒有 window.VoxelKit 就載 voxelkit.js」。兩支同時開始 ⇒ 執行兩次，第二次把 VoxelKit 換成新物件，hship 包在舊物件上的 VoxelKit.ship 攔截（CAP）就失效，之後每艘新船都抄不到。看開場時機，不一定重現。

- 修法：三支共用 BSW.vkScript（只載一次）；hship 每次載船檔前 hook() 對「現在的」VoxelKit 包一次，載完還空就重包再載一次。
- 重現法：頁面上再執行一次 voxelkit.js（?again），再 BSW.hship.navigationInfo('<沒載過的船>')。
- 以後新寫的模組要用 VoxelKit：走 BSW.vkScript，⛔ 不要自己再 script() 載一次。
- 選船失敗現在會跳 BSW.herr 錯誤回報彈窗（帶船型 id）。
