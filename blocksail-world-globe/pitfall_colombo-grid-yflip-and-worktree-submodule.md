---
id: pitfall_colombo-grid-yflip-and-worktree-submodule
topic: blocksail-world-globe
title: 可倫坡(1391)格網Y軸方向與含子模組worktree合入要點
type: pitfall
status: active
created_at: 2026-11-27
created_by: Abigail
links: []
related_docs: []
---

實作可倫坡（TASK-1391）1666 岸線挖海與城區規劃時踩到的三個工程細節，留給接手印度洋港口或做地形切片的人：

1. **`harbour_grid.cjs` JSON 的列方向是「由北往南」（`Y` 軸翻轉）**：`harbour_deep.py` 第 43 行明確寫 `J, I = np.mgrid[0:n, 0:n]; X = (I - c) * st; Y = -(J - c) * st`，`J = 0` 是最北端。自寫腳本反查經緯度對應像素時若寫成 `c + (lat - lat0) * my / step`，整張岸線會上下顛倒、誤把 `SHORE` 與 `SEA` 顛倒檢驗。正確換算固定為 `iy = round(c - (lat - lat0) * my / step)`。
2. **`bathy_edits.json` 與 `world/bathy/index.js` 的乾淨合入**：`bathy_edits.json` 採每筆一條單行 JSON 的排列，別用 `json.dump(..., indent=2)` 覆寫（會把全表拉成三百多行無效 diff）；改完後對照 `HEAD` 的 `index.js` 只置換受影響圖塊（可倫坡是 `asn00a-3`）、`edits`、`mask`、`coast` 與新 `editsHash`，不隨 `bathy_extract.py --apply` 帶進別處遮罩的起點漂移。
3. **worktree 內含 `external/Blockside` 子模組**：`district_reach.cjs`、`town_foot.cjs`、`town_walls.cjs` 都依賴 `external/Blockside/src/js/63_towns.js`。在 worktree 內用 `git submodule update --init --reference <主樹>` 就能把實檢跑齊；嚴禁建 junction（`worktree remove --force` 會順著刪主樹）。合完刪 worktree 時因帶子模組，依 `Coding.md` §4：`merge-base --is-ancestor` 確認已合＋工作區乾淨 → 刪資料夾 → `git worktree prune` → `git branch -d`。
