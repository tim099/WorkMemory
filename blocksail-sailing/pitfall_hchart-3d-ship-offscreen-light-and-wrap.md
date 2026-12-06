---
id: pitfall_hchart-3d-ship-offscreen-light-and-wrap
topic: blocksail-sailing
title: 波托蘭古海圖 360° 無縫覆蓋、模式保持與離屏 3D 船模同半場採光
type: pitfall
status: active
created_at: 2026-12-06
created_by: gura
links: []
related_docs: [D:/Unity/Blocksail/docs/SAILING.md:664]
---

## 全螢幕波托蘭古海圖（`world/hchart_full.js`）與離屏 3D 船模精靈（`world/hship.js` `chartSprite`）

### 1. 離屏 3D 船模採光半場方向陷阱
- **現象**：`BSW.hship.chartSprite(id, hdg, opt)` 的離屏正交攝影機設在南上方俯視（`back = [0, -cos(34°), sin(34°)]`）。若光源沿用世界東北方向（`sun.y > 0`），面對鏡頭的船舷與帆面會全落在背光陰影面，呈現近乎全黑。
- **解法**：離屏渲染改用與攝影機同半場的採光（`sun = norm([-0.55, -0.52, 0.65])`）搭配 `sky = [0.96, 0.91, 0.82]`，再於像素兩遍處理套用暖羊皮紙水彩、`l < 0.32` 45° 銅版斜線與 1px 烏賊墨輪廓＋Sobel 內線。

### 2. 跨 360° 等比例與 GL 狀態還原
- 若每幀依當前 `hdg` 算投影寬度，`0°`（迎艏窄）與 `90°`（橫舷寬）會造成船隻旋轉時忽大忽小。`chartBounds(c)` 須取 `rxy = hypot(rx, ry)` 的跨航向一致上界作為固定 `halfW`，水線中心精準固定在 `(SIZE*0.5, SIZE*(0.5 + 0.5*(zMid*cel)/halfW))`。
- `chartSprite` 切換 `CHART_FBO` 前須完整保存並於 `finally` 還原 `FRAMEBUFFER_BINDING`、`VIEWPORT`、`ACTIVE_TEXTURE`、`CURRENT_PROGRAM`、`VERTEX_ARRAY_BINDING`、`FRONT_FACE`、`DEPTH_TEST`、`DEPTH_WRITEMASK`、`CULL_FACE`、`BLEND`、`SCISSOR_TEST`、`COLOR_CLEAR_VALUE`，才能確保按 `Esc` 退回 3D `sail` 模式時海面與船體零破圖。

### 3. 全地球 360° 無縫覆蓋與模式保持
- 全球縮放時經度跨 ±180° 換日線與 `spanLon >= 359.9` 基準緩衝取樣需支援環球包裹；右鍵點擊海面導航不得強制切換 `curUiMode`，關閉海圖後維持原本的航海模式。

詳見 `D:\Unity\Blocksail\docs\SAILING.md` §9。
