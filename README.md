# 鄧羽翔 · Lance Deng

**AI 架構師 · 後端 / 全端工程師** · 13 年資歷 · C# / .NET 主力 · TypeScript 全端 · 新北市，可遠端

[GitHub](https://github.com/lanceden) / [Flutter 教學筆記](https://github.com/lanceden/flutter_demo)

---

## About

13 年軟體開發經驗。前 8 年在人壽與證券業做「錢不能錯」的系統：7x24 網路投保、金流即時繳費、每日帳務報表，以及金管會等級的資安檢核。這段經歷讓我習慣先想清楚「出錯的時候怎麼辦」，再寫功能。

這幾年我把重心轉向 AI 架構。在證券業時研究並導入 Agent 開發；現在做守跡，把 AI 用在登入稽核：由 AI 找出可疑的登入，並附上判斷依據的紀錄，讓人可以自己驗證。我關心的是 AI 放進正式系統之後，結果怎麼被檢查、出錯怎麼收尾、資料怎麼不外流。

做過幾個 AI 系統之後，我整理出自己設計時的幾條原則：

- **AI 做分診，不做最後判斷**：先由確定的規則和每個帳號平常的行為抓出異常，AI 負責整理證據、過濾誤報、回答稽核人員的提問。高風險的規則 AI 不能壓下；AI 逾時或失敗時，系統照規則通知，不會因此漏報。
- **每句結論都要有證據**：AI 只能用唯讀權限查資料，核心紀錄寫入後不能修改或刪除；AI 報告裡的每項事實都要引用實際查到的紀錄編號，引用不存在的紀錄會被擋下。外部傳進來的文字一律當作不可信，防止 Prompt Injection。
- **模型可以換，資料可以不出門**：系統不綁單一廠商，Claude、OpenAI、Gemini 和地端模型（vLLM / Ollama）可以在後台直接切換；資料敏感的客戶可以全部跑在自己的機器上。
- **先有評估，才上線**：用合成資料和多組隨機種子比較「只用規則」、「規則加 AI」、「雲端模型和地端小模型」的結果，每次調整都留下跑分紀錄，不靠感覺調 Prompt。
- **用 AI 改造開發流程**：在一套 3 萬多個 symbol、5,400 多次 commit 的管理系統（.NET 10 + Nuxt 4 + PostgreSQL，部署在 GCP）裡，導入 Claude Code / Codex 多 Agent 協作：改程式前先用程式碼知識圖譜做影響分析，用 MCP 串接資料庫與瀏覽器做自動驗證，並把工程規範寫成 Agent 讀得懂、也會照做的開發守則。用起來成本大於效益的 AI 工具，我也會直接退役。

支撐這件事的底子是 C# / .NET 與 TypeScript 全端、金流與帳務、CI/CD，以及 iOS / Android App 的打包與上架。

## 守跡 · AI 登入稽核

別人拿到帳號密碼登入，系統通常看不出來。

守跡會比對每個帳號平常的登入習慣，出現不一樣的登入就通知你，並附上它是看了哪幾筆紀錄才這樣判斷。分析在你自己的瀏覽器裡進行，紀錄不會上傳。

[官網](https://shouji.mruixin.com/) / [示範後台](https://shouji.mruixin.com/sample/) / [免費健檢範例報告](https://shouji.mruixin.com/sample/health-check-report.html)

## EchoSub · 地端 AI 雙語字幕

[GitHub](https://github.com/lanceden/EchoSub)

我自己從零設計、開發的 AI 產品。貼上 YouTube 連結或拖進本機影片，就能在自己電腦上產生可點擊、可搜尋的雙語字幕。

- **語音辨識**：影片有字幕就直接抓；沒有字幕就改用 faster-whisper（large-v3-turbo）辨識。在 RTX 5070 Ti 筆電上實測，處理速度是影片長度的 19 倍（43 秒語音 2.25 秒完成）。
- **翻得通順的做法**：先把 YouTube 零碎的字幕片段合併成完整句子；翻每一句時帶入前後句當上下文，並支援自訂詞彙表，讓專有名詞前後一致；最後用 OpenCC 轉成台灣慣用詞。
- **模型隨時換**：地端預設用騰訊 HY-MT1.5-1.8B 翻譯專用模型，也可以在介面上直接切到 OpenAI、Claude、Gemini 或本機 Ollama，不用重啟。翻譯專用模型和通用 LLM 各用一套 Prompt。
- **GPU 資源規劃**：翻譯模型約佔 4 GB VRAM，平均每句 1.2 秒；語音模型要用時才載入，平常不佔顯存。沒有獨顯的電腦可以改用 Ollama 量化模型或雲端 API。
- **中斷可以接著翻**：字幕一句一句串流回來，每翻完一句就存進 SQLite。取消、出錯或程式重啟後，從中斷的那一句繼續，不重跑語音辨識，也不重翻已完成的句子。
- **三種用法**：Electron 桌面版（點兩下就能用，背景自動管理 Python 後端，本機大檔不用上傳）、Next.js 網頁版（同步高亮、點句跳轉、中英搜尋、匯出 SRT）、Chrome / Edge 擴充套件（字幕直接疊在 YouTube、Bilibili 等網站上）。
- **技術**：Python / FastAPI、faster-whisper、Hugging Face Transformers、SQLite、Electron、Next.js 16、Manifest V3、FFmpeg、pytest + GitHub Actions CI

## Seamless Wallet · 單一錢包與老虎機

[GitHub](https://github.com/lanceden/seamless-wallet-demo) / [Cocos 前端](https://github.com/lanceden/slot-cocos-client)

模擬遊戲平台的單一錢包服務：遊戲商在玩家下注、派彩、取消時，用 HMAC 簽章呼叫錢包 API，錢包負責扣款、入帳、帳變紀錄與每日對帳。重點是**不超扣、不重複扣款、能處理重送、逾時和亂序，帳要對得起來**。這延續了我在人壽業做金流時「錢不能錯」的習慣。

- **不超扣**：判斷餘額和扣款寫在同一條 SQL（條件式 UPDATE），由資料庫保證原子性，`CHECK (balance >= 0)` 當最後防線。1,000 個連線同時搶同一個錢包，剛好 100 筆成功、900 筆餘額不足，餘額剛好歸零。
- **不重複扣款**：交易編號加唯一索引，再加 advisory lock；重送時直接回傳第一次的結果，連「餘額不足」這種失敗結果也一樣。50 個連線同時送同一筆交易，只留下 1 筆帳變，50 個回應完全相同。
- **亂序**：取消比下注先到，就先留下一筆「已取消」紀錄，之後到的下注會被拒絕；規格沒寫到的「下注和取消同時到」競態也找出來修掉，用 25 輪併發測試和 mutation testing 驗證。
- **金額精度**：金額一律用整數「分」存，全系統沒有浮點數。
- **帳務不變式**：每個玩家的餘額必須等於所有成功帳變的加總；每個整合測試結束、對帳時都會檢查，也可以隨時查詢。
- **壓測與故障測試**：k6 測得約 **2,959 TPS**，下注 P95 72.6 ms，錯誤率 0%。跑到一半直接 kill API 或重啟 PostgreSQL，遊戲商重送後對帳仍然 0 差異，沒有重複扣款，也沒有遺失帳務。
- **老虎機遊戲商**：5×3、10 線老虎機的數學模型與 RTP 模擬器（設定 RTP 95.995%，1,000 萬局模擬 95.981%）；結果完全由伺服器決定，補派彩 Worker 確保玩家贏的錢不會因為網路問題消失。錢包停機 40 秒的故障測試中，0 局卡住、餘額零誤差；前端用 Cocos Creator 3.8，支援斷線後重播上一局。
- **技術**：.NET 10 Minimal API、Dapper、PostgreSQL 16、Docker Compose、xUnit + Testcontainers、k6、Cocos Creator

## 核心能力

| 領域 | 內容 |
| --- | --- |
| AI 應用架構 | LLM 分診與自然語言調查、Agent 工具設計、證據引用驗證、防 Prompt Injection、多模型切換與每月用量控管 |
| 地端 AI 與評估 | vLLM / Ollama / Transformers 地端部署、Embedding 相似案例比對、Whisper 語音辨識、合成資料評估與模型比較 |
| AI 輔助開發 | Claude Code / Codex 多 Agent 協作、MCP 串接資料庫與瀏覽器、程式碼知識圖譜影響分析、Agent 開發守則 |
| 金流與帳務 | 串接全繳網、綠界、EDDA 授權扣款；處理付款 callback、交易狀態同步與每日對帳報表 |
| 7x24 交易與部署 | 維運不可中斷的網路投保服務；CI/CD 部署自動化 80%，失敗即時通知並自動回滾 |
| 營運後台與報表 | 會員查詢、權限分級、批次與排程報表、匯出下載 |
| 資安 | 技術小組每月審視弱點，修補 30+ 項漏洞，掃描結果修正至零風險 |
| TypeScript 全端 | NestJS + Next.js + Prisma 全 TypeScript 專案，以及 Nuxt 3 / Vue 前端 |
| App 打包與上架 | 原生 iOS / Android App 的打包、簽章、App Store / Google Play 上架與版本更新 |

## 技術棧

- **AI**：Claude API、OpenAI、Gemini、vLLM、Ollama、Hugging Face Transformers、faster-whisper、Embedding、MCP、Claude Code
- **後端**：C#、ASP.NET Core / .NET 6–10、Web API、Python / FastAPI
- **TypeScript**：NestJS、Next.js、Nuxt 3、Vue.js、React、Node.js、Prisma
- **資料庫**：MS SQL、MySQL、PostgreSQL、Entity Framework、T-SQL / Stored Procedure
- **App**：Swift、Kotlin、Flutter、WebView / H5 混合開發
- **DevOps**：Azure DevOps CI/CD、Docker、Linux、Windows Server、VMware

## 經歷

| 期間 | 內容 |
| --- | --- |
| 2026 – 至今 | 守跡（AI 登入稽核）產品創始人：設計「規則偵測 → 行為偏離 → AI 分診 → 自然語言調查」架構；AI 結論必須引用實際紀錄，支援 Claude / OpenAI / 地端模型切換，並建立合成資料評估流程 |
| 2026/10 – 至今 | 自由接案：以 C# .NET API + Vue / Nuxt 開發管理後台；以 NestJS + Next.js + Prisma / PostgreSQL 開發營運後台；導入 Claude Code / Codex 多 Agent 開發流程與 MCP 自動驗證 |
| 2023/3 – 2026/10 | 證券業數位服務組：證券 App 的 WebView 系統開發，導入 Nuxt 3 與 .NET Core 汰換舊技術棧，研究並導入 Agent 開發 |
| 2016/7 – 2023/2 | 人壽業數位資訊部：7x24 網路投保、金流串接、CI/CD、原生 App 維護與上架，管理 5–8 人 |
| 2012/7 – 2016/7 | 遊戲開發公司資訊部：ASP.NET 內部系統、SQL Server / MySQL、Windows Server 與虛擬化維運 |

## 專案亮點

| 專案 | 期間 | 內容 |
| --- | --- | --- |
| 新光人壽網路投保 | 2016/7 – 2019/6 | 全繳網即時繳費串接；EDDA 授權扣款認證；每日自動報表、行銷活動頁 |
| 新光人壽 VIP App | 2019/6 – 2020/6 | 獨立維護原生 iOS / Android App；C# Web API 與 WebView 頁面開發；App 打包、上架與管理 |
| JX 健身 App | 2019/9 – 2021/12 | 兩個月內從零建置並上架；規劃架構與資料庫；串接綠界金流；iOS / Android 維護、C# Web API、Vue WebView；Google Play / App Store 上架與版本更新 |
| LINE 官方帳號會員系統 | 2022/3 – 2022/12 | LIFF v2 會員功能，減少填寫流程；管理後台：會員查詢、報表下載 |

## 講師經歷

新光人壽內部講師，為公司內部工程師開設全端與 App 開發課程。

| 課程 | 年份 | 內容 |
| --- | --- | --- |
| [ASP.NET MVC + Vue 全端實作](https://github.com/lanceden/MyMVC) | 2017 | 從空白專案一步步建出 MVC：路由、自訂 ViewEngine 與 ControllerFactory、HtmlHelper 擴充方法、委派（Action / Predicate / Func）、ADO.NET CRUD 與 Repository 分層；前端用 Vue + Vue Router + axios 做 SPA。每堂課附講義與回家作業 |
| [Flutter 跨平台 App 開發](https://github.com/lanceden/flutter_demo) | 2021 | Flutter 安裝與常見錯誤排除、有狀態與無狀態 Widget、頁面佈局、Dio 串接 API、JSON 轉 Dart 模型，以及用 Xcode、Android Studio 建置、簽章與打包；同場搭配 [Vue 課程範例](https://github.com/lanceden/vuecli-demo) |

## 學歷

國立台灣海洋大學 運輸與航海科學系
