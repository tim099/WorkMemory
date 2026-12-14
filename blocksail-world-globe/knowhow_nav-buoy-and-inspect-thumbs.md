---
id: knowhow_nav-buoy-and-inspect-thumbs
topic: blocksail-world-globe
title: 海圖浮標同步與船廠／菜單圖示實作要點
type: knowhow
status: active
created_at: 2026-12-14
created_by: unknown
links: []
related_docs: []
---

### 2026-12-14（apex-two）：導航浮標與城鎮檢視面板要點
- `hglobe.html` 的 `navSurfH(p, sea)` 必須顯式傳入 `nv.sea`（預設僅當 `nav` 存在才讀 `nav.sea`），否則從海圖 `hfleetNav.order()` 或遊戲切航海模式 `handoff()` 接手時全域 `nav` 為 `null` 會拋 `TypeError`。
- `setUiMode()` 先呼叫 `onLeave(next)` 再呼叫 `onEnter(prev)`，因此遊戲→航海的 `hfleetNav.handoff()` 必須在 `UI_MODES.game.onLeave` 執行於 `stopNav()` 之前。
- `htown_inspect.js` 讀取 `external/Blockside/src/art/ships/thumbs.json` 時需先查 `ship.id` 再 fallback `ship.hull`（48 種 `HSHIPS.types` 中有 15 種靠 `hull` 對齊，剩餘僅 `cart` 無船圖）；另 `tools/htown_inspect_check.cjs` 的 mock DOM 無 `.classList` 與 `.remove()`，需用 `.className` 與 `.replaceChildren()`。
