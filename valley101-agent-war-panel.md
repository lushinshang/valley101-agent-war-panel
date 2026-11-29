---
title: AI agent 的下一個瓶頸
subtitle: 四個做 agent 的人，四個答案｜矽谷101 Alignment 2026 圓桌
date: 2026-11-29
description: 2026 年 10 月的矽谷101 年度大會上，主持人 Howie Xu 問台上四位做 agent 的人：agent 要再往上走一層，卡在哪裡？CREAO 的 Peter Pang 說是雲端的基礎設施，Pokee AI 的 Bill Zhu 說是本機的記憶體與算力，Harvey 的 Joey Wang 說是信任，Grok Bot 設計師 Peng Zheng 說瓶頸之一是人還在迴圈裡。本文整理四個人各自的理由，分清哪些是他們自家的數字，並附上台上說法與公開紀錄對不起來的地方。
language: zh-Hant-TW
sources:
  - type: 影片
    title: "Neo Show @ Valley101 - Agent War: What's Really Holding AI Agents Back?（Norton Neo，2026-10-26 上傳，48:33）"
    url: https://www.youtube.com/watch?v=8Q1FQcOBTfY
---

# AI agent 的下一個瓶頸

![封面插畫：上方橫條寫著主持人的問題：agent 要再往上一層，卡在哪；下方四個拿麥克風的人各朝不同方向說話，頭上各有一個對話框：Peter Pang（CREAO）雲端的底層要重做；Bill Zhu（Pokee AI）本機的記憶體不夠分；Joey Wang（Harvey）卡在信任；Peng Zheng（Grok Bot）瓶頸之一是人還在迴圈裡。](images/hero-16x9.webp)
*封面由 AI 生圖模型繪製，是示意，不是影片畫面，人物不代表與談人的長相；四句是本文對四位與談人說法的摘要。*

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿；英文字幕是機器字幕經 AI 聽音校對，引言的中文是 AI 翻譯，說話者也是 AI 判斷的，見〈製作說明〉。直接引言附影片時間戳，可以點開對照原音；全文中譯見[全文譯本](translation-zh.html)，中英對照可用[字幕同步播放器](player.html)。

