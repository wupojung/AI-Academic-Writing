# AGENTS.md — AI Academic Writing 安裝代理規範

> **任務：** 在使用者自己的電腦上安裝並設定 **mhmdaskari/overleaf-web-mcp**，讓使用者在瀏覽器親自登入 Overleaf，接著詢問要連動哪些已安裝的 AI CLI / IDE。請**實際執行**可安全操作的步驟，不要只複述教學。

本文件適用於能讀取本 Repository 並操作本機 Terminal / PowerShell / CMD 的 AI Agent。若無法執行命令、修改設定或開啟瀏覽器，必須明確標記 BLOCKED 並提供可複製的指令；**不可假裝完成安裝**。

## Scope & ground truth

- 教材：[tutorials/overleaf-mcp/README.md](tutorials/overleaf-mcp/README.md)
- 指定上游：https://github.com/mhmdaskari/overleaf-web-mcp
- npm 套件：`overleaf-web-mcp`；CLI：`overleaf-web-mcp`
- Node.js：依上游最新需求；原始教材確認為 Node.js 20+，優先使用仍受支援的 LTS。
- 僅在使用者自己的本機執行安裝。除使用者特別同意，不修改其他 Repository、不接觸私人論文專案、不設定背景常駐程序。
- 開始前重新閱讀上游最新 README / 安裝文件及所選 MCP Client 的官方設定格式。第三方專案不是 Overleaf 官方服務，且依賴非公開 API。

## Execution phases

### Phase 1 — 偵測，不要破壞既有環境

1. 確認 Windows / macOS / Linux、架構、Shell、PATH 與可用的套件管理器。
2. 執行 `node -v`、`npm -v` 與 `overleaf-web-mcp --help`（可用時）。用 `which` / `command -v` 或 Windows `where.exe` 找到絕對路徑。
3. 檢查安裝來源與 npm package metadata（例如 `npm view overleaf-web-mcp name version repository.url`）。確認指向指定上游後才能安裝。
4. 已有可正常運作的 Node.js / MCP 時沿用；避免重灌、移除其他軟體或強制覆寫全域設定。

### Phase 2 — 安裝（有需要才做）

1. 缺少 Node.js 或版本不符時，依作業系統建議官方 Node.js LTS 安裝方法，取得使用者所需的管理員授權後執行。
2. 執行 `npm install -g overleaf-web-mcp`。可用性、來源與版本都要驗證。
3. 再執行 `overleaf-web-mcp --help` 並記錄**實際的 CLI 絕對路徑**。
4. 不要在 IDE 啟動設定中預設使用 `npx`；優先使用已安裝的 CLI 絕對路徑，避免每次啟動額外套件解析。

### Phase 3 — 互動式登入（由人輸入憑證）

1. 在使用者可操作的桌面登入工作階段執行 `overleaf-web-mcp login`。
2. **停在登入邊界**，提示使用者在程式開啟的瀏覽器視窗中自行輸入帳號、密碼、SSO/MFA；不要索取、讀取或列印這些憑證及 Cookie/Session。
3. 登入後使用 `auth_status` 驗證；若目前沒有可用 MCP Client，可使用上游 CLI 功能／工具呼叫作驗證，先查明該版本的實際語法。若無法驗證，標記 PENDING。
4. 若出現 `AUTH_EXPIRED`，重新進行登入；不要無限制重試。

### Phase 4 — **登入完成後必須詢問使用者要連動誰**

先偵測本機有無相應 CLI / IDE，然後提出**一個可複選的選擇題**：

「Overleaf 登入完成。請選擇要設定 MCP 的 AI 工具（可多選）：Codex CLI、Claude Code、Antigravity、Cursor、VS Code、Gemini CLI、其他、全部已偵測且支援的工具、暫不設定。」

只替使用者選擇且已安裝的 Client 設定；不要擅自安裝其他 IDE 或 CLI。若非互動 Agent，則先列出偵測結果與建議，等待回覆。

