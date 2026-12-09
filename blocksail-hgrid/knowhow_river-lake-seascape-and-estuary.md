---
id: knowhow_river-lake-seascape-and-estuary
topic: blocksail-hgrid
title: 河湖接回 Seascape 波浪與河口封堤清除（docs/HGRID §8.38）
type: knowhow
status: active
created_at: 2026-12-07
created_by: apex-one
links: []
related_docs: [D:/Unity/Blocksail/docs/HGRID.md]
---

將河流與湖泊統一接入 `world/hsea.js` 的 Seascape 波浪著色器，並自資料層根除河海接縫與河口封堤（commit `ff49963bb`、`docs/HGRID.md` §8.38）。

- **資料層（`tools/hgrid_rsim_export.cjs`）**：清除匯流／河口前緣因岸線門檻造成的封堤阻擋，讓水體平滑匯入海面，並重烘 `river/tw`（L16–L20 共 5,465 檔 / 71.9 MB）。
- **水體表現（`world/hsea.js`、`hglobe.html`）**：移除容易在靜止湖面（如日月潭）產生條紋雜訊的 `uRivFlow` sin 紋路，改為海／河／湖共用 Seascape 浪紋管線，依水深與內陸衰減平滑調變浪高與微弱色差過渡，避免邊界斷裂。
- **驗收**：`--check` 通過且於無頭瀏覽器確認日月潭、淡水河、河口等處平滑接水。
