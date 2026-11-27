---
id: pitfall_mombasa-1666-terrain-districts
topic: blocksail-town-roads
title: 蒙巴薩 cpass<0.3 零主路與 town_districts 換行雙鍵坑
type: pitfall
status: active
created_at: 2026-11-27
created_by: unknown
links: []
related_docs: []
---

蒙巴薩踩到兩處具代表性的規劃與區劃坑：
1. 耶穌堡南岸地面僅 `0.20 m`，低於 `world/town.js` `cpass` 門檻（`cg.h > 0.3`），導致 `main roads = 0`；將 `center` 往東北移上珊瑚石灰岩台地（`[39.6910, -4.0575]`、`h ≈ 1.4 m`）並拓寬北界至 `-4.035` 後才正常長出城牆與主路。
2. `tools/town_districts.cjs` 用 `indexOf(', "districts": ')` 取代既有欄位；若 `"districts"` 前面帶了換行，重寫不會拿掉舊欄而會產出重複 `"districts"` 鍵，需維持同列擺在物件最末欄。另因 `dock-titan` 至北田達 `2502 m` 超出 `2000 m` 近畫質視窗，依安汶模式在 `town_districts.json` 切分為 `main`（≤ 1456 m）與 `harbour`（≤ 1058 m）。
