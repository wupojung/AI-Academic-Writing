# AI Academic Writing

> AI 輔助學術寫作：繁體中文教材、MCP 整合、Agent 指令與研究工作流程。
>
> **AI-Assisted Academic Writing — Tutorials, MCP Integrations & Agent Workflows**

本專案提供可公開分享的學術寫作教材，協助教師、研究生與學生在 **Windows、macOS 或 Linux** 上使用 AI CLI / IDE，逐步建立 LaTeX、Overleaf 及其他研究工具工作流程。教材以繁體中文為主，保留英文工具名稱，並以可重現、可驗證、保護研究資料為原則。

## 開始使用

### 想讓 AI Agent 幫你安裝（懶人模式）

1. 先開啟 **[第一課專用 AGENTS.md](tutorials/overleaf-mcp/AGENTS.md)**。
2. 將第一課的 `AGENTS.md` 連結交給具備終端機操作能力的 AI Agent（如 Codex CLI、Claude Code、Antigravity）。
3. 告訴它：「**請閱讀 tutorials/overleaf-mcp/AGENTS.md，依照規範安裝 Overleaf Web MCP。登入時讓我在瀏覽器自行輸入帳號密碼；完成後再問我希望連動哪些 AI 工具。**」
4. Agent 應先檢查環境，再安裝、啟動瀏覽器登入、詢問要設定的客戶端，最後進行唯讀驗證；不會在未經確認時同步或改寫論文。

> 注意：Markdown 本身不會自動執行。Agent 必須能使用本機終端機、具有安裝權限，且你仍須親自完成帳號登入與必要的授權。

### 想自己按照教材操作

閱讀第一課：

**[Lesson 01｜Overleaf Web MCP 安裝、登入與 AI Agent 連動](tutorials/overleaf-mcp/README.md)**

內容包含 Node.js 環境檢查、MCP 安裝、瀏覽器登入、Codex / Claude Code / Antigravity 的設定、連線測試、AUTH_EXPIRED 問題與安全同步原則。

## 教材規劃

| 模組 | 內容 | 狀態 |
| --- | --- | --- |
| Lesson 01 | [Overleaf Web MCP](tutorials/overleaf-mcp/README.md) | 初版教材 |
| LaTeX | 模組化論文、參考文獻及編譯 | 規劃中 |
| Academic Writing Skills | 學術寫作與風格審查 | 規劃中 |
| Citation Verification | 引用與研究證據查核 | 規劃中 |
| Research Workflows | GitHub、Zotero、多 Agent 協作 | 規劃中 |

本 Repository 是**教材與整合指引**，並非 Overleaf MCP 本身，也不是 Overleaf 或上述 AI 工具的官方專案。

## 使用方式與安全

- **先學會唯讀驗證，再操作實際論文。** 初次同步請使用測試專案；任何遠端覆蓋、刪除或大量上傳，均應先檢查差異並取得使用者確認。
- **不要把密碼、Cookie、Session、API Token 或私人論文資料提交到 GitHub。** Public Repository 任何人都能閱讀。
- AI 產生或修改的論文內容，須由作者核對引用、數據、研究倫理與投稿規定。Agent Skill 應提升表達品質與學術誠信，不應用於偽造來源或規避規範。
- 第三方 Overleaf MCP 使用 Overleaf 非公開的網頁介面，可能因服務更新而中斷；自動化操作亦可能有服務條款及帳號風險，請閱讀原作者警示。

## 專案結構

```text
AI-Academic-Writing/
├── README.md                         # 教材首頁
├── AGENTS.md                         # Agent 課程索引
└── tutorials/
    └── overleaf-mcp/
        ├── README.md                 # 第一課：供人閱讀的逐步教學
        └── AGENTS.md                 # 第一課：給 AI 的自動安裝指令
```

## 來源與致謝

第一課教學使用 **[mhmdaskari/overleaf-web-mcp](https://github.com/mhmdaskari/overleaf-web-mcp)**（第三方開源專案、原專案為 MIT License）。請同時參考：

- [原作者使用說明](https://github.com/mhmdaskari/overleaf-web-mcp)
- [原作者安裝文件](https://mhmdaskari.github.io/overleaf-web-mcp/install/)
- [工具與安全規格](https://mhmdaskari.github.io/overleaf-web-mcp/tools/)
- [Node.js 官方網站](https://nodejs.org/)

本教材為初版，指令可能因作業系統、CLI / IDE 版本而異。若發現文件過時，歡迎提出 Issue 或 Pull Request。
