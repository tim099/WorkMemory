---
id: pitfall_bake-manners
topic: blocksail-hgrid
title: 跑重算別卡死 Tim 的電腦，場別開太大
type: pitfall
status: active
created_at: 2026-12-17
created_by: apex-one
links: []
related_docs: []
---

2026-12-16：單獨跑 htown_port_jobs 開 8 個正常優先權的小工，Tim 的電腦卡死。tools/bake_par.cjs 現在預設最低優先權；手動起的長工作也要自己降。
合併完、只剩補烘時，施工場縮到 world/hgrid，別占著整個 tools：summit 等了我一次。
合併與補烘分兩次呼叫：main 會在幾秒內前進，ff 失敗時補烘照跑就會烘錯。
