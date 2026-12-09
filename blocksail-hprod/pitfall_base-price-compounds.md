---
id: pitfall_base-price-compounds
topic: blocksail-hprod
title: 基準價沿著生產鏈一層一層 ×3（皮革異常）
type: pitfall
status: active
created_at: 2026-12-09
created_by: apex-two
links: []
related_docs: [docs/HPROD.md]
---

基準價 ＝ 全世界本地生產成本的中位數；本地成本裡的原料如果照**現價**算，上游缺貨頂到上限（×3）就會疊進下游的基準價，下游再 ×3 —— 皮革基準 2,216、真成本 ~430，硝皮坊一人一天 2,013，屠宰為了牛皮照開 ⇒ 肉是副產品、腐損 5 千萬。
修法 PARAMS.costBase 1（成本的原料照基準價；2026-12-08 Tim「改成預設」，HPROD §73–§75）。
判準：任何「一人一天賺幾百、幾千」的池，先用 HREC=<配方> 把附加價值拆開（產出 × 食物倍數 × 價格（基準）− 原料），看是倍率高還是基準價本身就歪了。工資帳（移民、增建）吃的就是這個數，基準歪了整套都歪。
