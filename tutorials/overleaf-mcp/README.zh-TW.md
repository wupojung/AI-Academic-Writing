# Lesson 01｜Overleaf Web MCP：安裝、登入與 AI Agent 整合 

[English](README.md) | **繁體中文**

**Step-by-Step 圖文操作手冊（HackMD）：** [Overleaf Web MCP 完整教學](https://hackmd.io/@wupojung/Overleaf-Web-MCP)

> **目標：** 在 Windows / macOS / Linux 安裝 Node.js 與 Overleaf Web MCP，讓 Codex、Claude Code、Antigravity 等 AI Agent 連接 Overleaf；完成唯讀驗證後，再決定是否同步本機 LaTeX 專案。

**懶人模式：** 不想自己執行指令？將 [本課專用 AGENTS.md](AGENTS.md) 交給可操作終端機的 AI Agent，說：「請依照 tutorials/overleaf-mcp/AGENTS.md 幫我安裝 Overleaf MCP；登入時引導我在可見終端機手動執行登入，完成後問我要連動哪些 AI 工具。」

[回到專案首頁](../../README.zh-TW.md) · [Agent 安裝索引](../../AGENTS.md)

## 教材目錄

- 1. 先認識 MCP 與工具來源
- 2. 準備環境
- 3. 安裝指定的 Overleaf Web MCP
- 4. 開啟瀏覽器登入 Overleaf
- 5. 選擇要連動的 AI 工具
- 6. 唯讀連線測試（必做）
- 7. 選用：本機論文與 Overleaf 同步
- 8. 常見問題
- 9. 課堂建議練習

## 1. 先認識 MCP 與工具來源

[MCP（Model Context Protocol）](https://modelcontextprotocol.io/)可讓支援 MCP 的 AI Client 呼叫外部工具。這一課使用第三方開源的 [mhmdaskari/overleaf-web-mcp](https://github.com/mhmdaskari/overleaf-web-mcp)（MIT License，**不是 Overleaf 官方 MCP**），它提供登入、讀取專案、編譯、資料夾比對與同步等工具。

實際連線架構（GitHub 支援直接顯示 Mermaid 流程圖）：

```mermaid
flowchart TB
    subgraph PC["使用者電腦（Windows / macOS / Linux）"]
        A["AI Client<br/>Codex / Claude Code / Antigravity / Cursor"]
        M["Overleaf Web MCP<br/>overleaf-web-mcp serve"]
        F["本機 LaTeX 專案資料夾<br/>overleaf/、manuscript/ 或自訂名稱"]
        A -->|"啟動並透過 stdio 呼叫工具"| M
        M -.->|"讀取本機檔案、規劃同步"| F
    end
    O["Overleaf 線上專案"]
    M <-->|"使用已登入的工作階段存取專案"| O
    F -.->|"經由 MCP 比對，確認後才執行同步"| M
```

圖中的本機資料夾**不需要固定名稱**；例如 `overleaf/`、`manuscript/`、`paper/` 或其他自訂目錄均可。重要的是設定正確的**本機絕對路徑**與對應的 **Overleaf Project**。虛線表示選用的本機檔案操作與同步規劃，不代表系統會自動監控資料夾或即時同步。

**不需要另開一個 CMD/Terminal 長期執行 `serve`**。登入與維修時才使用終端機；每個 Client 可各自啟動 MCP 程序。這不是單一共用的常駐 HTTP Server。

> **風險提醒：** 原作者明示工具使用 Overleaf 私有 Web APIs，可能因網站變更失效，且自動化存取可能與服務條款衝突、帶來帳號風險。建議使用測試專案、低頻率操作並持續備份。功能仍受 Overleaf 帳號方案限制。

## 2. 準備環境

需要：可操作的本機電腦、Overleaf 帳號、Chrome/Chromium/Edge/Brave、Node.js 20+（優先使用目前支援的 LTS），以及至少一個支援 stdio MCP 的 AI Client。

檢查 Windows PowerShell、macOS 或 Linux Terminal：

```sh
node -v
npm -v
```

若尚未安裝 Node.js，從 [Node.js 官方網站](https://nodejs.org/)安裝 LTS；Windows 也可依官方說明使用 WinGet，macOS 可透過 Homebrew：

```sh
brew install node
```

已能正常執行 `node` / `npm` 的電腦**不需要重新安裝**。如在 macOS 遇到 `dyld: Library not loaded`，應先修復 Homebrew 的 Node.js 動態函式庫相依問題，例如評估 `brew reinstall node`，再繼續安裝。

## 3. 安裝指定的 Overleaf Web MCP

先確認 npm 指向正確上游：

```sh
npm view overleaf-web-mcp name version repository.url
```

安裝：

```sh
npm install -g overleaf-web-mcp
overleaf-web-mcp --help
```

找出執行檔路徑：

**Windows CMD / PowerShell**

```powershell
where.exe overleaf-web-mcp
where.exe node
```

**macOS / Linux**

```sh
command -v overleaf-web-mcp
command -v node
```

在後續 IDE 設定中優先使用實際執行檔路徑。例如 Apple Silicon 上可能是 `/opt/homebrew/bin/overleaf-web-mcp`，**但請以自己的查詢結果為準**。全域安裝後不必讓每個 Agent 透過 `npx` 每次重新解析套件；它也不代表每次 `npx` 必然重新下載。

## 4. 開啟瀏覽器登入 Overleaf

**Windows（CMD 或 PowerShell，使用者手動操作）**

按 `Win + R`，輸入 `cmd` 並按 Enter，或自行開啟 PowerShell。使用一般使用者身分執行下列指令，不要讓 Agent 在背景執行登入。

```powershell
npx.cmd overleaf-web-mcp login
```

**macOS / Linux（自行開啟 Terminal）**

```sh
npx overleaf-web-mcp login
```

Windows 教室實測：PowerShell 可能阻擋 npm.ps1 / npx.ps1。請使用 npm.cmd / npx.cmd（全域 MCP 可用 overleaf-web-mcp.cmd），不要修改 Execution Policy。第 2、3 節的 npm 指令在 Windows 同樣改用 npm.cmd。

登入後在 Windows 執行：

```powershell
npx.cmd overleaf-web-mcp call auth_status
npx.cmd overleaf-web-mcp projects list
```

macOS/Linux 使用相同指令但省略 .cmd。必須確認認證有效且專案清單符合預期帳號。背景任務執行中不代表瀏覽器可見或登入成功。Agent 不得自行啟動登入；使用者完成手動登入後通知 Agent 繼續驗證。2026-12-01 教師回報 Windows Antigravity 安裝至工作區連動操作正常；尚未取得獨立執行日誌。遇到 sign_in_in_progress 時先完成或關閉既有登入視窗，不要重複啟動。

程式會開啟專用瀏覽器視窗。請**本人**完成電子郵件／密碼登入、SSO 或 MFA（依帳號設定）。不要把密碼輸入聊天視窗，也不要將 Session/Cookie 分享給任何人。

### 教室測試建議：先準備 Overleaf 專用密碼

**如果平常使用「透過 Google 登入」，建議在執行 MCP 登入前，先確認原有 Overleaf 帳號可以用電子郵件及密碼登入。** `overleaf-web-mcp login` 會啟動獨立的瀏覽器設定檔（Browser Profile），因此 Google OAuth／SSO 的行為可能與平常使用的瀏覽器不同。教室測試曾遇到 Google 登入後無法取得預期專案的情況，但這是**實際測試發現的相容性問題，不代表 Google 登入在所有環境都不能使用**；原作者仍支援一般瀏覽器登入流程，包括 SSO。

建議先在**平常使用的瀏覽器**登入你原本的 Overleaf 帳號，確認帳號設定及主要電子郵件；若尚未設定 Overleaf 專用密碼，可以使用官方的 [Overleaf 重設密碼頁面](https://www.overleaf.com/user/password/reset)，為**同一個 Overleaf 帳號**設定或重設密碼。接著在 MCP 開啟的瀏覽器中，使用 Overleaf 的主要電子郵件與**Overleaf 專用密碼**登入。

**不需要修改 Google 帳號密碼，也不要為了解決登入問題而重新註冊另一個 Overleaf 帳號。** 如果是學校管理的機構帳號，可能不允許使用電子郵件密碼登入，請依學校提供的 SSO 方式處理。

登入後務必執行 `auth_status` 與 `list_projects`，確認看得到**原本帳號的專案**；如果專案不見或清單異常，先核對登入的是不是同一個帳號，**不要急著進行同步**。不要將密碼提供給 AI Agent，也不要繞過 Google 的瀏覽器安全警示。公用／還原電腦使用結束後，應依上游支援的方式清除這次 MCP 登入工作階段。

登入成功後，瀏覽器的日常登入狀態不一定等同於 MCP 的專用 Session。原作者文件說明 Session 可能因閒置而過期，需要重新登入。若收到 `AUTH_EXPIRED`，重新執行上面的 `login`，再重啟 MCP Client 並驗證。

### 已知問題：Agent 啟動登入與重複鎖定

Windows 教室實測中，Antigravity Agent 啟動 Chrome 程序後未可靠顯示登入視窗，停止 Agent 後仍有登入鎖殘留；重新命名舊鎖後再次由 Agent 啟動，又建立了新的 chrome-profile.lock。手動執行則能開啟可見瀏覽器；2026-12-01 教師後續回報安裝至工作區連動正常。

**禁止 Agent 自行執行登入命令**，包含背景任務、Agent 終端工具、分離程序及 MCP 登入工具。即使清理舊鎖，也不得再次由 Agent 啟動。建議使用者自行開啟外部 CMD 或 PowerShell（macOS/Linux 使用 Terminal）。也可在安裝完成後完全關閉並重新啟動 Antigravity，再開啟其內建可見 Terminal，由本人手動輸入第 4 節登入指令。教師已回報此方式實測成功；重啟可能更新繼承的 PATH 與環境變數，但尚未單獨確認原因。若內建終端機失敗，改用外部終端機。登入完成後通知 Agent 驗證。正常登入期間建立鎖是正常現象，不得移動使用中的鎖。

### 殘留登入鎖（Windows）

若停止登入後仍出現 `sign_in_in_progress`，檢查 `%APPDATA%\overleaf-web-mcp\chrome-profile.lock` 及相關 Node/Chrome 程序。只有確認沒有程序使用該 profile 且鎖已殘留，才在使用者同意後將 lock 資料夾重新命名為不重複的備份名稱。不要刪除 `chrome-profile` 或關閉無關程序。

## 5. 選擇要連動的 AI 工具

不必每個工具都安裝！只要替已有的 Agent 設定 MCP。

### Codex CLI

macOS / Linux 範例：

```sh
codex mcp add overleaf -- /opt/homebrew/bin/overleaf-web-mcp serve
codex mcp list
```

將 `/opt/homebrew/bin/overleaf-web-mcp` 改為第 3 節查到的路徑。Windows 建議使用 `cmd.exe /c` 呼叫實際 `.cmd` shim（依當前 Codex 版本及路徑處理方式調整）。

### Claude Code

macOS / Linux 範例：

```sh
claude mcp add --scope user --transport stdio overleaf -- /opt/homebrew/bin/overleaf-web-mcp serve
claude mcp list
```

同樣替換成實際的 CLI 路徑。若版本語法不同，請依 [Claude Code 最新 MCP 文件](https://code.claude.com/docs/en/mcp)操作。

### Antigravity IDE（示意）

在 IDE 的 MCP 設定中新增或合併：

```json
{
  "mcpServers": {
    "overleaf": {
      "command": "/opt/homebrew/bin/overleaf-web-mcp",
      "args": ["serve"]
    }
  }
}
```

Windows 可依 IDE 支援方式以 `cmd.exe` 配合 `/c` 呼叫 `overleaf-web-mcp.cmd`。**不要覆蓋既有的 MCP 設定**；重新啟動 IDE 後再測試。

### Cursor、VS Code、Gemini CLI 等

各家支援的 MCP 設定 schema 並不完全相同。請參考該 Client 最新文件與[上游安裝指南](https://mhmdaskari.github.io/overleaf-web-mcp/install/)，設定 stdio `overleaf-web-mcp serve`，避免直接複製不相容的 JSON。

## 6. 唯讀連線測試（必做）

在已經完成連動的 Agent 中輸入：

> 請透過 Overleaf MCP 呼叫 `auth_status`，確認登入有效後再用 `list_projects` 列出我能存取的專案。這次僅做唯讀測試，不要建立、修改、同步或刪除任何專案。

**成功條件：** MCP Client 能啟動工具，`auth_status` 有效，`list_projects` 能正常回傳專案清單（即使清單是空的）。

**`AUTH_EXPIRED`：** 回到第 4 節重新登入。若一個 Client 可連線、其他不行，分別檢查執行檔路徑、使用者身分、登入 Session 及 Client 設定。

## 7. 選用：本機論文與 Overleaf 同步

以下是示範專案格式，資料夾名稱可自行決定，例如 `overleaf/`、`manuscript/` 或論文專案名稱：

```text
overleaf/  # 範例名稱，也可以使用 manuscript/、paper/ 或自訂目錄
├── main.tex
├── references.bib
├── sections/
│   ├── 01_introduction.tex
│   └── 02_methodology.tex
└── figures/
```

把本機專案資料夾交給 AI Agent，提供**正確的 Overleaf Project URL**。請 Agent 先使用 `get_project_tree`、`plan_sync` 等唯讀工具顯示雙方差異，再確認哪個方向是主來源、哪些檔案要新增／覆蓋／刪除。上游工具提供 `sync_directory`，但它是**寫入工具**；不應第一次就直接執行。

建議給 Agent 的同步提示詞：

> 請檢查目前本機 LaTeX 專案與我指定的 Overleaf 專案。先讀取遠端檔案樹，再使用 plan_sync 產生差異計畫。不要直接同步、刪除、覆蓋或修改任何檔案。列出差異、衝突、應排除的檔案與備份方案，等我確認後才執行同步；完成後再驗證並編譯。

應排除 `.git/`、憑證、Session、API Keys、編譯暫存檔及不需要的私有研究資料。請勿將老師或同學的手稿誤傳至公開 Repository。

## 8. 常見問題

快速診斷（唯讀）：Windows 執行 `npx.cmd overleaf-web-mcp doctor`；macOS/Linux 使用 `npx overleaf-web-mcp doctor`。必要時附上指定專案 ID。此為上游診斷指令，不會修改論文。

| 狀況 | 處理方式 |
| --- | --- |
| `AUTH_EXPIRED` | 依第 4 節重新登入並驗證 |
| `sign_in_in_progress` | 先完成或關閉既有登入視窗 |
| PowerShell PSSecurityException | 使用 npm.cmd / npx.cmd，不修改執行原則 |
| 找不到 CLI | 確認全域安裝、PATH、`where.exe` 或 `command -v` |
| Node.js 報 `dyld` | 先修復 macOS Homebrew Node.js 相依套件 |
| IDE 找不到 MCP | 確認設定格式、執行檔絕對路徑與 IDE 重啟 |
| 無法列出專案 | 先跑 `auth_status`；檢查登入與帳號權限 |
| 首次同步可能覆蓋內容 | 先做 `plan_sync`、備份並取得使用者確認 |

## 9. 課堂建議練習

1. 在本機執行 `node -v`、`npm -v`、`overleaf-web-mcp --help`。
2. 在瀏覽器登入 Overleaf。
3. 選擇一套 Agent 完成 MCP 設定。
4. 執行 `auth_status` 和 `list_projects` 唯讀測試。
5. **選用**：建立空白測試專案、演練 `plan_sync`，但未經教師確認不得寫入正式論文。

**教室／還原環境：** 先確認學校允許安裝，記錄初始環境與版本；使用測試專案，離開前依上游文件登出或清除本次建立的登入工作階段，不依賴還原軟體保護憑證。重開機後重新檢查安裝與設定是否保留。尚未完成實機驗證。

**完成標準：** 學生能說明 Agent → MCP Server → Overleaf 的連線關係，並實際展示成功的唯讀專案查詢。

---

### 官方與第三方參考

- [Overleaf Web MCP GitHub（原作者）](https://github.com/mhmdaskari/overleaf-web-mcp)
- [Overleaf Web MCP 安裝文件](https://mhmdaskari.github.io/overleaf-web-mcp/install/)
- [Overleaf Web MCP 工具說明](https://mhmdaskari.github.io/overleaf-web-mcp/tools/)
- [Node.js](https://nodejs.org/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

本教學為教育用途的第三方整合指南。Windows、macOS 以及各 IDE 的版本可能更新，尚未宣稱所有環境均已實機通過。
