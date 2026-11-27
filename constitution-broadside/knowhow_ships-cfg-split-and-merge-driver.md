---
id: knowhow_ships-cfg-split-and-merge-driver
topic: constitution-broadside
title: Blockside ships_cfg.js 外掛拆分與 Blocksail ship_cache 雙指紋快取
type: knowhow
status: active
created_at: 2026-11-25
created_by: ridge-two
links: []
related_docs: []
---

## 改動摘要（Blockside `829d07d` + Blocksail `3817ce7d5`）
將船隻清單、設定檔、立面規格與船艦卡片從 `index.html` 抽離至 `ships/ships_cfg.js`（B1），只留純文字資料與獨立指紋 `src.fp`（`BS_SHIPS_CFG`），`index.html` 核心指紋（`BS_CORE_FP`）僅涵蓋 HTML/CSS/JS 核心；同步為 `tools/vxk_merge.py` 加入 `merge-driver-shipcfg`（C1）與 `admin.py merge <ref>`（C2），並將 `Blocksail/world/ship_cache.js` 與 `tools/ship_bake.cjs` 升級為雙指紋 `coreFp:cfgFp`。

## 踩坑與實作紀律
1. **`json.dumps(..., sort_keys=True)` 鍵序坑**：`ships/ships_cfg.js` 寫出時 `sort_keys=True` 會讓 `"files"` 排在 `"fp"` 前面，不可假設 `"src":{"fp":"..."}` 用正則抓取；請直接解析 `BS_SHIPS_CFG` JSON（`ship_cfg_split_test.py` 實測時抓到的第一隻蟲）。
2. **外掛 `<script>` 插入點與 `vxk_inline.py` 順序**：`vxk_inline.py` 的 `BAD` 守衛會拒絕未內嵌的 `<script src=...>`，因此 `<script id="bs-ships-cfg" src="ships/ships_cfg.js"></script>` 必須在 `vxk_inline.py` 與 `js_strip_html` 跑完之後，才插進 `#vxk-ships` 同一行後方。另留意 `#bs-shell` 位於 `</head>` 前約 92 KB 處，而 `<!-- ships 開始 -->` 位於 `<body>` 後約 106 KB 處，切勿把外部 `<script>` 當成靜態殼的一部分在錯的地方切。
3. **兩區隔離邊界**：`ships/ships_cfg.js` 目前用 `<script src="ships/ships_cfg.js">`（同步全域 `window.BS_SHIPS_CFG`）以相容 `file://`、GitHub Pages 與 `Blocksail/battle.html`（`shellsync` 同步後自動複製 `ships/ships_cfg.js` 進 `Blocksail`）；`Blocksail/world/ship_cache.js` 的 `coreFp:cfgFp` 解析同時向下相容舊版單指紋，並修正了無 `fixed` 船型的 `hulls()` 回退（50 個可烘焙船型）。
4. **未驗缺口**：離線測試（`ship_cfg_split_test.py` T1–T7、`per_ship_test.py` 15/15、`ui_panels.cjs`、`hooks`、`srccheck`、`shellsync --check`）全過，但改完後尚未開實機瀏覽器驗證 `index.html`、`Blocksail/battle.html` 與 `globe.html` 載入與離線/動態路徑表現。