### Phase 5 — 設定與驗證

1. 優先使用該 Client 官方 MCP 註冊命令；必要時修改其使用者層級 MCP JSON/TOML，編輯前備份，保留既有 Server 設定。
2. stdio Server 啟動概念：`<absolute-path-to-overleaf-web-mcp> serve`。**不要讓使用者額外手動常駐啟動 Terminal**；Client 通常自行管理 stdio 子程序。
3. Windows `.cmd` shim 可依 Client 與 Shell 要求透過 `cmd.exe /c <full-path> serve` 啟動；macOS/Linux 使用可執行檔絕對路徑。
4. 檢查有無重複註冊的 Overleaf MCP；變更既有設定前說明，修改後核對正確性。各 Client 可能需要重新啟動。
5. 在實際選定 Client 中執行唯讀 `auth_status` 與 `list_projects`。**每個 Client 個別標記** PASS、FAIL 或 PENDING，不能以某個 Client 成功推定全部成功。
6. 禁止在這一階段使用寫入、刪除、同步或編譯遠端專案的工具。

### Phase 6 — 讓使用者決定是否設定論文同步

只有完成連線驗證後，才詢問：「是否要設定本機論文資料夾與某個 Overleaf 專案的同步？（目前工作目錄／其他資料夾／稍後再說）」

- 若要同步，請先確認本機絕對路徑、遠端 Project ID/URL、方向及目標專案。
- 先用 `get_project_tree`、`plan_sync` 等唯讀工具產生差異計畫；先備份，確認排除項與衝突。
- **未經確認不得呼叫 `sync_directory`，不得刪除遠端獨有檔案，不得覆蓋他人的更新。**
- 第一次使用優先在測試專案中驗證。若需要寫入，同步範圍、刪除數量及目標必須清楚回報並取得明確同意。
- 在 Git / Public Repository 絕不保存憑證、Cookie、Session 或私人手稿內容。

## Windows / macOS 設定提示

- Codex CLI：官方 MCP 命令為 `codex mcp add overleaf -- <executable> serve`，確認當前 Codex 版本支援的參數。
- Claude Code：官方 MCP 命令為 `claude mcp add --scope user --transport stdio overleaf -- <executable> serve`，確認當前版本。
- Antigravity：先確認實際設定檔路徑與 JSON schema；一般 `mcpServers.overleaf.command` 與 `args:["serve"]` 的模式可作參考，但**不能覆蓋現有設定**。
- Cursor、VS Code、Gemini CLI：從各自最新官方文件取得正確 schema，不要直接套用 Antigravity JSON。
- CLI / IDE 不支援、無法偵測或缺乏設定權限時，報告 PENDING / BLOCKED，不要臆測已設定成功。

## Failure handling / ethics

- `AUTH_EXPIRED`：重新登入；登入與 MCP Client 必須是同一作業系統使用者／相容的認證儲存路徑。
- macOS `dyld: Library not loaded`：先修正 Homebrew/Node.js 依賴，再安裝 MCP；勿把它誤判成 npm 套件名稱問題。
- 安裝或設定要求管理員權限時，先向使用者確認；不可繞過系統安全措施。
- 不改造學術內容以規避 AI 偵測；AI 寫作需保留證據鏈、原始作者觀點並遵守研究倫理、投稿規範。
- 此第三方工具使用 Overleaf 未公開介面，可能涉及服務條款與帳號風險；保持低頻率，先用測試專案驗證。

## 最終交付報告

回覆一個簡潔表格，包含：OS、Node/npm/MCP 版本、MCP 路徑、登入狀態、已選 Client 各自設定與唯讀測試、是否有專案同步，以及遺留問題。狀態必須是 **PASS / FAIL / BLOCKED / PENDING / SKIPPED**，不得把未測試項目標記為 PASS。

**開始執行 Phase 1；只有登入、Agent 選擇、同步授權等需要使用者互動的邊界才停下詢問。**
