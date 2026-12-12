# 鄧羽翔 · Lance Deng

**AI 架構師 · 後端 / 全端工程師** · 13 年資歷 · C# / .NET 主力 · TypeScript 全端 · 新北市，可遠端

[GitHub](https://github.com/lanceden) / [守跡官網](https://shouji.mruixin.com/) / [EchoSub](https://github.com/lanceden/EchoSub)

---

## About

13 年軟體開發經驗，前 8 年在人壽與證券業做「錢不能錯」的系統：7x24 網路投保、金流即時繳費、每日帳務報表與金管會等級資安檢核。這讓我習慣先想清楚「出錯的時候怎麼辦」，再寫功能。

這幾年我把重心轉向 AI 架構，關心的是 AI 放進正式系統之後，結果怎麼被檢查、出錯怎麼收尾、資料怎麼不外流。我設計 AI 系統的原則：

- **AI 做分診，不做最後判斷**：規則先抓異常，AI 整理證據、過濾誤報；AI 失敗時照規則通知，不漏報。
- **每句結論都要有證據**：AI 只有唯讀權限，報告裡的事實必須引用真實紀錄編號，並防範 Prompt Injection。
- **模型可以換，資料可以不出門**：Claude、OpenAI、Gemini 與地端模型（vLLM / Ollama）可即時切換。
- **先有評估，才上線**：用合成資料比較規則、雲端模型與地端模型，調整都留跑分紀錄。
- **用 AI 改造開發流程**：在 3 萬多個 symbol 的管理系統導入 Claude Code / Codex 多 Agent 協作、知識圖譜影響分析與 MCP 自動驗證。

## 經歷

| 期間 | 內容 |
| --- | --- |
| 2026 – 至今 | **守跡（AI 登入稽核）產品創始人**：設計「規則偵測 → 行為偏離 → AI 分診 → 自然語言調查」架構；免費健檢以 WebAssembly 在瀏覽器端分析、資料不上傳；正式產品可切換地端或雲端模型，AI 結論必須引用實際紀錄，並建立合成資料評估流程 |
| 2026/10 – 至今 | **自由接案**：C# .NET API + Vue / Nuxt 管理後台；NestJS + Next.js + Prisma / PostgreSQL 營運後台；導入多 Agent 開發流程與 MCP 自動驗證 |
| 2023/3 – 2026/10 | **證券業數位服務組**：證券 App 的 WebView 系統開發，導入 Nuxt 3 與 .NET Core 汰換舊技術棧，研究並導入 Agent 開發 |
| 2016/7 – 2023/2 | **人壽業數位資訊部**：7x24 網路投保、金流串接、CI/CD、原生 App 維護與上架，管理 5–8 人；兼任內部講師 |
| 2012/7 – 2016/7 | **遊戲開發公司資訊部**：ASP.NET 內部系統、SQL Server / MySQL、Windows Server 與虛擬化維運 |

## 作品

### 守跡 · AI 登入稽核

別人拿到帳號密碼登入，系統通常看不出來。守跡會比對每個帳號平常的登入習慣，出現不一樣的登入就通知你，並附上它看了哪幾筆紀錄才這樣判斷。

- **免費健檢**：以 WebAssembly 在你自己的瀏覽器裡分析，紀錄不會上傳。
- **正式導入**：部署在客戶自己的環境，AI 可依資料敏感度選用地端模型或雲端模型。

[官網](https://shouji.mruixin.com/) / [示範後台](https://shouji.mruixin.com/sample/) / [免費健檢範例報告](https://shouji.mruixin.com/sample/health-check-report.html)

### EchoSub · 地端 AI 雙語字幕

[GitHub](https://github.com/lanceden/EchoSub)

一個人從零做到上線的 AI 產品：貼上 YouTube 連結或拖進本機影片，就在自己電腦上產生可點擊、可搜尋的雙語字幕。

- **語音辨識**：沒字幕的影片改用 faster-whisper 辨識，實測速度是影片長度的 19 倍。
- **翻得通順**：先把零碎字幕合併成完整句子，翻譯時帶入前後句與自訂詞彙表，再轉成台灣慣用詞。
- **模型隨時換**：預設地端翻譯模型 HY-MT1.5-1.8B（約 4 GB VRAM、每句 1.2 秒），也可熱切換 OpenAI、Claude、Gemini 或 Ollama。
- **中斷接著翻**：逐句串流並存進 SQLite，取消或重啟後從中斷的那句繼續，不重跑辨識。
- **三種用法**：Electron 桌面版、Next.js 網頁版、Chrome / Edge 擴充套件。

### Seamless Wallet · 單一錢包與老虎機

[GitHub](https://github.com/lanceden/seamless-wallet-demo) / [Cocos 前端](https://github.com/lanceden/slot-cocos-client)

模擬遊戲平台的單一錢包：遊戲商以 HMAC 簽章呼叫下注、派彩、取消，錢包負責扣款、帳變與每日對帳。重點是不超扣、不重複扣款、能處理重送與亂序。

- **不超扣**：判斷與扣款同一條 SQL；1,000 個連線搶同一錢包，剛好 100 筆成功、餘額歸零。
- **不重複扣款**：唯一索引加 advisory lock，重送直接回傳第一次的結果；50 個併發重送只留 1 筆帳變。
- **壓測與故障測試**：約 2,959 TPS、錯誤率 0%；中途 kill API 或重啟資料庫，對帳仍 0 差異。
- **老虎機遊戲商**：RTP 數學模型與模擬器（1,000 萬局實測 95.981%），補派彩 Worker 確保贏分不因斷線遺失。

## 早期專案

| 專案 | 期間 | 內容 |
| --- | --- | --- |
| 新光人壽網路投保 | 2016/7 – 2019/6 | 全繳網即時繳費串接；EDDA 授權扣款認證；每日自動報表、行銷活動頁 |
| 新光人壽 VIP App | 2019/6 – 2020/6 | 獨立維護原生 iOS / Android App；C# Web API 與 WebView 頁面開發；App 打包、上架與管理 |
| JX 健身 App | 2019/9 – 2021/12 | 兩個月內從零建置並上架；串接綠界金流；iOS / Android、C# Web API、Vue WebView |
| LINE 官方帳號會員系統 | 2022/3 – 2022/12 | LIFF v2 會員功能，減少填寫流程；管理後台：會員查詢、報表下載 |

## 核心能力

| 領域 | 內容 |
| --- | --- |
| AI 應用架構 | LLM 分診與自然語言調查、Agent 工具設計、證據引用驗證、防 Prompt Injection、多模型切換與用量控管 |
| 地端 AI 與評估 | vLLM / Ollama / Transformers 部署、Embedding 相似比對、Whisper 語音辨識、合成資料評估 |
| AI 輔助開發 | Claude Code / Codex 多 Agent 協作、MCP 串接資料庫與瀏覽器、程式碼知識圖譜影響分析 |
| 金流與帳務 | 全繳網、綠界、EDDA 授權扣款；付款 callback、交易狀態同步與每日對帳 |
| 7x24 與資安 | 不中斷的網路投保服務；CI/CD 自動化 80%、失敗自動回滾；修補 30+ 項漏洞至零風險 |
| 全端與 App | NestJS / Next.js / Nuxt 全端；iOS / Android 打包、簽章與上架 |

## 技術棧

- **AI**：Claude API、OpenAI、Gemini、vLLM、Ollama、Hugging Face Transformers、faster-whisper、MCP、Claude Code
- **後端**：C#、ASP.NET Core / .NET 6–10、Web API、Python / FastAPI
- **TypeScript**：NestJS、Next.js、Nuxt、Vue.js、React、Node.js、Prisma
- **資料庫**：MS SQL、MySQL、PostgreSQL、Entity Framework、T-SQL / Stored Procedure
- **App**：Swift、Kotlin、Flutter、WebView / H5 混合開發
- **DevOps**：Azure DevOps CI/CD、GitHub Actions、Docker、Linux、Windows Server、VMware、GCP

## 講師經歷

新光人壽內部講師，為公司內部工程師開設全端與 App 開發課程。

| 課程 | 年份 | 內容 |
| --- | --- | --- |
| [ASP.NET MVC + Vue 全端實作](https://github.com/lanceden/MyMVC) | 2017 | 從空白專案建出 MVC：路由、自訂 ViewEngine / ControllerFactory、HtmlHelper、ADO.NET CRUD 與 Repository 分層；前端 Vue + Vue Router + axios SPA，附講義與作業 |
| [Flutter 跨平台 App 開發](https://github.com/lanceden/flutter_demo) | 2021 | Widget 與頁面佈局、Dio 串接 API、JSON 轉 Dart 模型、Xcode / Android Studio 建置與簽章；搭配 [Vue 課程範例](https://github.com/lanceden/vuecli-demo) |

## 學歷

國立台灣海洋大學 運輸與航海科學系
