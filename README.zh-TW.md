# AI Academic Writing

[English](README.md) | **繁體中文**

**AI 輔助學術寫作｜開源教材與工具收錄**

這是一個持續整理中的開源教材專案，希望讓教師、研究生與學生更容易使用 AI 工具輔助學術研究與論文寫作。

我們會逐步收錄實用的開源工具、MCP（Model Context Protocol）、Agent Skills 與研究工作流程，並將其整理成容易閱讀的繁體中文教材，以及可交給 AI Agent 執行的安裝指引。

專案目前仍在起步階段，歡迎一起參與、提出建議與交流使用經驗。

## 學術倫理與負責任的 AI 使用

**AI 是研究與寫作的輔助工具，不能取代研究者的思考、判斷與責任。** 以下為本專案建議的教學及投稿前自我檢核守則；仍須遵守所屬學校、指導教授、研究倫理審查及投稿單位的實際規定，若有更嚴格要求，以其為準。

1. **作者責任：** 對全文的正確性、原創性與研究結論負責，不將 AI 列為作者。
2. **親自閱讀：** 逐段閱讀並理解 AI 產生或修訂的內容，不提交自己未閱讀或無法解釋的稿件。
3. **指導教授與共同作者確認：** 學生投稿前應將完整稿件及 AI 使用情形交由指導教授審閱，並取得共同作者對最終稿件的同意。
4. **逐一查證文獻：** 核對作者、年份、題名、DOI（如有）及原始文獻是否真正支持引用主張；未能查證者不得當成已確認的證據。
5. **數據與結果真實性：** 不捏造或竄改資料、實驗結果、圖表、統計值及引用；區分模擬、示意與實測結果。
6. **研究可解釋性：** 能自行說明研究問題、方法、程式、公式、結果及限制，逐一確認 AI 的建議是否適用。
7. **AI 使用揭露：** 依機構及投稿規定如實說明使用的工具、用途與範圍，不以改寫掩飾應揭露的 AI 使用。
8. **著作權、隱私與研究倫理：** 尊重授權、引用及研究參與者權益；未經許可不得上傳未公開手稿、個資或機密資料。
9. **可追溯性：** 建議保留原始資料、程式、稿件版本、重要 AI 修改與人工查核紀錄，以利重現與審閱。
10. **投稿前最終確認：** 逐一核對研究證據、引用、作者同意、AI 揭露及投稿規範；未解決的問題應先處理，不直接投稿。

### AI 編修與偵測工具的使用界線

[speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) 與 [academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) 提供編修建議，不是事實查核或學術倫理認證工具。每項建議均應由作者逐一審閱，確認未改變原意、數據、公式、引用與證據強度。[GPTZero](https://gptzero.me/) 的偵測結果僅供參考，可能誤判；不得以分數單獨判定作者身分、學術違規或投稿合規，也不應以降低偵測分數為改稿目標。使用前須確認資料上傳權限與隱私政策。

**投稿前請問自己：我是否讀過、理解、查證並能為每一項研究主張負責？**

## 學術研究提示詞庫

不需安裝，直接複製提示詞至 AI 對話。V0.1 初稿，尚待課堂驗證。

**[完整提示詞索引](prompts/README.zh-TW.md)** · [English](prompts/README.md)

- P01 — [A2Z — 完整論文架構](prompts/a2z/README.zh-TW.md)
- P02 — [A2F — 學術摘要](prompts/a2f/README.zh-TW.md)
- P03 — [五大核心思維](prompts/5-cores/README.zh-TW.md)
- P04 — [三大設計權衡](prompts/3-trade-offs/README.zh-TW.md)
- P05 — [十大深度測驗](prompts/10-deep-questions/README.zh-TW.md)

## 已收錄工具

### 01｜Overleaf Web MCP

第一個收錄的工具是 **[mhmdaskari/overleaf-web-mcp](https://github.com/mhmdaskari/overleaf-web-mcp)**。

這個第三方開源專案能讓支援 MCP 的 AI Agent 與 Overleaf 連動，協助讀取論文專案、管理 LaTeX 檔案、編譯，以及在確認差異後同步本機資料夾。

我們已將它整理成第一份教材：

- **[繁體中文安裝教學](tutorials/overleaf-mcp/README.zh-TW.md)**：給想自行了解與操作的讀者。
- **[Agent 自動安裝 AGENTS.md](tutorials/overleaf-mcp/AGENTS.md)**：交給具備本機操作能力的 AI Agent，依步驟協助安裝、引導本人登入，並詢問要連動哪些 IDE 或 CLI。

- **[HackMD 圖解實作教學](https://hackmd.io/@wupojung/Overleaf-Web-MCP)**：課堂操作步驟與截圖。

> 本專案僅提供獨立教材與整合指引，不是上述工具的開發者或官方代表。第三方 MCP 的相容性、帳號安全與服務條款風險，請先閱讀原作者說明。安裝與登入仍需使用者自行授權。

## 教材導覽

- [英文教材](tutorials/overleaf-mcp/README.md) · [繁體中文教材](tutorials/overleaf-mcp/README.zh-TW.md)
- [AI Agent 安裝索引](AGENTS.md) · [Overleaf 安裝指令](tutorials/overleaf-mcp/AGENTS.md)
- [原作者安裝文件](https://mhmdaskari.github.io/overleaf-web-mcp/install/) · [工具說明](https://mhmdaskari.github.io/overleaf-web-mcp/tools/)

**Lesson 01 V1.0：** 2026-12-01 教師回報 Windows / Antigravity 安裝、手動登入與工作區連動正常。其他平台及進階寫作、同步驗收不列入本次結案。

## 後續規劃

未來希望逐步補充更多與學術研究相關的實用工具，例如：

- LaTeX 論文撰寫、編譯與投稿格式整理。
- Zotero、GitHub 等研究資料與版本管理工具。
- 學術寫作、語言風格、文獻回顧與引用查核的 Agent Skills。
- 多個 AI Agent 協作的可重現研究流程。

這些都是待發展方向，並非目前已經完成的功能。我們會優先收錄有實際用途、來源明確且能逐步驗證的工具。

## 後續教材候選：寫作與 AI 偵測（尚未實作）

以下為第三方教學參考資源，**不屬於已完成的 Overleaf Web MCP Lesson 01**，目前僅完成來源及功能初步查核，尚未安裝或完成課堂驗證。

- **[speak-human-tw／說人話](https://github.com/Raymondhou0917/speak-human-tw)**：繁體中文與台灣用語的寫作風格檢查 Agent Skill；適合中文稿件潤飾。
- **[academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)**：學術英文論文與研究計畫的編修 Agent Skill，強調保護數據、引用及主張與證據的對應關係。
- **[GPTZero](https://gptzero.me/)**：第三方 AI 文字來源偵測服務，適合作為批判性評估及教學比較工具，**偵測分數不可單獨作為學生違規或作者身分的證據**。

前兩者是寫作編修 Skills，GPTZero 則是雲端偵測服務，並非 MCP 或寫作 Skill。教學時應以「改善清晰度、保存研究證據及遵守 AI 使用揭露規範」為目標，不以規避偵測為目的。上傳未公開手稿或學生作業至第三方網站前，先確認授權、機構政策與資料隱私；GPTZero 的網頁掃描會保存提交內容供歷史紀錄使用，使用者須確認其隱私政策與刪除方式。

## 歡迎提供想法與貢獻！

**這個專案不希望只是一份單向的安裝說明，而是讓教師、學生與開發者一起累積的學術工具教材。**

如果你有好用的 GitHub 開源工具、MCP、Agent Skill，或是在使用 AI 協助研究與論文寫作時碰到問題，都非常歡迎提出。

我們尤其希望收到：值得收錄的工具推薦、實際使用心得、Windows/macOS 安裝經驗、教材錯誤回報，以及對未來教學主題的建議。

你可以透過 GitHub **[Issues](https://github.com/wupojung/AI-Academic-Writing/issues)** 分享想法或提出問題；如果願意協助改進教材，也歡迎提交 **[Pull Request](https://github.com/wupojung/AI-Academic-Writing/pulls)**。

提出工具建議時，若能附上原始 GitHub 網址、主要用途、適用情境及你自己的測試經驗，會更方便大家一起評估。

如果你覺得這個專案有幫助，歡迎給我們一顆 ⭐ Star，也歡迎 Fork 專案、分享教材並參與改進。

**歡迎一起把 AI 學術寫作的工具與知識，整理成每個人都能學習與使用的資源。**

---

本專案以英文為主，並提供完整繁體中文教材，持續更新中。所有 AI 輔助的研究與寫作內容仍應由使用者自行核對，遵守學術倫理及所屬機構、期刊的相關規範。