2026 年 10 月 10 日，矽谷101（Valley101）在 Sunnyvale 的 Plug and Play Tech Center 辦年度大會 Alignment 2026（[大會官網](https://www.sv101.net/)），第一天 16:10 有一場圓桌，題目叫 Agent War: Agents That Actually Do the Work（[議程](https://sv101.net/event-agenda.html)）。主持人 Howie Xu 問台上四位做 agent 的人同一題：agent 要再往上走一層，瓶頸在哪？是資料、模型、harness，還是大家還沒想到的東西（[02:36](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=156s)）？

agent 是能自己用工具、一步步把任務做完的 AI 程式；harness 是模型以外、讓它真的能做事的整套東西：工具、記憶、檔案、執行環境、權限。主持人先回顧，他記得第一個 agent 框架 AutoGPT 出現在 2023 年 3 月（[01:15](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=75s)）。照他的說法，那時拿到手會覺得它不成氣候，但當時 AI 業界的人在想，這是個好點子（[01:33](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=93s)）；現在大家都知道 agent 來了，新聞上到處是 bot（[02:19](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=139s)）。

這一題主持人問過很多人，他說多數人答的是上下文（模型一次能讀進來的內容，像對話、檔案、工具回傳結果）、harness，或前沿模型（各家實驗室最強、通常只能透過服務使用的模型）不夠強（[11:47](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=707s)）。**台上四個人的答案各不相同**。CREAO 的 Peter Pang 說卡在雲端那一層的苦工，Pokee AI 的 Bill Zhu 說卡在一般電腦的記憶體，Harvey 的 Joey Wang 說卡在信任，主持人說他是第一個這樣答的人。替 agent 產品 Grok Bot 做設計的 Peng Zheng 則認為，瓶頸之一是人還在迴圈裡（human in the loop）：流程裡還得靠人下指令、檢查、做決定。後半場聊整家公司改成 AI 原生（從一開始就假設有 AI 在做事）、小模型夠不夠用，以及使用者要看多少過程。

依本文的逐句標註，主持人講了約三分之一的時間。他不只提問，也常替來賓下結論。

## 先看重點

| 誰 | 他的答案 | 一句話理由 | 要留意什麼 |
|---|---|---|---|
| Peter Pang（CREAO） | 雲端的 harness 與基礎設施 | agent 從本機搬到雲端，執行環境、檔案系統、記憶都得從底層做起（[04:20](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=260s)） | 他的公司就是賣這一層 |
| Bill Zhu（Pokee AI） | 本機的記憶體與算力 | 32GB 的電腦扣掉系統只剩一半，要同時塞下模型、它讀進來的內容和暫存（[07:23](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=443s)） | 數字多是他自述，他自己做小模型 |
| Joey Wang（Harvey） | 信任與耐心 | 客戶要先願意把資料交出來，agent 才做得了事（[10:53](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=653s)） | 他談的隱私做法是自家產品的說法 |
| Peng Zheng（Grok Bot） | 瓶頸之一是人還在迴圈裡 | 現在的介面預設人坐在駕駛座（[14:01](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=841s)） | 他談的是自家產品的設計取捨 |
| 主持人 Howie Xu（Gen） | 提問兼評論 | 收尾時特別拿 Joey 的信任來總結（[46:00](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2760s)） | 影片由他公司的頻道上傳 |

## 台上五個人是誰

| 人 | 現職與公司 | 為什麼聽他說 | 要留意的立場 |
|---|---|---|---|
| Howie Xu（主持人） | Gen 的 Chief AI and Innovation Officer（[Gen 新聞稿](https://newsroom.gendigital.com/2025-12-02-Norton-Neo,-The-Worlds-First-Safe-AI-Native-Browser,-Now-Available-for-Free-Worldwide)）；先前是 VMware Networking 創辦人、Cisco 與 Big Switch 的高階主管、Greylock 的駐點創業家（[Zscaler 作者頁](https://www.zscaler.com/author/hxu)） | 他說自己在軟體工程圈將近三十年 | 他在台上介紹自家產品 |
| Peter Pang | CREAO 共同創辦人兼 CTO，先前在 Meta、Apple（[CREAO 徵才頁](https://careers.creao.ai/)） | CREAO 替企業與個人建置、執行、管理 agent（[03:05](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=185s)） | 他建議應用層公司別自建基礎設施，而他就是賣基礎設施的 |
| Bill Zhu | Pokee AI 創辦人兼 CEO，本名 Zheqing Zhu，曾任 Meta 應用強化學習負責人（[GeekWire](https://www.geekwire.com/2025/point72-ventures-leads-12m-seed-round-for-a-new-ai-agent-startup-founded-by-ex-meta-manager/)） | 他的公司做能在本機跑的小模型 | 他說大廠不做小模型在某種程度上是商業模式使然，自己就是做小模型的；Qualcomm 是 Pokee 的投資人 |
| Joey Wang | Harvey 的 Engineering Lead，先前在 Figma、Uber 做了近十年行動開發（[Harvey 作者頁](https://www.harvey.ai/blog/author/joey-wang)）；他說自己在 Harvey 約三年 | Harvey 做給律師用的法律 AI | 他談的信任與隱私是自家產品的經驗 |
| Peng Zheng | SpaceXAI 的 Grok Bot 設計師（[Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-i-ai-how-two-spacexai-designers)） | 他在 Grok Bot 團隊做設計 | 他談的是自家產品的設計（[Grok Bot 官網](https://x.ai/bot)） |

## 答案一：Peter 說，agent 搬上雲端，底層都要重做

Peter 先答。CREAO 專做 agent 的 harness，他相信這一層將來是 agent 能不能在企業和個人助理場景可靠運作的關鍵（[03:21](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=201s)）。

要讓 agent 在雲端跑得可靠又安全，他說「有很多苦工要做」（[03:53](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=233s)）。很多人以為，雲端 agent 就是把 OpenClaw 或 Hermes 這類 agent 裝進雲端的虛擬機器；他認為**執行環境、檔案系統、記憶系統這些周邊基礎設施，都得從底層做起**。他舉 Hermes 為例，說它最初是為桌面或本機設計的（[04:31](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=271s)）。

主持人追問：現在 99% 的程式都是 AI 寫的，給它目標，harness 不就自己長出來了，難在哪（[04:49](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=289s)）？Peter 的回答還是同一件事：他們在解的，就是 agent 從本機搬到雲端需要什麼（[04:58](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=298s)）。在自己電腦上，agent 多半當工具用，不必擔心被人駭進來，也不必管這台機器的長期維護和上下文管理（[05:07](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=307s)）。到了雲端，有時你是靠 agent 經營生意，就需要可靠的環境，和一套照雲端方式管理上下文的辦法。

## 答案二：Bill 說，本機的記憶體不夠分

Bill 先介紹 Pokee AI：一家模型公司，做高效率的 agent 模型，能從私有雲一路跑到邊緣端與本機（[06:18](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=378s)）。照他的說法，他們最近發布的模型是世界第一個有 1,000 萬 token 上下文、又能在各層高效運算的模型（token 是模型處理文字的單位），最近也和 Qualcomm 在一般消費者的 AI PC 上展示過自家模型（[06:36](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=396s)）。官網的 Pokee-Isaac 28B 同樣自稱世界第一個真正有 1,000 萬 token 上下文的模型（[pokee.ai](https://pokee.ai/)），Qualcomm 2026 年 8 月的文章也把 Pokee 列為 Snapdragon X 系列 PC 的展示夥伴（[Qualcomm](https://www.qualcomm.com/news/onq/2026/08/agentic-ai-apps-snapdragon-x-series)）。

難處在記憶體。他說 Nvidia 的 GPU 算力很高（[07:02](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=422s)），到了 AI PC，記憶體現在又貴，系統的背景程式和模型推論全擠在那 32GB 的 RAM 裡（[07:13](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=433s)），他說 **Windows 會吃掉 16GB，只剩 16GB**。

這 16GB 要同時顧好幾件事：放得下模型；預填充要快，他的解釋是模型讀入上下文的速度（[07:32](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=452s)）；解碼（一個個吐出 token）也要快；還得留位置給 KV cache，也就是模型暫存已讀內容中間結果的地方，上下文越長占得越多。

![Bill Zhu 口述的數字示意：32GB 記憶體一半是 Windows 與系統 16GB，剩下 16GB 再分給模型、上下文、KV cache 三塊，彼此爭用；三塊比例為示意。](images/fig-ram32-zh.svg)
*數字是 Bill Zhu 在台上的口述，不是實測；三塊的大小與爭用是本文的示意。不是影片畫面。*

他說在 Pokee 之前，32GB 的 AI PC 跑 300 億參數的模型，上下文最多大約 16K token（[07:44](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=464s)）。用 Pokee 可以到 200K，預填充每秒超過 1,000 token、解碼每秒 20 token。放到資料中心的 GPU 上，他說吞吐量大約是同尺寸標準模型的 5 倍（[08:12](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=492s)）。以上都是他在台上說的數字。

他的終局想像是，很多 agent 任務可以完全在本機算，最後會到手機上，再來是 PC、盒子、邊緣伺服器，**只有最複雜的任務才需要上雲**（[08:21](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=501s)）。

## 答案三：Joey 說，卡在信任與耐心

Joey 說，就算可靠度、延遲、基礎設施都解決了，下一步還得說服大家去用。他認為要讓所有人盡量多用、盡快用 AI，最重要的兩件事是信任和耐心（[09:25](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=565s)）。兩樣並列，但他接下來談的都是信任。

他說 Harvey 拿到第一個客戶，不是因為模型強：「Harvey 上線第一位客戶的時候，它勉強才能運作」（[09:57](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=597s)）。那時上下文只有 4K，上百份法律文件要塞進去，得團隊自己想辦法；照他的說法，**客戶信任的是這個團隊能把問題解決**（[10:19](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=619s)）。

他的重點在資料。客戶要的除了能用的 AI，也要是「他們願意把資料交給它的 AI」（[10:53](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=653s)）。他拿個人助理比喻：什麼都不給，它就什麼都做不了；信任它，才會把 Gmail 交出去，至於銀行帳戶，他說至少他自己還不會給（[11:01](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=661s)）。授權它買東西也一樣，「一開始授權它購買 5 美元、100 美元、1,000 美元的東西，你就開始建立信任了」（[11:11](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=671s)）。他說 Harvey 的客戶也是這樣：先給一些文件，發現有用，確認 Harvey 不會動用、也不拿他們的資料訓練，再放進更多資料、開更多權限（[11:19](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=679s)）。

![Joey Wang 的說法。上方是 Harvey 客戶的三步：先給一些文件、發現有用、放進更多資料並開更多權限。下方另一區是他舉的個人助理例子：授權購買 5 美元、100 美元、1,000 美元。](images/fig-trust-zh.svg)
*內容是 Joey Wang 在台上說的，畫法是本文整理。金額是他舉的個人助理例子，不是 Harvey 客戶的授權額度。不是影片畫面。*

## 答案四：Peng 說，人還在迴圈裡

Peng 說，他認為瓶頸之一是人還在迴圈裡（[12:08](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=728s)）。他把 agent 或 AI 的成熟度分成三個階段：過去是第一階段，人自己寫程式、寫文件、做設計；現在是第二階段，人帶一組 agent，或調度 agent 做同樣的工作；他認為接下來會走到第三階段，agent 能長時間執行、更能自己組織，做更長的任務（[12:33](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=753s)）。

![Peng Zheng 的說法：第一階段自己動手，第二階段指揮一組 agent，第三階段 agent 長時間自主執行；第二、三階段之間的橫槓寫著：人一睡覺，bot 就停。](images/fig-phases-zh.svg)
*三個階段是 Peng Zheng 在台上說的；橫槓與版面是本文的呈現，橫槓只表示他指出的瓶頸。不是影片畫面。*

會卡在第二階段，是因為**agent 能做多少，受限於人醒著的時間**：「當你去睡覺、當你在飛機上時，你的 bot 就停止運作了」（[12:48](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=768s)）。他說 Grok Bot 想給人一組能信任、能委派的 bot，像數位同事一樣對結果負責。他給的理由是分工：今天的 AI 執行力很強，但「不太擅長設定目標、定義目的、創造願景」（[13:15](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=795s)），也不太能帶著好品味做有意義的判斷。

主持人請他舉一個設計取捨。Peng 說多數 agent 產品長得差不多：左邊是對話清單，中間是對話，右邊是成果面板（[13:45](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=825s)）。這種介面很多任務都好用，可是「它有一個假設，就是你仍然坐在駕駛座上」（[14:01](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=841s)）。他說 Grok Bot 想在不知不覺中推人把整件工作交出去。

所以他說，很多設計選擇是在簡化。科技圈以外的 AI 採用率很低，多數人對業界術語沒興趣，「像我媽媽從來不知道 SOUL.md 是什麼」（[14:57](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=897s)）。SOUL.md 是 OpenClaw 用來定義 agent 個性的檔案（[OpenClaw 文件](https://docs.openclaw.ai/concepts/soul)）。他們把這些收起來，只留少數必要概念，其中之一是給 agent 一個讓人有共鳴的角色：生病打給醫生，不必懂醫療體系；出車禍打給保險業務員，不必懂保險怎麼運作（[15:19](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=919s)）。

主持人插進自己的看法：他認為 ChatGPT 是革命性的產品，但在某些方面把人和 AI 的互動定錯了調，互動不該只是問答（[16:10](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=970s)）；要等人來提問就太遲了，「因為信不信由你，我們人類最缺乏的能力就是提問」（[16:31](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=991s)）。

## Grok Bot 怎麼做出來：設計師親手做約 5%

主持人先拋出一則傳聞：Grok Bot 是兩三個人、或許最多三到五個人在四週內設計出來的，他問是不是真的（[17:23](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1043s)）。Peng 沒回應人數，只說 Grok Bot 一開始是內部原型，得到很強的 PMF（產品市場契合，做出來的東西真的有人要），「然後團隊差不多在 1 個月內就做完了」（[17:47](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1067s)）。

Peng 認為，這個變化同時發生在產品本身和做產品的過程，團隊裡很多工程師、PM、設計師都非常熱衷用 agent（[18:18](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1098s)）。用了多少 agent，他說很難量化，能說的是自己的做法：「Grok Bot 大約有 5% 的設計是我手動完成的」（[18:46](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1126s)）。**他定義關鍵畫面和整套系統，再讓 agent 擴展到每一個畫面**；在 Peter Yang 的訪談裡，他也說自己做前 5%（[Behind the Craft](https://creatoreconomy.so/p/grok-bot-team-14-best-bots-peng-zheng-lauren-tan)）。

他說自己不再手動做每個畫面，改在更高一層想：什麼是對的典範、有哪些元件，間距、顏色、字體的規則是什麼（[19:03](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1143s)）。這些整理好、和 agent 一起把規則定下來，他說要從 1 擴展到 10 就容易多了（[19:23](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1163s)）。

延伸閱讀：本專案的 [Grok Bot 團隊談怎麼做產品](https://lushinshang.github.io/grok-bot-lightcone/)、[Grok Bot 工程師 Lauren Tan 的問答](https://lushinshang.github.io/grok-bot-qa-lauren-tan/)。

## 活在自己的產品裡：Joey 說先怪自己

主持人請 Joey 講講他私下提過的說法：做 agent 最好的方式是活在 agent 裡（[20:01](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1201s)）。

Joey 說 Harvey 早期的人多半有法律背景。團隊變大後，懂法律的人忙著做法律培訓，沒有自己用產品；工程師又不太會用法律產品（[20:23](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1223s)）。有 bug 時自己感受不到，得等警報響或客戶回報（[20:52](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1252s)）；他說 Harvey 以隱私為優先、不記錄任何客戶資訊，客戶只說壞了，還是很難除錯。

他的解法是自己用。他們試著拿 Harvey 處理更多日常工作，雖然它是法律產品；**光是接上 Gmail、Slack，讓它做摘要、主動提醒該做什麼，大家就發現了易用性、可靠度、延遲的問題**。他說，這就是他講的活在產品裡（[21:48](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1308s)）。

今年他也開始在公司內部做 agent，也可能試著把開源模型用在內部工作上，例如寫程式、設計、產品管理，甚至資料問題（[21:57](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1317s)）。他說 Harvey 內部團隊之間也不是百分之百透明，和客戶的組織很像；做了內部 agent，才知道怎麼替自己、也替客戶設計記憶的架構。

後來內部 agent 併進 Harvey 的產品，他們現在能用自己的資料看 log 和執行軌跡除錯。他的結論是「別怪使用者，先怪你自己」（[23:18](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1398s)）。主持人把這叫做 dogfooding（自己用自己的產品），而且不只在產品上，也在架構上（[23:24](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1404s)）。

## 整家公司一起改：Peter 說一年前卡在人的想法

Peter 舉自己最熟的例子：CREAO 也用自家的 harness（[24:04](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1444s)）。他說從中學到的是，很多公司只在一個職能導入 AI，像是只給工程師寫程式的 AI 工具；他舉的例子是，過去一位工程師一個月提 1 個 PR（pull request，提交一批程式修改請人審查），現在一天能提 10 到 100 個（[24:49](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1489s)）。

他認為這樣不夠：要變成 AI 原生公司，不能只改一個職能，得把整個團隊從頭重建（[25:01](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1501s)）。理由是**瓶頸會移動**。只提升工程團隊，瓶頸就跑到 PM 和設計團隊，「那你大概只能把公司的表現提升 10%、20%」（[25:43](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1543s)）；所有職能一起改、效果疊起來，他說開發產品能有 10 倍、100 倍的效率。

![Peter Pang 的說法，不是量測結果。左邊只改一個職能：只有工程亮起，瓶頸跑到 PM 與設計，大概 10%–20%。右邊整個公司一起改：三格都亮，10 倍、100 倍。](images/fig-company-zh.svg)
*數字是 Peter Pang 在台上的說法，不是量測結果；畫法是本文整理。不是影片畫面。*

主持人說，新公司容易這樣做，已有 100 人、1,000 人的公司要一夜改掉文化和流程幾乎不可能（[26:54](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1614s)）。

Peter 說，一年前問他的話，他會說最大的阻礙是人的思維：當時 AI 還不夠強，很多人不相信要以 AI 為先（[27:31](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1651s)）。他說今年初、他想是從 Opus 4.5 開始，基礎模型的能力有了顯著改變，過去做不到的事現在做得到（[27:49](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1669s)）。**模型改版是一週內的事**，「但如果你想改變人們的思維，需要花上幾個月的時間才能達成共識」（[28:12](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1692s)）。

他也警告，競爭對手的創辦人可能比你更清楚這件事、轉型更快（[28:28](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1708s)）。

他說現在很多公司想把 agent 部署到每個職能，可能先把本機 agent 放進虛擬機器丟上雲，很快發現這也許不是最好的做法，於是可能考慮自己招團隊從頭做基礎設施。他認為這也不是對的思維，因為已經有很多公司在做執行環境、記憶、檔案系統（[29:31](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1771s)）。

> 重點：Peter 的建議是，應用層的公司「應該專注於自己的智慧與領域知識，並盡可能利用現有的基礎設施」（[29:46](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1786s)），否則會浪費時間重新發明已經存在的東西。

主持人把這段整理成在某些層面上思維才是瓶頸（[30:03](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1803s)），還說 Gen 的行銷長向他要 Instinct 的邀請碼、自己裝來用，非技術背景的人用了才相信（[30:16](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1816s)）；Instinct 是一款個人助理，Fortune 9 月底的報導寫它採邀請制（[Fortune](https://fortune.com/2026/09/30/noah-shinn-instinct-ai-assistant-meta-muse-alexandr-wang-tech-series-c-ai-agent-mark-zuckerberg/)）。

## 資料留在誰手上、小模型夠不夠用

### 主持人的論點：消費者想把提示詞留在本機

主持人先介紹自家 AI 瀏覽器 Norton Neo 與 Norton Family Assistant（[30:56](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1856s)），再講自己的論點：企業裡的提示詞都屬於公司，企業方案可以看、可以一再拿來評估；消費者則不希望任何提示詞被看見，最好留在自己的電腦上（[31:36](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1896s)）。他也說，300 億參數的模型跑在 32GB 的機器上還是勉強，「32 GB 的機器依然不是一般消費者的筆電」（[32:20](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1940s)）。

### Bill：資料的主人不想交出去

Bill 先從企業講：員工把資料送到企業雲端沒問題，但企業自己不想送上雲端（[32:34](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1954s)）。他說 Harvey 大概有切身體會，客戶會擔心，把訴訟文件全送上公有雲，天曉得 OpenAI 和 Anthropic 會不會拿去訓練（[32:45](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1965s)）。他的概括是「凡是擁有知識或擁有資料的人，都不想把它交出去」（[33:08](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1988s)）：**企業不想交出自己的 SOP 和內部文件，消費者不想交出銀行資訊和對話**。他認為很多企業正走向私有部署，在辦公室放 AI 主機、AI 工作站，甚至買 AI PC。

他同意 32GB 的機器還不是給一般消費者的，很多科技愛好者會買。他舉的數字是 2026 年 AI PC 約賣 1.43 億台、明年 1.65 億台，成長不到 20%，遠比不上資料中心（[33:54](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2034s)）。原因照他的說法，是 AI PC 上沒有足夠的東西在跑（[34:09](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2049s)）；Microsoft 那波 Copilot PC，他說有九成五的負載還在雲端（[34:13](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2053s)）。

### Bill：小模型和前沿模型的距離在縮短

Bill 說他們訓練的模型大約到了 Luna 等級的能力；他認為大多數日常任務，大概有介於 Luna 和 Terra 之間的能力就夠了（[34:28](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2068s)）。Luna 與 Terra 是 OpenAI 的模型分級：Sol 是旗艦，Terra 是日常工作用的中階，Luna 最省成本（[OpenAI](https://openai.com/index/gpt-5-6/)）；台上沒有人說是哪一代。

他拿時間差來說：兩年前 300 億參數的模型和前沿模型比，差距大約是兩到三年（[34:49](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2089s)）；他舉的 27B 開源模型（同場的矽谷101 中文字幕版標為 Qwen3.8-27B），和前沿模型的差距大約是 6 個月，前沿模型和開源小模型之間的時間差大幅縮短（[35:17](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2117s)）。外界的數字不一，談的也是最強的開放權重模型（參數公開、可以自己部署和微調），不是 27B 這種小模型：Epoch AI 2026 年 5 月說平均落後前沿封閉模型約 4 個月（[Epoch AI](https://epoch.ai/data-insights/open-closed-eci-gap)），Stanford AI Index 2026 說 2026 年 3 月最強封閉模型領先 3.3%，比 2024 年 8 月的 0.5% 大（[Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/technical-performance)）。

他的預期是，大概在未來兩年內，每個消費者手上都會有一台裝置，很可能是手機，算力足以跑相當於今天 Luna 到 Terra 水準的模型（[35:27](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2127s)）。

主持人問，既然如此，Anthropic、OpenAI 這些大廠為什麼不把資源放在小模型（[35:45](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2145s)）？Bill 說這在某種程度上違背了大廠的商業模式（[36:06](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2166s)）。他打比方：假如他是 Anthropic，正在做 5 兆參數的模型、租下所有 GPU，卻有人要他把資源拿去做小模型、讓別人賣硬體，這不合他的生意。他認為大廠會越做越大，去解核融合、癌症、重大數學難題，那才是該用全部算力回答的「下一個 10 兆美元的問題」（[36:55](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2215s)）。5 兆參數和 10 兆美元都是他的比方，不是統計。

他最後提到一項研究，說下週會發部落格（[37:18](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2238s)）：小模型的參數其實沒被用滿；做合成實驗會發現，光改預訓練（模型最初大量讀資料學習的階段）的資料分布，同樣參數量的小模型記住事實的效率能提高 10 倍，更不用說後訓練（[37:21](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2241s)）。

主持人接話時提到一則傳聞：一家前沿實驗室下週三要首次路演（[38:11](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2291s)；路演是上市前向投資人推銷股票的行程）。他也把 Bill 的話轉述成小模型兩年內會到 Luna 的能力。

Bill 立刻修正：「我認為在小模型上我們已經達到 Luna 的階段了」（[38:34](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2314s)）。微調得當的話，Pokee 的 Isaac 模型在某些情境下能達到甚至超過 Luna，這是他對自家模型的說法。

主持人說這不是主流觀點，但他個人相信 Luna 很強，自己多半用 Luna，覺得自己 70% 的事不需要比 Luna 更強的模型（[38:52](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2332s)）。

### Peter 說：九成五以上的流量改走開放權重模型

主持人轉向 Peter，說 Peter 私下講過前沿模型的報酬遞減（[39:03](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2343s)）。Peter 說，他認為過去幾個月 CREAO 觀察到模型進步帶給 agent 表現的報酬在遞減（[39:18](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2358s)）。他舉自家流量：兩個月前大部分流量走前沿模型（[39:35](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2375s)）；現在則有超過 95% 的流量走他們自行部署（他的用詞是 self-served）的開放權重模型，是一個 flash 模型（[39:41](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2381s)），這是他的自述。換模型時他們也盯著完成任務需要的輪數與任務品質，他說結果「我們看到那裡有很小的退步，這對我們的留存和使用者轉換都沒有影響」（[40:05](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2405s)）。

他的結論有保留：同意 Bill 說的大廠需要解大問題，但他認為大多數日常任務，不管是個人助理還是公司流程，現在的小模型多數時候已經能處理（[40:22](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2422s)）。**兩人說的都是日常任務夠用，沒有說前沿模型沒用**；Peter 談的是他說的自行部署模型，沒有談本機。

收尾時，主持人把 Bill 說成會交出和 Luna 一樣好的本機 AI，連兩年都不用等（[46:07](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2767s)）。Bill 又修正一次：他認為兩年內大約 100 億參數的模型能達到 Luna 的能力，而且就在手機上（[46:27](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2787s)）。主持人最後提到前沿模型的報酬遞減，說下週三看這場「2 兆美元的 IPO 路演」（[46:50](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2810s)）會很有意思。傳聞和金額都是他說的。

## 砍功能，以及使用者要看多少過程

主持人說最後一題要問 Peng：他在 Elon Musk 的公司學到什麼，Musk 是講第一性原理的人（[40:53](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2453s)）。第一性原理是從最基本的事實往上推，不靠類比。Peng 說他最大的收穫正是這個（[41:21](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2481s)）：做一件事，不要只因為大家都在做。他說團隊的出貨文化好，產品上線前砍掉大量功能，到現在還在不斷移除功能、重想問題該怎麼界定（[41:34](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2494s)）。

他舉的例子是 agent 用來做事的那台電腦。剛上線時，看 agent 在自己的電腦上一步步完成任務，是很神奇的時刻；但長期來看，電腦只是 agent 能用的工具之一（[41:51](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2511s)）。他問：這樣做是把人拉回工作，還是把人從工作中抽離、讓他們委派出去？他的答案是「不需要一直盯著那台小電腦看」（[42:16](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2536s)），所以稍微淡化了它。

主持人問，這樣跳得太前面，人們會不會一時消化不了（[42:30](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2550s)）？Peng 說使用者研究的結果違反直覺。他猜多數人以為資訊給得越多，使用者越有信心，但「人們不需要看到每一件事」（[42:58](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2578s)），只需要能信任 agent、建立信心。他說這是微妙的平衡（[43:10](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2590s)）。

照他的說法，適當的量大概是讓使用者知道 agent 在做事、方向正確。**送出提示詞那一刻，介面要幫人決定該等結果，還是先去做別的事**。所以他們做了一個會動的擬人化虛擬形象，讓人知道 bot 在做什麼，沒有再加一個狀態指示燈（[43:49](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2629s)）。

主持人把這段聽成人們不想看每一步（[44:11](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2651s)），Peng 說要看情況（[44:18](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2658s)）：專業開發者在 IDE（寫程式用的整合開發環境）裡工作，這些資訊幾乎都有用；只想把文件轉成另一種格式的知識工作者，只要知道方向對、怎麼避免出錯。

Joey 接著說 Harvey 的情況很像：一開始把所有思考軌跡和引用出處都顯示出來，再追蹤使用者怎麼點開，看律師是不是在檢查 agent 有沒有照律師的方式思考（[44:49](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2689s)）。模型變好、信任提高後，律師少點開中間步驟，反而更放心把產出的文件匯出分享。

> 重點：Joey 說 Harvey 主要的 agent 介面大概每 3 個月就會改一次，因為人們越來越信任 agent，「昨天行得通的產品今天就行不通了」（[45:33](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2733s)）。

## 四個答案放在一起看

以下是本文的整理，不是台上的結論。

![本文整理的分層圖。由上到下：組織與信任（Joey：信任與耐心）、產品介面（Peng：人還在迴圈裡）、harness 與基礎設施（Peter：雲端的底層要重做）、模型（Bill：本機的記憶體與算力）。](images/fig-layers-zh.svg)
*四個答案是與談人在台上說的；分成四層是本文的整理，不是排名，台上沒有人這樣分。不是影片畫面。*

把 agent 由下往上拆成模型、harness 與基礎設施、產品介面、組織與信任四層，四位來賓的第一個答案各落在一層：Bill 談模型在有限的記憶體裡跑不跑得動，Peter 談 agent 在雲端穩不穩，Peng 談介面讓不讓人放手，Joey 談客戶肯不肯交出資料。

有幾處在講同一件事：信任怎麼建立。Joey 說客戶的信任是一步步給出來的；Peng 說使用者需要能信任 agent，不需要看到每個細節，Joey 也說使用者越來越少點開中間步驟。Joey 的隱私和 Bill 的資料不外送，問的都是資料在誰手上，只是 Joey 靠服務承諾，Bill 想靠把模型留在本機。

也有張力。Peter 認為雲端 agent 的基礎設施得從底層重做（他主張交給做基礎設施的公司），Bill 預期很多 agent 任務可以在本機算完。兩人都說小模型日常夠用，但 Bill 談的是能力水準，Peter 談的是自家流量，兩邊都是自述。

主持人在收尾說 Joey 講的瓶頸是信任，不是 harness、記憶或上下文（[46:00](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2760s)）。這是主持人的歸納；**Peter 和 Bill 都沒有說他們談的那幾層已經不是問題。**

主持人最後說，他 2020 年夏天和矽谷101 的主播泓君錄 podcast（[第 23 集](https://sv101.fireside.fm/23)，節目頁以他的中文名[徐皞](https://www.36kr.com/p/1721979142145)列為嘉賓）時，就主張 GPT 技術會改變人類的軌跡（[47:08](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2828s)）；他說未來五年 AI 會帶來很大的改變（[48:05](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2885s)），相信大家會看到大量的數位員工與個人助理，不管是不是來自他自家的 Norton（[48:14](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2894s)）。

## 可以馬上做的事

多數出自台上某人的說法；標明本文的建議者，是本文延伸。

### 做 agent 產品的工程師與設計師

1. **先用自己的產品做日常工作，記下卡住的地方**。出處：Joey 的說法。
2. 設計介面前，先看使用者做的是哪一類工作：專業開發者幾乎每一步資訊都有用，只想把文件轉成另一種格式的人，只要知道方向對、怎麼避免出錯。出處：Peng 的說法。
3. 換模型時，盯著完成任務的輪數與品質，再看留存和使用者轉換。出處：Peter 的做法。

### 帶團隊導入 AI 的主管

1. 不要只給工程師 AI 工具；只改一個職能，瓶頸會跑到 PM 和設計。出處：Peter 的說法。
2. 列出一件工作從需求到上線會經過哪些角色，讓每個角色都試用 agent，包括非技術背景的同事。出處：本文的建議，參考主持人說的行銷長例子。
3. 應用層的公司先用現成的 agent 基礎設施，人力放在領域知識上。出處：Peter 的建議；他自己賣基礎設施，選型時多比較幾家是本文的建議。

### 一般知識工作者

1. 交辦 agent 時，目標由你來定，並寫清楚怎樣的結果可以接受。出處：Peng 認為 AI 擅長執行、不太擅長設定目標；寫清楚可接受的結果是本文的建議。
2. 授權從小額開始，再慢慢放寬。出處：Joey 舉的個人助理例子（5 美元、100 美元、1,000 美元）。
3. 要交出敏感資料前，先讀服務的官方安全頁怎麼寫，不只聽口頭說法。出處：本文的建議。

延伸閱讀：想先弄懂 harness，可以讀本專案的 [AI harness 入門](https://lushinshang.github.io/ai_harness_crash_course/)；想看 agent 長時間在背景工作的樣子，可以讀 [CS146S 常駐 agent 講座](https://lushinshang.github.io/cs146s-always-on-agents/)。

## 與談人說法與公開紀錄的落差

以下 8 項，都是拿台上的說法對照公開紀錄。

1. Peter 說模型能力的大變化是今年初、他想是從 Opus 4.5 開始（[27:49](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1669s)）；Opus 4.5 是 2025 年 11 月 24 日發布的（[Anthropic](https://www.anthropic.com/news/claude-opus-4-5)），和他說的今年初只差一兩個月。
2. Bill 說和 Qualcomm 展示的是 300 多億參數的模型（[06:36](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=396s)）；Qualcomm 的文章沒寫參數量，Pokee 官網目前列出的型號是 Pokee-Isaac 28B，也就是 280 億參數（[pokee.ai](https://pokee.ai/)）。
3. Bill 說用 Pokee，AI PC 上的上下文能到 200K token（[07:56](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=476s)），和 Qualcomm 文章寫的裝置上可維持數十萬 token 上下文同一量級（[Qualcomm](https://www.qualcomm.com/news/onq/2026/08/agentic-ai-apps-snapdragon-x-series)）。他說的 AI PC 速度（預填充每秒超過 1,000 token、解碼每秒 20 token）和資料中心大約 5 倍的吞吐量，Pokee 的技術報告裡沒有；報告只列了單張 B200 GPU 上的速度，並寫明各晶片的數字要等硬體廠商同意才公布（[技術報告](https://pokee.ai/research/pokee-isaac-28b.pdf)）。
4. Bill 說 2026 年 AI PC 約 1.43 億台、明年 1.65 億台、成長不到 20%（[33:54](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2034s)）。1.43 億對得上 Gartner 2025 年 8 月對 2026 年的預測（[Gartner 新聞稿（cxotoday 轉載）](https://cxotoday.com/press-release/gartner-says-ai-pcs-will-represent-31-of-worldwide-pc-market-by-the-end-of-2025/)）；**1.65 億沒有出處**，最接近的是 IDC 2024 年預測 2027 年超過 1.67 億台（[IDC](https://www.idc.com/resource-center/press-releases/idc-forecasts-artificial-intelligence-pcs-to-account-for-nearly-60-of-all-pc-shipments-by-2027/)）；Gartner 2026 年 2 月說 AI PC 採用到 2027 年都會放緩，方向和他說的成長有限相符（[Gartner](https://gcom.pdo.aws.gartner.com/en/newsroom/press-releases/2026-02-26-gartner-says-surging-memory-costs-will-reduce-global-pc-and-smartphone-shipments-in-2026)）。
5. Bill 說下週會發部落格談記憶效率提高 10 倍的研究（[37:18](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2238s)）；截至 2026 年 11 月 29 日，Pokee 官網沒有這篇文章（[pokee.ai](https://pokee.ai/)）。
6. Grok Bot 多快做出來：主持人說的是傳聞，四週、或許最多三到五人（[17:23](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1043s)）；Lenny's Newsletter 訪問參與孵化並做出 Grok Bot 的 Roman Ugarte，簡介寫的是四週做出內部版、再三週公開上線，人數沒有公開說法（[Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-we-built-grok-bot-in-a-month)）。
7. Joey 說 Harvey 不記錄任何客戶資訊（[21:00](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=1260s)）；Harvey 安全頁寫的是不拿客戶資料訓練模型、要求模型供應商零資料保留、客戶可自訂保留期限，沒有不記錄的字句（[Harvey](https://www.harvey.ai/security)）。
8. 主持人說傳聞一家前沿實驗室下週三路演、是 2 兆美元的 IPO（[38:11](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2291s)、[46:50](https://www.youtube.com/watch?v=8Q1FQcOBTfY&t=2810s)），他沒說是哪一家。本文推斷他指的是後來走到路演的 Anthropic：大會在 10 月 10 日，Anthropic 在 10 月 26 日送件（[Anthropic](https://www.anthropic.com/news/s1-sec)）、11 月 10 日週二開始路演（[Anthropic](https://www.anthropic.com/news/roadshow-launch)）、11 月 18 日定價每股 83 美元（[Anthropic](https://www.anthropic.com/news/anthropic-prices-initial-public-offering)）。路演日期和他說的下週三差了約四週，三篇公告也都沒寫估值，所以這只是推斷。

## 讀這場圓桌要記得的限制

- 影片由 Norton Neo 頻道上傳，那是主持人任職的 Gen 旗下產品，他在台上也介紹了 Norton Neo 與 Norton Family Assistant（[Gen](https://newsroom.gendigital.com/2026-06-04-Norton-Introduces-Family-Assistant,-the-Secure-AI-Agent-Built-to-Help-Families-Manage-the-Chaos-of-Modern-Parenting-in-the-Digital-Age)）。
- 四位來賓各自代表自家產品，**數字多是自述**。Bill 認為大廠不做小模型在某種程度上是商業模式使然，而他自己就做小模型，Qualcomm 也是 Pokee 的投資人（[GeekWire](https://www.geekwire.com/2025/point72-ventures-leads-12m-seed-round-for-a-new-ai-agent-startup-founded-by-ex-meta-manager/)）；Peter 建議應用層公司別自建基礎設施，他的公司就賣這個。
- 全場圓桌約 48 分鐘，每人只講了幾分鐘，很多說法是經驗談，沒有附方法或資料。
- 英文字幕是 YouTube 機器產生的，只經過一路 AI 聽音校對，沒有人工逐句校對；每句話是誰說的，也是 AI 依線索標註的。
- 同場另有[矽谷101 頻道的中文字幕版](https://www.youtube.com/watch?v=1Ogy04Rv7Wg)，兩版剪輯長度不同；本文的時間一律指 Norton Neo 版。
- 資料截至 2026 年 11 月 29 日。

## 製作說明：這篇導讀由 AI 模型完成

本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。整體流程由 Claude Fable 5.2 統籌，各步驟的分工如下：

- 聽音校對：英文字幕是 YouTube 機器字幕，由 agy 的 Gemini 4 Hydrogen 聆聽全片（單一路），主控逐筆裁決 441 筆差異、採用 165 筆。聽法有疑問的句子，本文只轉述、不當直接引言。
- 說話者：agy 的 Gemini 3.8 Flash 看畫面記下人名條與說話者，Claude Sonnet 依字幕換人記號、聽音紀錄與上下文逐句標註。
- 翻譯：逐句中文由 agy 的 Gemini 3.8 Flash 翻譯，五個 Claude Sonnet agent 平行逐章修詞，Claude Opus 5.5 統一審查全部 534 句。
- 查證：由 Claude 這一方查核（七位 Claude Sonnet agent 分頭查），主控 Claude Fable 5.2 回到官方頁面逐項複核；提案階段另用 codex（gpt-5.6-sol）查過一輪，只當線索。寫成確定語氣的名稱、日期、數字，都以主控實際開到的頁面為準，來源等級標在來源清單；定稿後另由一個 Claude Sonnet agent 把文中的外部連結逐一重新打開核對；只有台上口述的，寫成他說。
- 背景框架：分層的整理參考 Claude Sonnet 寫的備忘。
- 撰稿：Claude Opus 5.5 依逐句稿、說話者標註與查證紀錄撰寫。
- 審稿：兩位獨立審稿，Claude Opus 5.5 查事實與歸屬（逐一核對初稿 116 個時間戳的說話者與 24 處引言；定稿是 124 個時間戳、24 處引言），Claude Sonnet 查可讀性。
- 修稿與潤稿：Claude Opus 5.5 依審稿意見修稿，並依總編輯準則潤稿、標示重點；之後另有一輪終審與一輪對定稿的事實查核（Claude）。發布後再由 Claude Opus 5.5 依總編輯準則獨立潤稿一輪，只改讀感。
- 圖片：封面由 codex 的生圖模型繪製（含圖上的文字），圖上 9 段文字由主控逐字核對，並請 agy 的 Gemini 3.8 Flash 讀圖比對，兩張都與清單相符；其餘 5 組圖是 SVG，由 Claude Sonnet 寫程式產生。都是示意圖，不是影片畫面。
- 限制：沒有人工逐句校稿；英文字幕只有一路 AI 聽音，每句話是誰說的也是 AI 依線索推斷的。

完整中文譯本見[全文譯本](translation-zh.html)，中英對照可用[字幕同步播放器](player.html)。

## 來源清單

- Neo Show @ Valley101 - Agent War: What's Really Holding AI Agents Back?，Norton Neo，2026-10-26 上傳，第一手：[https://www.youtube.com/watch?v=8Q1FQcOBTfY](https://www.youtube.com/watch?v=8Q1FQcOBTfY)
- 同場圓桌的中文字幕版，矽谷101，2026-11-28 上傳，第一手：[YouTube（矽谷101 頻道）](https://www.youtube.com/watch?v=1Ogy04Rv7Wg)
- Alignment 2026 Event Agenda，矽谷101，2026-10-10 至 11 日，官方：[https://sv101.net/event-agenda.html](https://sv101.net/event-agenda.html)
- Alignment 2026 大會官網，矽谷101，2026-10-10 至 11 日，官方：[https://www.sv101.net/](https://www.sv101.net/)
- Norton Neo 全球免費上線新聞稿（Howie Xu 職稱），Gen，2025-12-02，官方：[https://newsroom.gendigital.com/2025-12-02-Norton-Neo,-The-Worlds-First-Safe-AI-Native-Browser,-Now-Available-for-Free-Worldwide](https://newsroom.gendigital.com/2025-12-02-Norton-Neo,-The-Worlds-First-Safe-AI-Native-Browser,-Now-Available-for-Free-Worldwide)
- Howie Xu 作者頁，Zscaler，日期未標，前雇主：[https://www.zscaler.com/author/hxu](https://www.zscaler.com/author/hxu)
- Norton Introduces Family Assistant，Gen，2026-06-04，官方：[https://newsroom.gendigital.com/2026-06-04-Norton-Introduces-Family-Assistant,-the-Secure-AI-Agent-Built-to-Help-Families-Manage-the-Chaos-of-Modern-Parenting-in-the-Digital-Age](https://newsroom.gendigital.com/2026-06-04-Norton-Introduces-Family-Assistant,-the-Secure-AI-Agent-Built-to-Help-Families-Manage-the-Chaos-of-Modern-Parenting-in-the-Digital-Age)
- CREAO Careers，CREAO，日期未標，官方：[https://careers.creao.ai/](https://careers.creao.ai/)
- Pokee AI 種子輪報導（介紹 Zheqing (Bill) Zhu），GeekWire，2025，媒體：[https://www.geekwire.com/2025/point72-ventures-leads-12m-seed-round-for-a-new-ai-agent-startup-founded-by-ex-meta-manager/](https://www.geekwire.com/2025/point72-ventures-leads-12m-seed-round-for-a-new-ai-agent-startup-founded-by-ex-meta-manager/)
- Joey Wang 作者頁，Harvey，日期未標，官方：[https://www.harvey.ai/blog/author/joey-wang](https://www.harvey.ai/blog/author/joey-wang)
- How I AI：兩位 SpaceXAI 設計師的工作流程，Lenny's Newsletter，2026-09-14，媒體：[https://www.lennysnewsletter.com/p/how-i-ai-how-two-spacexai-designers](https://www.lennysnewsletter.com/p/how-i-ai-how-two-spacexai-designers)
- Grok Bot，SpaceX Super Intelligence LLC，日期未標，官方：[https://x.ai/bot](https://x.ai/bot)
- Pokee AI 首頁（Pokee-Isaac 28B），Pokee AI，日期未標，官方：[https://pokee.ai/](https://pokee.ai/)
- Pokee-Isaac 28B 技術報告，Pokee AI，日期未標，官方：[https://pokee.ai/research/pokee-isaac-28b.pdf](https://pokee.ai/research/pokee-isaac-28b.pdf)
- Snapdragon X 系列 PC 上的 agent 應用（OnQ 部落格），Qualcomm，2026-08-06，官方：[https://www.qualcomm.com/news/onq/2026/08/agentic-ai-apps-snapdragon-x-series](https://www.qualcomm.com/news/onq/2026/08/agentic-ai-apps-snapdragon-x-series)
- SOUL.md personality guide，OpenClaw，日期未標，官方：[https://docs.openclaw.ai/concepts/soul](https://docs.openclaw.ai/concepts/soul)
- GPT-5.6，OpenAI，2026-07-09，官方：[https://openai.com/index/gpt-5-6/](https://openai.com/index/gpt-5-6/)
- Open models lag state-of-the-art closed models by 4 months，Epoch AI，2026-05-29，研究機構：[https://epoch.ai/data-insights/open-closed-eci-gap](https://epoch.ai/data-insights/open-closed-eci-gap)
- 2026 AI Index Report: Technical Performance，Stanford HAI，2026，研究機構：[https://hai.stanford.edu/ai-index/2026-ai-index-report/technical-performance](https://hai.stanford.edu/ai-index/2026-ai-index-report/technical-performance)
- Grok Bot 團隊訪談（Peng Zheng、Lauren Tan），Behind the Craft with Peter Yang，2026-09-27，媒體：[https://creatoreconomy.so/p/grok-bot-team-14-best-bots-peng-zheng-lauren-tan](https://creatoreconomy.so/p/grok-bot-team-14-best-bots-peng-zheng-lauren-tan)
- Roman Ugarte 談 Grok Bot 一個月做出來（公開簡介），Lenny's Newsletter，2026-09-08，媒體：[https://www.lennysnewsletter.com/p/how-we-built-grok-bot-in-a-month](https://www.lennysnewsletter.com/p/how-we-built-grok-bot-in-a-month)
- Instinct 創辦人 Noah Shinn 報導，Fortune，2026-09-30，媒體：[https://fortune.com/2026/09/30/noah-shinn-instinct-ai-assistant-meta-muse-alexandr-wang-tech-series-c-ai-agent-mark-zuckerberg/](https://fortune.com/2026/09/30/noah-shinn-instinct-ai-assistant-meta-muse-alexandr-wang-tech-series-c-ai-agent-mark-zuckerberg/)
- Claude Opus 4.5 發布文，Anthropic，2025-11-24，官方：[https://www.anthropic.com/news/claude-opus-4-5](https://www.anthropic.com/news/claude-opus-4-5)
- AI PC 出貨預測新聞稿（cxotoday 全文轉載），Gartner，2025-08，官方新聞稿的轉載：[https://cxotoday.com/press-release/gartner-says-ai-pcs-will-represent-31-of-worldwide-pc-market-by-the-end-of-2025/](https://cxotoday.com/press-release/gartner-says-ai-pcs-will-represent-31-of-worldwide-pc-market-by-the-end-of-2025/)
- 記憶體漲價與 2026 年 PC 出貨新聞稿，Gartner，2026-02-26，官方：[https://gcom.pdo.aws.gartner.com/en/newsroom/press-releases/2026-02-26-gartner-says-surging-memory-costs-will-reduce-global-pc-and-smartphone-shipments-in-2026](https://gcom.pdo.aws.gartner.com/en/newsroom/press-releases/2026-02-26-gartner-says-surging-memory-costs-will-reduce-global-pc-and-smartphone-shipments-in-2026)
- AI PC 出貨預測新聞稿，IDC，2024-02-07，官方：[https://www.idc.com/resource-center/press-releases/idc-forecasts-artificial-intelligence-pcs-to-account-for-nearly-60-of-all-pc-shipments-by-2027/](https://www.idc.com/resource-center/press-releases/idc-forecasts-artificial-intelligence-pcs-to-account-for-nearly-60-of-all-pc-shipments-by-2027/)
- Security，Harvey，日期未標，官方：[https://www.harvey.ai/security](https://www.harvey.ai/security)
- Anthropic S-1 公告，Anthropic，2026-10-26，官方：[https://www.anthropic.com/news/s1-sec](https://www.anthropic.com/news/s1-sec)
- Anthropic 路演公告，Anthropic，2026-11-10，官方：[https://www.anthropic.com/news/roadshow-launch](https://www.anthropic.com/news/roadshow-launch)
- Anthropic IPO 定價公告，Anthropic，2026-11-18，官方：[https://www.anthropic.com/news/anthropic-prices-initial-public-offering](https://www.anthropic.com/news/anthropic-prices-initial-public-offering)
- 矽谷101 第 23 集〈人工智能又一里程碑式突破，GPT-3红了〉，矽谷101，2020-07-24，官方：[https://sv101.fireside.fm/23](https://sv101.fireside.fm/23)
- 〈关于企业级服务投资，你应该找不到比这更好的干货了〉（文中寫「徐皞(Howie Xu)」），36氪轉載，2017-11-06，媒體：[https://www.36kr.com/p/1721979142145](https://www.36kr.com/p/1721979142145)
- 延伸閱讀：Grok Bot 團隊談怎麼做產品，本專案：[https://lushinshang.github.io/grok-bot-lightcone/](https://lushinshang.github.io/grok-bot-lightcone/)
- 延伸閱讀：Grok Bot 工程師 Lauren Tan 的問答，本專案：[https://lushinshang.github.io/grok-bot-qa-lauren-tan/](https://lushinshang.github.io/grok-bot-qa-lauren-tan/)
- 延伸閱讀：AI harness 入門，本專案：[https://lushinshang.github.io/ai_harness_crash_course/](https://lushinshang.github.io/ai_harness_crash_course/)
- 延伸閱讀：CS146S 常駐 agent 講座，本專案：[https://lushinshang.github.io/cs146s-always-on-agents/](https://lushinshang.github.io/cs146s-always-on-agents/)
