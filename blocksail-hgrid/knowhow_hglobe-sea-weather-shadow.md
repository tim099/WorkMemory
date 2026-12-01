---
id: knowhow_hglobe-sea-weather-shadow
topic: blocksail-hgrid
title: 地球儀近看的海、海上天氣、船燈、近景陰影（hsea／hship／hshadow）
type: knowhow
status: active
created_at: 2026-12-01
created_by: unknown
links: []
related_docs: []
---

地球儀近看的海與海上天氣、船燈、近景陰影（kaguya 2026-11-30～12-01，都在 Blocksail main，docs/HGRID.md §20、§22、§23）：
- world/hsea.js：Blockside 的浪（08_sea.js WAVES 七道長浪＋01_gl.js detail 14 道細浪）只換海的法線；座標 ＝ 錨點切平面（東北公尺）× 轉 θ ＋ t，時間 120 秒一圈、角頻率取整數圈。天氣 ＝ BSW.hclouds.sample（風 m/s、雨 mm/天）＋颱風，分晴／陰雨／暴風雨（門檻照 world/wind.js judge）。?bsw=0、?seawx=clear|rain|storm、?seak=。
- world/hship.js：lamp／lampU／LAMP_GLSL 船燈（照 Blockside lampK）；dim、lamp、shn 是 draw 的參數。
- world/hshadow.js：跟著鏡頭的近景陰影（2048 格、半徑 鏡頭距離 × 2 分 √2 段、對齊格子）。投影 ＝ casters 清單（船已登記；城鎮建築往這裡推一支只寫深度的畫法）；接影子 ＝ GLSL nearSh／nearShP。?shnear=0 反向對照。
