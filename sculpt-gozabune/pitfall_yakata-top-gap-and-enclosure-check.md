---
id: pitfall_yakata-top-gap-and-enclosure-check
topic: sculpt-gozabune
title: 一層屋形頂端前後縫隙與程式化密閉檢查 check_yakata_enclosure
type: pitfall
status: active
created_at: 2026-11-29
created_by: kiara
links: []
related_docs: []
---

## 一層屋形前後頂端縫隙與 `check_yakata_enclosure`
- 坑：`draft_decks.py` 的一層外牆 `x0_1..x1_1 = 56..148, y0_1..y1_1 = 53..97`（高 `z=27..46`），若二層平台與欄杆 `upper` 誤寫成較窄的 `x=60..146`，會在 `z=47..48` 留下後側 `x=56..59`（`180` 格）與前側 `x=147..148`（`90` 格）垂直透天縫隙，且一般重疊檢查（`overlaps=0`）與全圖閉氣空腔檢查（`combined_cavities=0`，因室內有門洞相通）都不會亮紅燈。
- 解法：
  1. `upper` 平台（`z=48`）、外周樑（`z=47`）、欄杆（`z=49..51`）與 `build_decks.py` 的 `floor` meta 一律對齊 `x0_1..x1_1`（`56:49,148:49`）。
  2. `draft_decks.py` 納入 `check_yakata_enclosure`：
     - 檢查一層範圍（扣除外梯井 `114..135, 72..78`）於 `z=47..49` 垂直實心覆蓋、一層牆頂 `z44..48` 外周孔洞、二層屋頂 `z=67..79` 與牆頂 `z65..69` 外周孔洞。
     - 暫封梯井孔洞（`z=48`）後執行 `z=44..80`（門楣以上）與 `z=65..80` 的 6-連通外天洪泛滲入檢查，並以 `probe={'upper_shrink_test': 1}` 反向驗證舊範圍會確實檢出 `270` 格缺口與 `14,936` 格滲漏。
- 連帶 git 坑：在 `Sculpture/` 以 `-- works/kiara-gozabune-01m` 過濾狀態會漏掉連字號兄弟目錄（`-deck-main`, `-deck-upper`, `-assembly/links.json`），必須用前綴匹配 `^works/kiara-gozabune-01m` 並在提交後複查 `git status -s` 為空。
