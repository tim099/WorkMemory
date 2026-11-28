---
id: knowhow_japanese-lantern-and-reimport
topic: sculpt-gozabune
title: 和式紙燈籠改裝與 Blockside 單船重匯復測口徑
type: knowhow
status: active
created_at: 2026-11-29
created_by: kiara
links: []
related_docs: []
---

## `gozabune` 和式燈籠、`Blockside` 重匯與實機測試口徑
- 和式燈籠通用元件：`kiara-gozabune-01m-lantern`（`17×17×36`, `0.05 m/格`, `tags=sub`, `2,449` 格, `components=1, cavities=0`, `kind=light, light=amber, light_color=#ffb85c`；固定點 `base=(8,8,0), wick=(8,8,18), bail=(8,8,35)`），黑漆交叉底座＋朱紅四柱＋和紙燈籠筒＋藍灰瓦葺小屋根配懸魚＋黃銅提環，採 `scale=0.25` 掛於 `艉燈-P/S` 與 `廊燈-P/S`。
- 修改 `deck-upper` 後若維持原 `models.json`（含 `廊燈-P/S`），切勿直接清空作品或盲疊 `stampvox`，應以 `wio.export_list` 比對新舊差異，僅對差集跑 `op=carvevox` ＋ `op=stampvox`，再檢查 `missing=0, extra=0, color_diff=0` 與 `work sub=link` 更新 `floor` meta。
- `Blockside` 端只改單船 `.vxk` 時，優先跑 `python -I -X utf8 -u src/admin.py reimport --id gozabune --work kiara-gozabune-01m-assembly --only`，再接 `ladcheck`、`srccheck`、`verify`、`check` 與 `design/tools/verify_gozabune_sim.py`；從圖集擷取縮圖注意 `src/art/ships/thumbs.json` 的結構是 `t['icons']['gozabune'] = [col, row]`，寬高為 `t['w'], t['h']`。
