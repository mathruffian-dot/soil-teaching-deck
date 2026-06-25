# 🎤 soil-teaching-deck — SOIL 全科教學簡報技能（各科通用、零金鑰）

> 給定任何學科的教材或主題，依李俊儀教授 **SOIL 六引擎** 工作流，產出一份有教學力的 **`.pptx`** 簡報。
> 各科適用（數學 / 自然 / 社會 / 語文 / 藝能…），**不需要任何 API 金鑰**。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 這是什麼

一個各科通用的 SOIL 教學簡報技能，**移除所有需要金鑰的功能**：

| | 一般做法 | 本 repo |
|---|---|---|
| 學科綁定 | 常綁特定科（英文 / 數學…）| **各科通用版型**（對照表、結構拆解卡、問答、術語表、修正前後對照、文本標注、概念關係圖、圖示網格）|
| 插圖 | `draw`（gpt-image / OpenAI，**需金鑰**）| ❌ 不依賴 → **PptxGenJS 原生視覺 + emoji**（零金鑰）|
| 產出 | `.pptx` | `.pptx`（相同）|
| SOIL 六引擎 | ✅ | ✅（完整保留）|

---

## SOIL 六引擎

1. **概念定位** — 這堂課要學生帶走什麼（總概念 / 子概念 / 常見誤解）
2. **脈絡定位** — 引起動機 → 維持注意 → 喚起行動的理解節奏
3. **頁面架構** — 每頁一個任務，挑選教學版型
4. **認知編修** — 六個認知詞把每頁修成真正的教學頁
5. **風格建構** — 把風格固定成規則（含結構分色慣例）
6. **簡報總導演** — 用 PptxGenJS 生成 `.pptx`

---

## 八種各科教學視覺版型（全部零金鑰、PptxGenJS 原生）

| 版型 | 用途 |
|------|------|
| `compare_table` | 概念 / 做法對照（過去式 vs 完成式、有絲分裂 vs 減數分裂…）|
| `structure_card` | 結構拆解卡（句子 S/V/O、算式各部分、反應式…分色）|
| `dialogue` | 問答 / 對話雙欄（師生問答、正反論點）|
| `term_list` | 術語 / 詞彙表（詞語 / 說明 / 例子，語文科可加音標）|
| `before_after` | 修正前後對照（作文修改、解題訂正、設計改良）|
| `material_callout` | 文本 / 材料重點標注（課文、史料、題目、圖說）|
| `concept_map` | 概念關係放射圖（心智圖、字族、知識網）|
| `icon_grid` | emoji 圖示要點網格 |

---

## 🔧 安裝

```bash
git clone https://github.com/mathruffian-dot/soil-teaching-deck.git
cd soil-teaching-deck
python install.py
```

安裝腳本會偵測你的 Agent 技能資料夾（Claude Code / OpenCode / Codex）並把 skill 複製過去。

> 需要的元件：Python 3.8+、Node.js（PptxGenJS 生成 .pptx 用）。**不需要 OpenAI / 任何 API 金鑰。**

---

## 🚀 使用方式

對你的 Agent 說：

```
幫我把這課教材做成教學簡報
```
或
```
用 SOIL 做一份「一元一次方程式」的教學投影片
```

Agent 會依六引擎逐步進行，每顆引擎跑完都會**停下來等你確認**，最後產出 `.pptx`。

---

## 📁 結構

```
soil-teaching-deck/
├── README.md
├── install.py            # 安裝腳本（多家 Agent 通用）
├── LICENSE
└── skill/
    └── SKILL.md          # 主要指令（Agent 讀取，六引擎 + 八版型，自足無外部依賴）
```

---

## 📄 授權

MIT License。基於李俊儀教授 SOIL 教學心法。
