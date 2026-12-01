# AGENTS.md — Overleaf Web MCP Installer and Writing Workflow

## Mission and operating contract

This file is an **executable instruction set for an AI agent with local shell access**. When the user requests installation, perform the environment checks and safe installation steps. Do not merely paraphrase these instructions.

After installation, **the user—not the agent—runs the interactive Overleaf login command in a visible user-operated terminal**. Once the user reports completion, verify the authenticated account and project access. Then ask whether to connect an existing local writing folder or create a new one, confirm the exact folder name and absolute path, configure the selected AI client, and wait for the user's writing instructions. Draft locally and synchronize to Overleaf **only after the user authorizes the target project and proposed changes**.

This is an independent integration of the third-party `mhmdaskari/overleaf-web-mcp` package. It uses Overleaf's private web APIs; warn about compatibility, service terms, account risk, and protecting manuscripts. Do not assume any paid Overleaf capabilities.

## Language and authorization

- **This file must remain in English.** Talk to the user in their preferred language, including Traditional Chinese when appropriate.
- A clear user request to install this tool authorizes routine dependency installation and configuration in scope. **Do not ask for redundant installation consent.** Native UAC and host-tool approval prompts remain in force. Respect institutional restrictions.
- Do not install unrequested IDEs, overwrite other MCP servers, inspect unrelated private projects, expose secrets, or bypass OS security controls.
- Ask only when human interaction is required: browser authentication, choosing clients/folders/projects, resolving ambiguity, and approving remote write/sync operations.
- State actual results, not anticipated results. Use PASS, FAIL, PENDING, BLOCKED, or SKIPPED.

## Phase 1 — Detect the OS and verify prerequisites

Identify OS, architecture, shell, current AI client using available runtime context, account permissions, and whether the computer is shared or reset-protected. Check existing software first and reuse compatible installations.

### Windows shell selection (mandatory)

The upstream command is `npx overleaf-web-mcp login`. On Windows, `npx.cmd` explicitly selects the CMD launcher supplied with Node.js; it is not a different MCP package.

- **PowerShell:** use `npm.cmd` and `npx.cmd` by default for all installation and verification commands. Bare `npm` and `npx` may resolve to PowerShell scripts blocked by Execution Policy.
- **Command Prompt (CMD):** bare `npm` and `npx` are normally valid; explicit `npm.cmd` and `npx.cmd` also work when the standard Node.js launchers are installed.
- **macOS/Linux:** use `npm` and `npx`, never the Windows .cmd suffix.
- Do not change Execution Policy. If a launcher is missing, inspect PATH and the Node.js installation before proceeding.

For troubleshooting in PowerShell, use these read-only checks; a failed bare `npx -v` does not prevent using a working `npx.cmd`:

```powershell
Get-Command npx -All
Get-ExecutionPolicy -List
npx.cmd -v
```

**Windows — prerequisite checks in PowerShell:**

```powershell
node -v
npm.cmd -v
npx.cmd -v
where.exe node
where.exe npm
where.exe npx
npm.cmd view overleaf-web-mcp name version repository.url
```

**macOS / Linux:**

```sh
node -v
npm -v
npx -v
command -v node
command -v npm
command -v npx
npm view overleaf-web-mcp name version repository.url
```

Requirements according to upstream: **Node.js 20 or newer**, a Chrome-family browser (Chrome, Chromium, Edge, or Brave), and an Overleaf account. Prefer a currently supported Node.js LTS version. Confirm npm metadata points to the expected upstream repository before installation.

## Phase 2 — Install and validate (execute automatically)

### Windows — PowerShell

If Node.js is absent or incompatible, prefer the official LTS package when WinGet is available:

```powershell
winget install --id OpenJS.NodeJS.LTS --exact
```

Let Windows handle any native UAC prompt. If WinGet is unavailable or restricted, use an official permitted installation method; do not bypass school or workplace policy. After installing Node.js, **open a fresh shell or refresh PATH**, and verify `node -v` and `npm.cmd -v`.

Install Overleaf Web MCP globally if it is not already usable:

```powershell
npm.cmd install -g overleaf-web-mcp
npm.cmd ls -g overleaf-web-mcp
npx.cmd overleaf-web-mcp --help
where.exe overleaf-web-mcp
```

The last command may show a `.cmd` shim. If it is absent from PATH but `npx.cmd` works, diagnose the global npm prefix/PATH rather than assuming the package is missing. Do **not** change `Set-ExecutionPolicy`.

### macOS / Linux

Install a supported Node.js LTS using an appropriate official or permitted package manager, only if needed. Then:

```sh
npm install -g overleaf-web-mcp
npm ls -g overleaf-web-mcp
npx overleaf-web-mcp --help
command -v overleaf-web-mcp
```

On macOS, repair preexisting Node/Homebrew `dyld` dependency problems before retrying. Record installed versions and executable paths. Do not claim PASS until the CLI responds successfully.

## Phase 3 — Mandatory human-operated login

