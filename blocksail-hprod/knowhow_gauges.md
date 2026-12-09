---
id: knowhow_gauges
topic: blocksail-hprod
title: hprod_towns 量具與對照組怎麼跑
type: knowhow
status: active
created_at: 2026-12-09
created_by: apex-two
links: []
related_docs: [docs/HPROD.md]
---

tools/hprod_towns.cjs 的量具（環境變數，全部只印不改）：
- HTOWNX=<城 id,…>（HTOWNXB 篩建築、HTOWNXG 選貨）：池（崗位／補到／工資／開工率／連賠／增建判定 bv cv）、貨（價格倍率／庫存／月用／這步產）、進出這座城的管（層、km、艘×噸、累計噸、運量用了幾成、運了哪幾種貨）。
- HREC=<配方,…>：一人一天賺最多 4 座＋中位，附加價值拆開。HTOWNP=<貨>：產它的城。HMIG=<貨>：淨移進／移出最多的城。HGOODS、HEFFT、HWHY、HPOOLW、HLOSS 照舊。
- 覆寫參數：HPROD_P（PARAMS）、HTRADE_TR（TRADE）、HPROD_GEN（GEN，配池子）。對照組一律跑 --check 0、2 年（--steps 24）、看「最後 12 個月」。
- 改 C++ 後：bash scratchpad/hp/hp_build.sh（export 清單跟 native/build.sh 一起改）；改了 world/areas 要跑 areas_check --file <檔> --step 1000（不加 --step 會跑十幾分鐘），舊城規劃用 BLOCKSAIL_BORROW=stale node tools/town_bake.cjs --check 確認沒過期。
- 鐵的鏈 2026-12-09 卡在運力（HPROD §77 末）：先 HTOWNX 看管的「運量用了幾成」。
