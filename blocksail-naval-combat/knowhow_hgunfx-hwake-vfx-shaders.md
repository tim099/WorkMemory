---
id: knowhow_hgunfx-hwake-vfx-shaders
topic: blocksail-naval-combat
title: 地球儀砲煙、爆裂火球與水花粒子圖集／著色器避坑
type: knowhow
status: active
created_at: 2026-12-11
created_by: unknown
links: []
related_docs: []
---

Blocksail 地球儀粒子系統（img/fx/particles.png、world/hgunfx.js、world/hsmoke.js、world/hwake.js）實作與避坑紀錄：
1. 混合模式差異：hgunfx.js 採預乘 alpha（gl.ONE, gl.ONE_MINUS_SRC_ALPHA，必須輸出 vec4(col * a, a * occ)），hsmoke.js 與 hwake.js 採直線 alpha（gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA，輸出 vec4(col, a)）。
2. 消除重疊暗線：片元著色器不可使用雙向 (t.a - tS.a) 乘進 rim/lit，負值會把背光邊緣壓黑並在高密度齊射時畫出卡通描邊；改用單向太陽梯度搭配正向高光脊 crest = max(0.0, t.a - tS.a)。
3. 爆炸黑體降溫：ty=4 共用 Row 0 柔邊雲團並透過 vT.w 傳入 age，以雙八度擾動與溫度階（白金→熾橙→餘燼紅→炭黑煙）隨年齡把不透明度從發光穿透（0.32）轉為遮蔽濃煙（0.94）。
4. 後台參數註冊規則：同一鍵（如 splashFadeRate）只可在單一模組呼叫 BSW.hsettings.def() 註冊（重複呼叫會覆蓋 apply）；其他模組（如 hwake.js）用 BSW.hsettings.get() 即時讀取。
5. Headless Chrome QA：需搭配 --experimental-websocket（Node 20）與 --use-angle=d3d11；測試拿破崙號左舷外殼事件時，外殼半寬約 dr = -8.8 m（-5.2 會落在甲板內部被深度測試遮住）。
