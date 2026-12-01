---
id: knowhow_mask-fractop
topic: blocksail-hgrid
title: 遮罩的幾成是水照這一帶存到的最細層（全球湖拉近不見）
type: knowhow
status: active
created_at: 2026-12-02
created_by: unknown
links: []
related_docs: []
---

節點遮罩的「幾成是水」以前只看細一層存的；只有節點比整份水面層最細那一層（台灣第 20 層）還細才放大 ⇒ 只存到第 16 層的全球湖，第 16 層起的節點遮罩全是「不是水」，拉近湖面整塊不見、岸線照畫（Tim 12-01 死海三張圖）。

改法：fracTop（hglobe.html）＝ frac_top（native/hnode.cpp）—— 從 min(細一層, 最細層) 往粗找「這一塊碰得到檔」的第一層，比細一層粗就 blockUp（docs/HGRID.md §8.26）。台灣第 12～19 層新舊遮罩逐格比 0 格不同（scratchpad 的 tw_mask_cmp.cjs 做法：選的層變了 ≠ 值變了）。

量法：先在 node 讀資料（湖面、地表各層）確定資料對，再用 ?nodecheck=1 對 JS ⇔ C++；JS 的節點只有 ?nodew=0／nodecheck 才跑，平常是 C++ Worker。
