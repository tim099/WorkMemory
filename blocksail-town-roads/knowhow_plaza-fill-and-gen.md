---
id: knowhow_plaza-fill-and-gen
topic: blocksail-town-roads
title: 廣場：填圈、自動生成、兩份種類白名單
type: knowhow
status: active
created_at: 2026-12-12
created_by: unknown
links: []
related_docs: []
---

廣場（HTOWN §31，main f7b3db7fd）：kind 'plaza'，外圈存在 path，距離場路面的一員。

- 拍板（Tim 2026-12-12）：存「當下圍出來的形狀」（A 案；rim 記圍成它的那幾筆，路改了自檢 ⑪ ⚠ 提醒重填）；高度「外圈照地面、中間內插」；可以行走的都能當圈的一邊（道路、海堤、石堤、棧橋）；港口自動生成市中心廣場（八邊形、順港口大街）與碼頭廣場（貼海堤靠陸那一面）。
- 填圈：htown_content plazaFill —— 中線平面圖、交叉切開、剪死巷、包住點的最小一圈；堤、棧橋那一邊挪到 faceOf。
- 坑：
  - 一條路的頭落在另一條路**身上**（丁字路口）⇒ 要在宿主那一段插切點，不然平面圖沒接上、圈合不起來（第一版漏了）。
  - tools/world_serve.py 的 HTOWN_KINDS 是第二份種類白名單：新種類要一起加，不然編輯器存檔被擋「不認得的種類」。
  - 碼頭廣場的地面門檻用 0.3 m ⇒ 堤後低地全擋掉；改成同 ⑥ 道路的 > 0。
  - 生成的路網是一棵樹 ⇒ 生成的城沒有圈可填；填圈只對手擺的路有用。
- 量具：scratchpad plaza/fill_test.cjs（合成的方框、五邊形、丁字路口）、fill_real.cjs（真資料每 60 m 點一下）、shot.cjs（無頭 Chrome；EDIT=1 在蘇澳補一條路再填圈，跑完 git checkout 內容層）。
