---
id: knowhow_real-vs-fun-speed-model
topic: blocksail-sailing
title: 寫實照視風＋船體水阻、娛樂照 Blockside 真風表；水線長從體素量
type: knowhow
status: active
created_at: 2026-12-05
created_by: unknown
links: []
related_docs: []
---

寫實與娛樂兩套航速模型（2026-12-04，summit；native/sail/hsail.cpp 檔頭「寫實的航速」）：

- 娛樂（P_REAL 0）照 Blockside：航速照真風查表、∝ √風速、風速比夾 0.3 ⇒ 微風下船速追得上風（娛樂 5.6 節風正順風 5.8 節）。沒有視風。
- 寫實（P_REAL 1）：帆 ＝ Σ ½ρ空氣 × 視風² × 面積 × 張了幾成 × CXT 推力係數（照視風角、每種帆一張）× RIG_K 2.7；水阻 kHull ＝ ½ρ水 × 浸水面積（Denny–Mumford）× 0.005 ×（1 ＋ 8 ×（u ÷ 1.25√LWL）⁸）。
- 水線長 P_LWL 從體素量（world/hship.js waterLen，吃水線下 0.2 m 那一層）：憲法號全長 87.2 m 含艏斜桅，0.82 × 全長估成 71.5 m ⇒ 船體速度高估；量到 54.5（史料 53.3）。各船：cosecha 38.0、concepcion 47.5、falcon 20.2、dromon 27.9、ember 61.7、daniuchuan 36.6、dingyuan 91.1、centurion 37.8、flyingfish 12.3。
- 校準：憲法號 20 節風最快 13.5（真風角 120°）、27 節 15.1、35 節 16.4；5.8 節風正順風 3.2。只加推力不改水線 ⇒ 強風跑到 18 節以上。
- 槳、主機在寫實照 kHull(vOar) 換推力、停著推力 ÷ (1 − PROP_C 0.65)、到 vOar 剩 1 ⇒ 最高航速同娛樂、起步不慢（推力固定的話寫實水阻只有 Blockside k 的 1/4，槳船 2 分鐘才 3.8 節）。
- 核心 P 段 32 → 40 格（P_LWL ＝ 23，算出來的 24 起）；world/hsail_core.js 的 L 要同步。
- 自檢 tools/hsail_check.cjs ⑪；娛樂 ?sailcheck=1 雜湊 f7ea07b0 沒變。
- 娛樂的風：world/hsail.js funWind ＝ (真風⁴ ＋ 保底⁴)^¼（細節設定 funwind 預設 10 節）。
