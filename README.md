# AI agent 的下一個瓶頸：四個做 agent 的人，四個答案

Norton Neo 頻道影片〈Neo Show @ Valley101 - Agent War: What's Really Holding AI Agents Back?〉（2026-10-10 錄於矽谷101 年度大會 Alignment 2026，2026-10-26 上傳，48:33）的導讀。主持人 Howie Xu（Gen）問台上四位做 AI agent 的人：agent 要再往上走一層，卡在哪裡？CREAO 的 Peter Pang、Pokee AI 的 Bill Zhu、Harvey 的 Joey Wang、Grok Bot 設計師 Peng Zheng 各給了一個不同的答案。導讀依主題整理四個人的理由，寫清楚每句話是誰說的、哪些是他們自家的數字，再集中列出八處台上說法與公開紀錄對不起來的地方。

## 200字介紹

矽谷101 年度大會的一場圓桌上，主持人問四位做 AI agent 的人：agent 再往上一層，卡在哪？做雲端基礎設施的 Peter Pang 說，搬上雲端，底層都要重做；做小模型的 Bill Zhu 說，一般電腦的記憶體不夠分；做法律 AI 的 Joey Wang 說是信任；Grok Bot 設計師 Peng Zheng 說，瓶頸之一是人還在迴圈裡。四個人講的多是自家產品的經驗與數字，本導讀逐項標明，並附雙語字幕播放器與全文譯本。

## 製作聲明

本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。分工（以主文〈製作說明〉為準）：

- 統籌：Claude Fable 5.2。
- 全片聽音校對：agy 的 Gemini 4 Hydrogen 聽完全片；統籌模型逐筆比對聽寫與 YouTube 機器字幕的 441 筆差異，只在專名對得上官方拼法、或字幕明顯不通而聽寫說得通時才修改，採用 165 筆。只有一路 AI 聽音，沒有第二個模型逐字複核。
- 說話者標註：agy 的 Gemini 3.8 Flash 看畫面記下人名條，Claude Sonnet 依字幕換人記號、聽音紀錄與上下文逐句標註。台上有五位說話者，標註是 AI 推斷的。
- 逐句翻譯：agy 的 Gemini 3.8 Flash，五個 Claude Sonnet agent 逐章修詞，Claude Opus 5.5 統一審查（534 句）。
- 查證：由 Claude 這一方查核（七個 Claude Sonnet agent 分頭查），統籌模型回到官方或一手頁面逐項複核；定稿後再由一個 Claude Sonnet agent 把文中每個外部連結重新打開核對。提案階段另用 codex 查過一輪，只當線索。
- 分析透鏡（`ai-mentor-agents`，只借 AI agent 的分析角度）：Claude Sonnet。撰稿：Claude Opus 5.5。
- 審稿：Claude Opus 5.5 審事實與歸屬，Claude Sonnet 審可讀性；Claude Opus 5.5 修稿並依總編輯準則潤稿、標示重點；一位 Claude Sonnet 終審。發布後再由 Claude Opus 5.5 依總編輯準則獨立潤稿一輪（只改讀感，時間戳、引言、連結與事實不變），並由 Claude Sonnet 逐處複核差異。
- 圖：封面由 codex 的生圖模型繪製（含圖上文字；文字經統籌模型逐字核對，並由 agy 的 Gemini 3.8 Flash 讀圖比對相符），人物是示意、不代表與談人的長相；其餘五組示意圖由 Claude Sonnet 以程式產生 SVG。都是本文對與談人說法的整理，不是影片畫面。
- 版面：沿用先前導讀的樣式與互動，依本篇調整。

英文字幕是 YouTube 機器字幕，經 AI 依音訊校對，未經人工逐句校對，仍可能有誤；AI 聽音不等於人工對照原音。引言的中文是 AI 翻譯，不是與談人的原話。

## 檔案

| 檔案 | 說明 |
|---|---|
| `valley101-agent-war-panel.md` | 正式導讀 Markdown |
| `index.html` | 導讀網頁（可直接用瀏覽器開啟；圖片在 `images/`；不依賴外部函式庫） |
| `player.html` | 中英雙語字幕同步播放器（YouTube 嵌入，534 句，原影片的 14 個章節） |
| `translation-zh.html` | 全文繁中譯本（非官方，依 YouTube 機器字幕並經 AI 聽音校對，AI 翻譯） |
| `images/` | 封面（`hero-16x9`、`hero-9x16`、`og-hero.jpg`，AI 生圖）；四個答案各在哪一層、Peng 的三個階段、32GB 記憶體怎麼被分掉、只改一個職能對上整個公司一起改、信任怎麼一步步給（皆 SVG）；每張都有手機版 |
| `share_post.md` | 純文字分享文（200 字內短版與長版） |

## 原始來源

- 影片：Neo Show @ Valley101 - Agent War: What's Really Holding AI Agents Back?，Norton Neo，https://www.youtube.com/watch?v=8Q1FQcOBTfY
- 同場圓桌另有矽谷101 頻道的中文字幕版（2026-11-28 上傳）：https://www.youtube.com/watch?v=1Ogy04Rv7Wg 。本導讀的時間一律指 Norton Neo 版。
- 大會議程：Alignment 2026，https://sv101.net/event-agenda.html
- 逐字稿：YouTube 自動字幕（en-orig），原檔不另外公開；播放器與譯文頁顯示的是校對後的逐句定稿。

## 重要來源

- 矽谷101 Alignment 2026 官方議程
- Pokee AI 官網與 Pokee-Isaac 28B 技術報告；Qualcomm OnQ 部落格 2026-08-06
- OpenAI GPT-5.6 發布文（Sol／Terra／Luna 分級）；Anthropic Claude Opus 4.5 發布文
- Gartner 2025-08 與 2026-02 的 AI PC 新聞稿、IDC 2024-02 新聞稿
- Harvey 安全頁；Anthropic 的 S-1、路演與定價公告
- Epoch AI 與 Stanford AI Index 2026 對開放模型與封閉模型差距的分析
- 完整清單見導讀文末〈來源清單〉

## 相關導讀

- Grok Bot 團隊談怎麼做產品：https://lushinshang.github.io/grok-bot-lightcone/
- Grok Bot 工程師 Lauren Tan 的問答：https://lushinshang.github.io/grok-bot-qa-lauren-tan/
- AI harness 入門：https://lushinshang.github.io/ai_harness_crash_course/
- Stanford CS146S 常駐 agent 講座：https://lushinshang.github.io/cs146s-always-on-agents/

## 狀態

已發布（2026-11-29）；同日更新一次（總編輯潤稿）。

- 導讀：https://lushinshang.github.io/valley101-agent-war-panel/
- 播放器：https://lushinshang.github.io/valley101-agent-war-panel/player.html
- 全文譯本：https://lushinshang.github.io/valley101-agent-war-panel/translation-zh.html
- repo：https://github.com/lushinshang/valley101-agent-war-panel
