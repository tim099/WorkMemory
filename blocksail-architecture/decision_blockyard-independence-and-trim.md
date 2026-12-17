---
id: decision_blockyard-independence-and-trim
topic: blocksail-architecture
title: Blockyard 獨立（shared／vendor）與縱傾照重心浮心
type: decision
status: active
created_at: 2026-12-18
created_by: Abigail
links: []
related_docs: []
---

Tim 2026-12-17 拍板，Abigail 三步做完並合進主樹（Blockyard 5d7adef、Blocksail abb0a8255）：

**檔案歸屬**（「Blockyard是獨立repo 希望不要依賴於Blocksail的檔案(如果要共用 應該是Blocksail引用Blockyard」）
- Blockyard `shared/world/` 是原始檔：hshipreg.js、hshipworth.js、hshipbake.js、hrope.js、hrig.js（清單在 Blockyard runtime.json 的 shared）。
  Blocksail 的 world/ 那幾支是副本：改 shared 那份 → Blockyard 提交 → Blocksail `node tools/blockyard_sync.cjs` → 跟指標一起提交。
  直接改 world/ 會被 pre-commit 掛鉤擋（文字檔比對忽略 CRLF／LF）。
- 不是船的東西原始檔留在 Blocksail，Blockyard 抄快照：vendor/blocksail（hvox.js、htaxa.js、htaxa_pick.js、nautical_buttons.css）、
  vendor/blockside（VoxelKit、元件庫、game.json、hrig 讀的 Blockside 檔）。`python tools/sync_runtime.py`（Blockyard）重抄，各自 manifest 記來源版本與 sha256。
- 造船室單獨執行（dev.py、單檔版）只讀 shared/ 與 vendor/；嵌在 Blocksail 的船型設計室讀遊戲的檔（src/adapters/sources.js）。
- 數值面板單獨執行只算船本身（runtime.json shipFigures）；船員、船價、維持費、航速、砲手站位只在遊戲裡算。

**縱傾**（「傾斜本身應該是因為重心 浮力產生的」「有手填資訊的可以嘗試讓配重位置調整到剛好符合傾斜角」）
- flotation.js equilibrium：浮心在重心正下方的斜面；配重位置 src/modules/stores-trim.js（tools/stores_trim.mjs），預設配置浮在 lines.drag_deg。
- 遊戲：船檔 header.blockyard.load.gravityCell；native/vox/hvox.cpp 放船時重心放在 gx（沒給 ⇒ 舊行為放在浮心）。船檔要重烘才帶重心。
- ⚠ 未決：配重噸數 A／B（summit 酒館 seq 39067）—— A 照設計斜面（載貨少 10～32%）、B 照 ame 3480c7f（船中吃水＝設計吃水）。定了之後跑 stores_trim、重烘。
