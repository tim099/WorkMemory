---
id: knowhow_hglobe-sea-skyrefl-wakefbo-20261206
topic: blocksail-hgrid
title: 海面 Seascape＋星空反射抗閃爍（uRefl）＋船尾 FBO 波動／世界鎖定（uWkOff）／雙翼長航跡（ARMS）
type: knowhow
status: active
created_at: 2026-12-06
created_by: unknown
links: []
related_docs: []
---

今天在 hglobe.html、world/hsea.js、world/hwake.js 與 docs/HGRID.md 完成近遠景海面與尾流系統升級（已合進 Blocksail 本地 main，詳細設計見 docs/HGRID.md §20、§22.4）：

1. **海面外觀與時鐘對齊**：
   - world/hsea.js＋hglobe.html：近景換成 Seascape 尖脊浪紋（5 層 FBM＋法線合成，移除規律圓點高光與平頂光帶斷層），實作方案 1 實體大長浪頂點合流＋Parallax，並將海面時鐘統一收束至 `BSW.VIS_MAX=2`。
2. **夜間銀河＋真實星表反射（CubeMap＋抗閃爍）**：
   - 使用地面著色器第 1 號取樣器（15/16）單次 GPU 合烘 J2000 星空與銀河 CubeMap。
   - 修正水面閃爍雜訊（方案 1）：烘培源開啟 `uRefl=1`（依 MIP 層降對比、拉大 `smoothstep` 半徑並疊加半球星光均值），取樣時依波面粗糙度線性混合至 MIP 5 軟反射並於斜視時抑衰微擾星閃。
3. **船尾動態浮沫貼圖＋2D 阻尼波動方程＋世界鎖定＋雙翼長航跡**：
   - world/hwake.js 維護隨船整數格對齊捲動、隨洋流無損漂移的 `512² RGBA16F` Ping-Pong FBO（不支援半浮點時退化 RGBA8 有號編碼），佔用海面 FS 第 8 號取樣器（**目前 16/16 取樣器已全滿，之後海面欲新增貼圖必須先併槽或騰出**）。
   - `R` 存表層白沫（半衰 τ=48 s）、`G` 存水下翡翠氣泡（τ=65 s）、`B/A` 以 25 Hz 固定子步（每幀上限 3 步＋海綿邊界）解 9 點各向同性阻尼波動方程；涵蓋範圍 `640 m × 640 m`（`1.25 m/texel`），並發射兩舷外擴淡出源 `ARMS` 拖出 V 字雙軌。
   - **世界鎖定坑**：FBO 中心按整數格捲動時，`uWkO` 與texel會同時跳一格，導致 shader `fP` 程序蕾絲花紋跟著船抖跳；解法為在 `hwake.js` 累計滾動位移 `fboNoiseX/Y`（洋流/400 m 換錨不改、傳送才歸零）經 `uWkOff` 傳入 `FS`，並將法線 `gw` warp 權重由 `1.6` 降至 `0.22`。對照開關：`?wakefbo=0`。
4. **已知限制**：hglobe.html 網址參數／行尾註解若同處一行會靜默失效；`TEXTURE8` 與 CubeMap 上線後海面 FS 取樣器已滿 16/16。