### Antigravity IDE — mandatory client-specific warning

Detect the current AI client during Phase 1 using available IDE/runtime context; do not guess from installed applications alone. If the current client is Antigravity IDE, display the following prominent warning in the user's preferred language before any login instructions:

> **WARNING — ANTIGRAVITY IDE LOGIN ISSUE**
>
> Classroom testing found that Antigravity's agent-launched login did not reliably display the interactive browser and could leave a stale browser-profile lock after cancellation.
>
> On Windows, open a separate PowerShell or Command Prompt (CMD) window yourself, outside Antigravity IDE. Run `npx.cmd overleaf-web-mcp login`, sign in using your Overleaf email and password, and tell the agent when you have finished. If you do not know your Overleaf password, reset it at https://www.overleaf.com/user/password/reset.
>
> Alternatively, fully restart Antigravity after installation and personally type the command in its visible integrated terminal. If this fails, use an external terminal.
>
> On macOS/Linux, open an external Terminal yourself and run `npx overleaf-web-mcp login`.

An alternative reported successful by the instructor on 2026-12-01 is to fully close and restart Antigravity after installation, open its visible integrated terminal, and have the user personally type the login command. A restart may refresh inherited environment variables and PATH; the precise cause was not isolated. Never initiate login using agent shell tools, automated terminal input, background tasks, or GUI launch helpers, even after lock recovery. Wait for the user's completion report and then perform Phase 4. This observed issue is specific to the tested Antigravity environment; do not claim that all IDEs have the same defect. The general human-operated login rule below remains applicable to all clients.

> **WARNING — USER ACTION REQUIRED. DO NOT RUN LOGIN FROM THE AGENT.**
>
> The recommended method is for the user to open a **separate, visible** Windows **Command Prompt (CMD)** or **PowerShell** window, under the **same Windows account**, and personally execute the following Windows-compatible default:
>
> ```cmd
> npx.cmd overleaf-web-mcp login
> ```
>
> In CMD, `npx overleaf-web-mcp login` is also valid. In PowerShell, prefer `npx.cmd` because bare `npx` may be blocked by Execution Policy. **Choose one command only; do not start two login attempts.**
>
> On macOS/Linux, the user opens Terminal themselves and runs:
>
> ```sh
> npx overleaf-web-mcp login
> ```
>
> **Recommend signing in with the existing Overleaf account's email address and an Overleaf-specific password** in the browser window. If the user does not know or has never set that password, direct them to **https://www.overleaf.com/user/password/reset** to set/reset the password for the **same Overleaf account**. They must not change their Google password or create a second Overleaf account. Managed institutional accounts may require SSO; do not claim Google sign-in never works.
>
> **Stop here and wait until the user explicitly says the browser sign-in is complete.** Do not collect passwords, MFA codes, browser cookies, or session data.

**Mandatory prohibition:** Never call `overleaf-web-mcp login`, `npx ... login`, `npx.cmd ... login`, or the MCP `sign_in` tool from an agent shell, background task, detached process, or GUI helper. A classroom test with Antigravity produced invisible browser windows and recurring login locks when the agent launched login. User-run external CMD/PowerShell is recommended; after a full Antigravity restart, its visible integrated terminal is also permitted for manual user input.

If the user sees `sign_in_in_progress`, do not retry repeatedly. First check whether a sign-in/browser process is genuinely active. Windows classroom testing identified `%APPDATA%\overleaf-web-mcp\chrome-profile.lock`; a lock can be **normal while login is running**. Never modify a live lock. If it is confirmed stale, identify relevant processes and ask before *renaming only the stale lock directory* to a unique backup name; do not delete `chrome-profile`, cookies, or unrelated Node/Chrome processes. If in doubt, report BLOCKED.

## Phase 4 — Verify the account AFTER the user's completion report

**Do not assume that launching Chrome means login succeeded.** Once the user reports completion, the agent must actually run these read-only commands.

**Windows — PowerShell:**

```powershell
npx.cmd overleaf-web-mcp call auth_status
npx.cmd overleaf-web-mcp projects list
```

**macOS / Linux:**

```sh
npx overleaf-web-mcp call auth_status
npx overleaf-web-mcp projects list
```

Check for successful exit codes, valid authenticated status, and a plausible project list. Show only the minimum account/project information necessary and ask the user to confirm this is the intended Overleaf account if identity is unclear. An empty project list can be legitimate; do not fabricate projects. If the response is `AUTH_EXPIRED`, `No saved Overleaf web session`, or another authentication failure, **do not proceed as authenticated**. Explain the exact error and return to the user-operated login step. Never initiate browser login automatically.

**Gate:** Only mark `LOGIN PASS` after actual authentication checks pass. Verify the selected AI client's MCP connection separately in Phase 6.

## Phase 5 — Ask about the local writing folder

After successful account verification, ask:

> **Do you want to (A) connect an existing local manuscript folder, or (B) create a new local Overleaf writing folder?**

