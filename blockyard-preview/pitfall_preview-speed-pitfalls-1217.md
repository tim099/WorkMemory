---
id: pitfall_preview-speed-pitfalls-1217
topic: blockyard-preview
title: 選船背景與拉龍骨加速時的七個坑（dev 伺服器清單、worktree 遊戲檔、雜湊對拍、指標閘）
type: pitfall
status: active
created_at: 2026-12-18
created_by: gura
links: []
related_docs: [Architecture]
---

2026-12-17 造船室選船預覽搬背景、拉龍骨加速時踩過的坑（Blockyard 主樹 3e31777／e9d9cee 起）：

1. **開發伺服器啟動時才列可讀的檔**（tools/dev.py 的 public 清單）。新增 src 檔或資料夾後不重開就是 404；Worker 載不到時 onerror 只給一個沒有訊息的空事件，看不出是 404。先 `fetch(路徑)` 看狀態碼。
2. **Blocksail worktree 的遊戲檔是它開出來那一版**，造船室要配主樹的新 world/（summit 改載貨船價期間）。worktree 裡看到「數據量不出來 · window is not defined」就換 `--blocksail D:/Unity/Blocksail` 再試；跑 Blockyard 測試帶 `BLOCKSAIL_ROOT=D:/Unity/Blocksail`。
3. **畫面雜湊對拍**：分頁要在前景（背景分頁 devicePixelRatio 不同，雜湊全變）；兩邊用同樣的畫圖順序（同一個 preview 連畫瓦薩號全帆三次，前兩次跟第三次就不同，舊版也一樣，原因沒追）。用 `joint=0` 可以藏帆繩得到穩定畫面。
4. **量時間**：PerformanceObserver longtask 的時間戳會被 onchange 先跑的重建延後；要拆內部函式就暫插 performance.now()，量完還原（editor.js 用備份整檔還原、preview.js 逐行拿掉並 grep 確認）。
5. **煙霧測試別對藏起來的房間控制項送值**：station／roomGap 會把不合理的隔間寫進圖紙，之後每次 refresh 都驗證失敗，看起來像滑桿沒作用；重新載入頁面圖紙就回來。
6. **Blocksail 指標提交前的檢查要求主樹 Blockyard 乾淨**：別人有未提交的改動就擋（dirty checkout），撤回暫存、不碰別人的檔，等他們提交（12-17 是 Abigail 的指標順帶包進去）。
7. hull-mesh.js 的等價性靠 `node tests/check-hull-mesh.mjs`；改船殼的顏色、陰影、面規則兩邊一起改。
