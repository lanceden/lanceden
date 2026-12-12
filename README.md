<div align="center">

<img src="assets/banner.svg" alt="鄧羽翔 · Lance Deng — 讓 AI 在出錯要負責的系統裡，可驗證、可收尾、不外流" width="100%">

**AI 架構師 · 後端 / 全端工程師 · 13 年資歷 · 新北市，可遠端**

[守跡官網](https://shouji.mruixin.com/) &nbsp; / &nbsp; [精選作品](#精選作品) &nbsp; / &nbsp; [經歷](#經歷) &nbsp; / &nbsp; [講師經歷](#講師經歷)

</div>

## About

13 年軟體開發經驗，前 8 年在人壽與證券業做「錢不能錯」的系統：7x24 網路投保、金流即時繳費、每日帳務報表與金管會等級資安檢核。這讓我習慣先想清楚**出錯的時候怎麼辦**，再寫功能。

這幾年我把重心轉向 AI 架構。我關心的不是 AI 能不能做出來，而是放進正式系統之後，結果怎麼被檢查、出錯怎麼收尾、資料怎麼不外流。現在我在做 AI 登入稽核產品「守跡」，也用 Claude Code / Codex 多 Agent 協作開發大型管理系統。

## 精選作品

<table>
<tr>
<td width="50%" valign="top">

**01 / AI 產品**

### [守跡 · AI 登入稽核](https://shouji.mruixin.com/)

比對每個帳號平常的登入習慣，發現異常登入就通知，並附上 AI 是看了哪幾筆紀錄才這樣判斷。

`AI 分診` `證據引用` `WebAssembly` `地端 / 雲端模型`

[官網](https://shouji.mruixin.com/) · [示範後台](https://shouji.mruixin.com/sample/) · [健檢範例報告](https://shouji.mruixin.com/sample/health-check-report.html)

</td>
<td width="50%" valign="top">

**02 / 地端 AI**

### [EchoSub · 雙語字幕](https://github.com/lanceden/EchoSub)

貼上 YouTube 播放清單或拖進多部本機影片，在自己電腦上批次產生可點擊、可搜尋的雙語字幕與 AI 章節筆記。語音辨識速度是影片長度的 **19 倍**。

`Whisper` `地端 LLM` `FastAPI` `Electron`

[原始碼與操作手冊](https://github.com/lanceden/EchoSub)

</td>
</tr>
<tr>
<td valign="top">

**03 / 金流與高併發**

### [Seamless Wallet · 單一錢包](https://github.com/lanceden/seamless-wallet-demo)

遊戲平台單一錢包：不超扣、不重複扣款、能處理重送與亂序。約 **2,959 TPS**，故障測試後對帳 **0 差異**。

`.NET 10` `PostgreSQL` `k6` `Testcontainers`

[原始碼與壓測報告](https://github.com/lanceden/seamless-wallet-demo) · [Cocos 前端](https://github.com/lanceden/slot-cocos-client)

</td>
<td valign="top">

**04 / AI 原生開發**

### 大型管理系統 · 多 Agent 協作

3 萬多個 symbol、5,400 多次 commit 的管理系統（.NET 10 + Nuxt 4 + PostgreSQL，部署在 GCP），以多 Agent 協作開發與驗證。

`Claude Code` `Codex` `MCP` `知識圖譜`

客戶專案，原始碼不公開

</td>
</tr>
<tr>
<td valign="top">

**05 / 地端模型分派**

### [local-llm-mcp](https://github.com/lanceden/local-llm-mcp)

把地端模型包成 Claude Code 的 MCP 工具，讓 Claude 自己把低風險批次工作交出去；換模型前用 6 題合成資料比對，包含 Prompt Injection 陷阱。

`MCP` `oMLX` `vLLM / Ollama` `Eval`

[原始碼與分派規則](https://github.com/lanceden/local-llm-mcp)

</td>
<td valign="top">

**06 / 教學**

### [新光人壽內部講師](#講師經歷)

為公司內部工程師開設 ASP.NET MVC + Vue 全端實作，以及 Flutter 跨平台 App 開發課程，附講義與作業。

`ASP.NET MVC` `Vue` `Flutter`

[MyMVC](https://github.com/lanceden/MyMVC) · [flutter_demo](https://github.com/lanceden/flutter_demo)

</td>
</tr>
</table>

<details>
<summary><b>展開各作品的技術細節</b></summary>

#### 守跡

- **架構**：規則偵測 → 每個帳號的行為偏離 → 合併成異常事件 → AI 分診 → 通知與自然語言調查。
- **免費健檢**：以 WebAssembly 在你自己的瀏覽器裡分析，紀錄不會上傳。
- **正式導入**：部署在客戶自己的環境，AI 可依資料敏感度選用地端模型或雲端模型，並控管每月用量。
- **評估**：用合成資料和多組隨機種子，比較只用規則、規則加 AI、雲端模型與地端小模型的結果。

#### EchoSub

- **語音辨識**：沒字幕的影片改用 faster-whisper（large-v3-turbo），RTX 5070 Ti 筆電上 43 秒語音 2.25 秒完成。
- **翻得通順**：先把零碎字幕合併成完整句子，翻譯時帶入前後句與自訂詞彙表，再用 OpenCC 轉成台灣慣用詞。
- **模型隨時換**：預設地端翻譯模型 HY-MT1.5-1.8B（約 4 GB VRAM、每句 1.2 秒），也能熱切換 OpenAI、Claude、Gemini 或 Ollama。
- **中斷接著翻**：逐句串流並存進 SQLite，取消或重啟後從中斷的那句繼續，不重跑辨識。
- **批次佇列與互動優先**：支援 YouTube 播放清單與多部本機影片背景排程翻譯，同時保證單片即時播放優先不卡頓。
- **AI 章節筆記與匯出**：依時間軸自動整理章節大綱與重點（長片採分段摘要），可匯出 Markdown 筆記或保留「中上英下」排版的雙語 `.ass` 字幕。
- **三種用法（pnpm Monorepo）**：Electron 桌面版與 Next.js 網頁版共用 `@echosub/shared` 元件，另有 Chrome / Edge 擴充套件。

#### Seamless Wallet

- **不超扣**：判斷與扣款同一條 SQL；1,000 個連線搶同一錢包，剛好 100 筆成功、餘額歸零。
- **不重複扣款**：唯一索引加 advisory lock，重送直接回傳第一次的結果；50 個併發重送只留 1 筆帳變。
- **壓測與故障測試**：錯誤率 0%、下注 P95 72.6 ms；中途 kill API 或重啟資料庫，對帳仍 0 差異。
- **老虎機遊戲商**：RTP 數學模型與模擬器（1,000 萬局實測 95.981%），補派彩 Worker 確保贏分不因斷線遺失。

#### local-llm-mcp

- **為什麼分給地端**：摘要、翻譯、分類、抽取這類工作量大、判斷少，交給地端模型省 token、資料不出門，一台 128 GiB Mac Studio 可供 5–10 人共用。
- **分派規則**：只交低風險、可批次的工作；prompt 自帶全部內容；結果一定由 Claude 複核；涉及判斷、架構、安全、機密的不委派；失敗最多重試一次就自己做。
- **評估**：T1–T6 涵蓋該抓的、資料不足、正常行為、並行 tool call、故意失敗的工具加資料裡夾帶的假指示，以及多人併發；自動判定之外，標出資料裡沒有的數字與說法給人複核。

#### 大型管理系統

- 改程式前用程式碼知識圖譜做影響分析，用 MCP 串接資料庫與瀏覽器做自動驗證。
- 把工程規範寫成 Agent 讀得懂、也會照做的開發守則；成本大於效益的 AI 工具直接退役。

</details>

## 我設計 AI 系統的原則

| 原則 | 做法 |
| :--- | :--- |
| AI 做分診，不做最後判斷 | 規則先抓異常，AI 整理證據、過濾誤報；AI 逾時或失敗時照規則通知，不漏報。 |
| 每句結論都要有證據 | AI 只有唯讀權限，報告裡的事實必須引用真實紀錄編號；外部文字一律視為不可信，防 Prompt Injection。 |
| 模型可以換，資料可以不出門 | Claude、OpenAI、Gemini 與地端模型（vLLM / Ollama）可即時切換，敏感資料留在自己的機器。 |
| 先有評估，才上線 | 用合成資料比較規則、雲端模型與地端模型，每次調整都留跑分紀錄，不靠感覺調 Prompt。 |

## 做事方式

`釐清出錯情境 → 設計防線 → 實作 → 壓測與故障測試 → 評估 → 上線與監控`

先想清楚出錯時會發生什麼，再決定哪些交給確定的規則、哪些交給 AI。每個結論都要能被重現、被驗證；開發時我用 AI Agent 加速，但改動前做影響分析，上線前看數據。

## 技術工具

<img src="https://skillicons.dev/icons?i=cs,dotnet,ts,vue,nuxtjs,nextjs,react,nodejs,nestjs,py,fastapi,postgres,mysql,prisma,docker,gcp,azure,githubactions,linux,electron,flutter,swift,kotlin&theme=dark&perline=12" alt="C#, .NET, TypeScript, Vue, Nuxt, Next.js, React, Node.js, NestJS, Python, FastAPI, PostgreSQL, MySQL, Prisma, Docker, GCP, Azure, GitHub Actions, Linux, Electron, Flutter, Swift, Kotlin">

![Claude](https://img.shields.io/badge/Anthropic-Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-API-10A37F?style=for-the-badge&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-000000?style=for-the-badge&logo=ollama&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-Serving-30A2FF?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![MCP](https://img.shields.io/badge/MCP-Agent%20Tools-6E56CF?style=for-the-badge)

**AI 應用架構** · **C# / .NET** · TypeScript 全端 · 金流與帳務 · 7x24 系統 · App 上架

<details>
<summary><b>展開完整技術棧與核心能力</b></summary>

| 領域 | 內容 |
| :--- | :--- |
| AI 應用架構 | LLM 分診與自然語言調查、Agent 工具設計、證據引用驗證、防 Prompt Injection、多模型切換與用量控管 |
| 地端 AI 與評估 | vLLM / Ollama / Transformers 部署、Embedding 相似比對、faster-whisper 語音辨識、合成資料評估 |
| AI 輔助開發 | Claude Code / Codex 多 Agent 協作、MCP 串接資料庫與瀏覽器、程式碼知識圖譜影響分析 |
| 金流與帳務 | 全繳網、綠界、EDDA 授權扣款；付款 callback、交易狀態同步與每日對帳 |
| 7x24 與資安 | 不中斷的網路投保服務；CI/CD 自動化 80%、失敗自動回滾；修補 30+ 項漏洞至零風險 |
| 後端 | C#、ASP.NET Core / .NET 6–10、Web API、Python / FastAPI |
| TypeScript | NestJS、Next.js、Nuxt、Vue.js、React、Node.js、Prisma |
| 資料庫 | MS SQL、MySQL、PostgreSQL、Entity Framework、T-SQL / Stored Procedure |
| App | Swift、Kotlin、Flutter、WebView / H5 混合開發；iOS / Android 打包、簽章與上架 |
| DevOps | Azure DevOps CI/CD、GitHub Actions、Docker、Linux、Windows Server、VMware、GCP |

</details>

## 經歷

| 期間 | 內容 |
| :--- | :--- |
| 2026 – 至今 | **守跡（AI 登入稽核）產品創始人**：設計「規則偵測 → 行為偏離 → AI 分診 → 自然語言調查」架構；免費健檢以 WebAssembly 在瀏覽器端分析、資料不上傳；正式產品可切換地端或雲端模型，AI 結論必須引用實際紀錄 |
| 2026/10 – 至今 | **自由接案**：C# .NET API + Vue / Nuxt 管理後台；NestJS + Next.js + Prisma / PostgreSQL 營運後台；導入多 Agent 開發流程與 MCP 自動驗證 |
| 2023/3 – 2026/10 | **證券業數位服務組**：證券 App 的 WebView 系統開發，導入 Nuxt 3 與 .NET Core 汰換舊技術棧，研究並導入 Agent 開發 |
| 2016/7 – 2023/2 | **人壽業數位資訊部**：7x24 網路投保、金流串接、CI/CD、原生 App 維護與上架，管理 5–8 人；兼任內部講師 |
| 2012/7 – 2016/7 | **遊戲開發公司資訊部**：ASP.NET 內部系統、SQL Server / MySQL、Windows Server 與虛擬化維運 |

<details>
<summary><b>展開早期專案</b></summary>

| 專案 | 期間 | 內容 |
| :--- | :--- | :--- |
| 新光人壽網路投保 | 2016/7 – 2019/6 | 全繳網即時繳費串接；EDDA 授權扣款認證；每日自動報表、行銷活動頁 |
| 新光人壽 VIP App | 2019/6 – 2020/6 | 獨立維護原生 iOS / Android App；C# Web API 與 WebView 頁面開發；App 打包、上架與管理 |
| JX 健身 App | 2019/9 – 2021/12 | 兩個月內從零建置並上架；串接綠界金流；iOS / Android、C# Web API、Vue WebView |
| LINE 官方帳號會員系統 | 2022/3 – 2022/12 | LIFF v2 會員功能，減少填寫流程；管理後台：會員查詢、報表下載 |

</details>

## 講師經歷

新光人壽內部講師，為公司內部工程師開設全端與 App 開發課程。

| 課程 | 年份 | 內容 |
| :--- | :--- | :--- |
| [ASP.NET MVC + Vue 全端實作](https://github.com/lanceden/MyMVC) | 2017 | 從空白專案建出 MVC：路由、自訂 ViewEngine / ControllerFactory、HtmlHelper、ADO.NET CRUD 與 Repository 分層；前端 Vue + Vue Router + axios SPA，附講義與作業 |
| [Flutter 跨平台 App 開發](https://github.com/lanceden/flutter_demo) | 2021 | Widget 與頁面佈局、Dio 串接 API、JSON 轉 Dart 模型、Xcode / Android Studio 建置與簽章；搭配 [Vue 課程範例](https://github.com/lanceden/vuecli-demo) |

## 學歷

國立台灣海洋大學 運輸與航海科學系

<div align="center">

<sub>先想清楚出錯的時候怎麼辦，再寫功能。</sub>

</div>

