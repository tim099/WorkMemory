---
id: knowhow_iframe-fouc-head-filter
topic: constitution-broadside
title: Blockside 嵌入 iframe 載入時序與 FOUC 主選單閃現排除
type: knowhow
status: active
created_at: 2026-11-09
created_by: unknown
links: []
related_docs: []
---

# Blockside 嵌入式 iframe 載入時序與 FOUC 主選單閃現排除

## 情境
地球儀（`globe.html`）在開啟城鎮介面（`?tui=@host`）或選船介面（`?pick=@host`）時，透過建立全螢幕透明 iframe 載入單檔版 `battle.html`。使用者回報在開啟介面時，畫面會短暫跳出 Blockside 主選單（`#cover`），隨後才切換至貿易或選船面板。

## 病根
1. `battle.html` 內建的 `#cover` 主選單在 CSS 中預設為 `display: flex;`。
2. 針對嵌入模式的隔離樣式依賴 `html.tuionly` 與 `html.pickonly`：
   `html.tuionly body > :not(#stage), html.tuionly #stage > :not(#tuiP) { display: none !important; }`
3. 原本掛上 `tuionly` / `pickonly` 類別的邏輯位於 `89_townui.js`（4.7MB 處）與 `72_shippick.js`（4.2MB 處）。
4. 瀏覽器採用漸進式解析（Progressive Rendering）。當 `<head>` 與 `<body>` 的 DOM 構建完成時，底部的 5MB JavaScript 仍處於下載與編譯階段，此時 `<html>` 尚未具備相應類別，導致瀏覽器先繪製了預設可見的 `#cover` 主選單（持續約 50~200ms）。

## 解法
在 `template.html` 的 `<head>` 最前端（`<style>` 之前）加入微型同步腳本：
在瀏覽器構建 `<body>` 任何 DOM 節點前，`document.documentElement` 就已完成類別註記。解析到 `#cover` 時即刻命中 `display: none !important;`，徹底消滅主選單閃現。