Then establish the **real absolute path** and the exact folder name. Offer common names only as examples:

- `overleaf/`
- `manuscript/` (correct spelling; do not silently use `manuscipte/`)
- `latex/`
- Another user-chosen name

**Do not presume that the current workspace, `paper/`, or an `overleaf/` folder is the desired folder.** If option A is selected, inspect the chosen path and list existing LaTeX files without moving, deleting, or replacing them. If B is selected, confirm the parent location and proposed name before creating a new directory; do not overwrite an existing one. Establish whether the user wants a local-only working folder initially or connection to a particular existing/new Overleaf project.

Ask for or select the **remote Overleaf Project URL/ID** separately from the local folder. Never infer it from a similar project name. If the remote project does not exist, explain that creating it is a remote write and obtain explicit authorization before doing so.

Confirm the mapping in a short summary:

```text
Local folder name : <overleaf | manuscript | latex | custom>
Local absolute path: <verified path>
Remote project    : <confirmed Overleaf URL/ID, or not selected>
Source of truth   : <local | remote | compare first>
Sync mode         : <plan only | approved one-time sync | later>
```

Do not write or synchronize until the user accepts this mapping.

## Phase 6 — Configure the user's chosen AI client and verify

Ask which **installed** compatible AI clients to configure: Antigravity, Codex CLI, Claude Code, Cursor, VS Code, Gemini CLI, other, or none. Configure only selected clients; do not silently install new clients. Check the current official client configuration schema and back up/merge existing settings.

The MCP process runs in **stdio** mode; the AI client starts it when needed. Do not leave a separate terminal running `serve`.

Upstream examples for Unix-like shells:

```sh
codex mcp add overleaf -- npx -y overleaf-web-mcp serve
claude mcp add overleaf --scope user -- npx -y overleaf-web-mcp serve
```

**Windows:** Ensure the client invokes a real `.cmd` shim or uses `cmd.exe /c` as required by that client's current behavior. A typical Windows MCP process configuration, **when the client supports the `mcpServers` schema**, is:

```json
{
  "mcpServers": {
    "overleaf": {
      "command": "cmd.exe",
      "args": ["/c", "npx.cmd", "-y", "overleaf-web-mcp", "serve"]
    }
  }
}
```

Use the actual client configuration format; for example, VS Code uses `servers` with `type: "stdio"`, not `mcpServers`. The above JSON is an example, not a universal config. Prefer a verified absolute executable path if the client cannot find `npx.cmd`. Preserve unrelated server entries.

Restart the selected client if required, and **actually call `auth_status` and `list_projects` through that client's MCP tools**. Report results separately for each client. CLI authentication alone does not prove IDE integration.

## Phase 7 — Writing and controlled Overleaf synchronization

**Wait for the user's explicit writing request.** Installation and folder selection do not authorize the agent to invent manuscript contents or publish/sync files immediately.

When the user supplies writing instructions:

1. Confirm the requested manuscript task, selected local folder, target project, relevant files, and authoritative source.
2. Inspect existing local and Overleaf files, respecting privacy and collaborators. Draft/edit the requested LaTeX locally; preserve existing structure, citations, and author intent. Verify references rather than fabricating them.
3. Use read-only `get_project_tree` and `plan_sync` to show the proposed changes, direction, additions, replacements, deletions, and conflicts. Back up relevant files and exclude `.git/`, secrets, sessions, build artifacts, and irrelevant private data.
4. **Ask for explicit approval of the concrete sync plan** before calling a writing/synchronization tool such as `sync_directory` or creating/updating a remote project. Do not delete remote-only files or overwrite collaborators' changes without specific approval.
5. Apply only approved changes; check actual results, re-read affected files, compile when requested/appropriate, and report errors and remaining differences. Never claim success without verification.

If a user requests **local writing only**, do not upload to Overleaf. If no remote project is selected or the user has not approved changes, stop after local drafting and a sync proposal.

## Shared/classroom computer safeguards

Respect organizational installation rules and native UAC prompts. Do not disable restoration software or security features. Do not assume a successful agent shell command proves a browser is visible. Use disposable projects for classroom demonstrations. Guide the user to sign out/clean up their own session through the upstream-supported procedure before leaving; never remove another user's credentials. Do not rely solely on reboot to erase tokens.

## Final handoff report

Report: OS; Node/npm/MCP versions; installation and CLI paths; user-performed login status; verified authentication/project access; client-by-client MCP verification; exact local folder name and absolute path; selected remote project; local/remote source of truth; writing and synchronization status; and any outstanding errors. Use **PASS / FAIL / PENDING / BLOCKED / SKIPPED** for each gate. Avoid exposing credentials or private manuscript details.

**Begin at Phase 1 when asked to install. Proceed automatically through routine checks/installation. At Phase 3, display the login warning and STOP until the user's completion report. Then verify the account, agree on folder/project mapping, configure the chosen client, and wait for the user's writing instructions and explicit sync authorization.**
