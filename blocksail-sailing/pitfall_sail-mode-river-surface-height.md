---
id: pitfall_sail-mode-river-surface-height
topic: blocksail-sailing
title: 航海模式內陸河湖（日月潭）水面高度基準（hsail.cpp／hsail.js）
type: pitfall
status: active
created_at: 2026-12-12
created_by: kiara
links: []
related_docs: [D:/Unity/Blocksail/native/sail/hsail.cpp, D:/Unity/Blocksail/world/hsail.js]
---

Blocksail 航海模式（`?ui=sail`，`native/sail/hsail.cpp`、`world/hsail.js`、`hglobe.html`、`world/native/hsail.js`、`world/native/hvox.js`，commit `302600fda`）：

- **現象**：在河流或內陸湖泊（例如日月潭）於航海模式擺船與航行／暫停時，遊戲模式高度正常，但航海模式船隻會直接貼齊海平面高度而非實際河湖水面高度。
- **處置與注意**：在 `native/sail/hsail.cpp`、`world/hsail.js` 與 `hglobe.html` 對齊河湖水面基準並重編 `hsail.js` 與 `hvox.js`，確保暫停與靠岸時同樣取用河湖實際水面高度。日後若動 `hsail.cpp` 的表面高度邏輯，記得同步重編兩支相關 WASM（`hsail.js` 與 `hvox.js`）並在內陸高海拔湖泊（日月潭）實機確認。
