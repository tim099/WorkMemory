---
id: knowhow_hglobe-ambient-audio
topic: blocksail-world-globe
title: 地球儀環境音 hamb.js：借 02_ambient、量法與 #seawx 的坑
type: knowhow
status: active
created_at: 2026-12-10
created_by: unknown
links: []
related_docs: []
---

地球儀環境音（world/hamb.js，3c8300c0c）：hglobe 直接載 Blockside src/js/02_ambient.js，只借 ambBuild／ambSet／ambDrops／ambNoise；AudioContext 是 hbgm 那一個（mkAC 建 ambBus），音量 SND.amb（♪ 面板、存 vamb）。
- 量法：BSW.hamb.state()（p 參數、rain、thunders、bus）；在 AC.ambBus 掛 AnalyserNode 量 RMS。要真的點一下畫面（computer left_click）才有 AudioContext，JS 的 click() 不算使用者手勢。
- 坑：試暴風雨不能設 BSW.hsea.force —— hglobe 每一張用 ui.seawx（#seawx 下拉）蓋回去；改下拉的 value 再 dispatch change。
- 讀數：台灣海峽鏡頭離海 137 m：晴 −51 dB；暴風雨（24 m/s、海況 3、雨 1）−33 dB、峰值 0.20；約 20 秒 2 雷。浪聲 × 1/(1+高/30m)，遊戲模式鏡頭一兩百公尺 ⇒ 浪很小聲（Tim 還沒聽過）。
