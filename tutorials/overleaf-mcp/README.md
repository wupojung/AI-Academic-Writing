# Lesson 01 | Overleaf Web MCP: Installation, Sign-in, and AI Agent Integration

**English** | [繁體中文](README.zh-TW.md)

**Step-by-step installation guide (HackMD, Traditional Chinese):** [Overleaf Web MCP illustrated tutorial](https://hackmd.io/@wupojung/Overleaf-Web-MCP)

> **Goal:** Install Node.js and Overleaf Web MCP on Windows, macOS, or Linux, connect an AI client such as Codex, Claude Code, or Antigravity, and verify read-only access before deciding whether to synchronize a local LaTeX project.

**Agent-assisted setup:** Give this lesson's [AGENTS.md](AGENTS.md) to an AI agent with local terminal access. Ask it to install Overleaf MCP, guide you to run sign-in manually in a visible terminal, and then ask which AI clients to configure.

[Repository home](../../README.md) · [Agent installer catalog](../../AGENTS.md)

## Contents

- 1. Understanding MCP and the upstream tool
- 2. Prepare the environment
- 3. Install Overleaf Web MCP
- 4. Sign in through the browser
- 5. Choose AI clients to connect
- 6. Read-only connection test (required)
- 7. Optional: synchronize a local manuscript
- 8. Troubleshooting
- 9. Classroom exercise

## 1. Understanding MCP and the upstream tool

[MCP (Model Context Protocol)](https://modelcontextprotocol.io/) enables compatible AI clients to call external tools. This lesson uses the third-party, MIT-licensed [mhmdaskari/overleaf-web-mcp](https://github.com/mhmdaskari/overleaf-web-mcp), not an official Overleaf MCP server. It supports sign-in, project access, compilation, folder comparison, and synchronization.

Connection architecture (rendered by GitHub using Mermaid):

```mermaid
flowchart TB
    subgraph PC["User computer (Windows / macOS / Linux)"]
        A["AI Client<br/>Codex / Claude Code / Antigravity / Cursor"]
        M["Overleaf Web MCP<br/>overleaf-web-mcp serve"]
        F["Local LaTeX project folder<br/>overleaf/, manuscript/, or custom name"]
        A -->|"Launch and call tools via stdio"| M
        M -.->|"Read local files and plan synchronization"| F
    end
    O["Online Overleaf project"]
    M <-->|"Access through authenticated session"| O
    F -.->|"Compare via MCP; sync only after approval"| M
```

The local folder can have any name, such as `overleaf/`, `manuscript/`, or `paper/`. Specify the correct absolute local path and corresponding Overleaf project. Dashed lines represent optional file operations and synchronization planning, not automatic file watching or real-time synchronization.

**There is no need to keep a separate terminal running `serve`.** Each client normally starts its own stdio subprocess. This is not a shared persistent HTTP server.

> **Risk notice:** The upstream tool uses private Overleaf web APIs, which may change without notice. Automation may conflict with service terms and carry account risks. Use a disposable project, keep requests infrequent, and maintain backups. Features remain subject to the account's plan.

## 2. Prepare the environment

Requirements: a local computer, an Overleaf account, Chrome/Chromium/Edge/Brave, Node.js 20+ (prefer a currently supported LTS), and at least one stdio-compatible MCP client.

Check in Windows PowerShell or a macOS/Linux terminal:

```sh
node -v
npm -v
```

If missing, install LTS from the [official Node.js website](https://nodejs.org/). Windows users may follow official WinGet instructions; macOS users may use Homebrew:

```sh
brew install node
```

Reuse a working installation. If macOS reports `dyld: Library not loaded`, repair Node.js dependencies first; for example, consider `brew reinstall node` if Node was installed with Homebrew.

## 3. Install Overleaf Web MCP

Verify the package source:

```sh
npm view overleaf-web-mcp name version repository.url
```

Install globally and check the CLI:

```sh
npm install -g overleaf-web-mcp
overleaf-web-mcp --help
```

Locate the executable on Windows CMD / PowerShell:

```powershell
where.exe overleaf-web-mcp
where.exe node
```

On macOS / Linux:

```sh
command -v overleaf-web-mcp
command -v node
```

Use the actual executable path in client configuration. On Apple Silicon it might be `/opt/homebrew/bin/overleaf-web-mcp`, but verify your own path. A global installation avoids requiring each client to resolve the package via `npx`; this does not mean npx always downloads it again.

## 4. Sign in through the browser

**Windows (CMD or PowerShell, user-operated)**

External terminal (recommended): Press `Win + R`, type `cmd`, and press Enter, or open PowerShell yourself. Run the following command yourself under your normal OS account. Do not let the agent launch login in a background task.

```powershell
npx.cmd overleaf-web-mcp login
```

**macOS / Linux (open Terminal yourself)**

```sh
npx overleaf-web-mcp login
```

Classroom testing found that PowerShell may block npm.ps1 / npx.ps1. Use npm.cmd / npx.cmd on Windows (or the installed overleaf-web-mcp.cmd shim). Do not change Execution Policy. Use npm.cmd for the npm commands in sections 2 and 3 on Windows as well.

After signing in, verify on Windows:

```powershell
npx.cmd overleaf-web-mcp call auth_status
npx.cmd overleaf-web-mcp projects list
```

On macOS/Linux omit .cmd. Require valid authentication and a project list consistent with the expected account. A running background task does not establish browser visibility or successful login. The agent must not launch login itself. Notify it after manual sign-in so it can verify authentication. On 2026-12-01 the instructor reported successful Windows Antigravity setup through workspace connection; independent execution logs are not available. For sign_in_in_progress, finish or close the existing sign-in window before retrying.

Complete email/password, SSO, or MFA yourself in the dedicated browser window. Never send credentials, cookies, or session data to an AI chat.

### Recommended for classroom tests: use an Overleaf-specific password

**If you usually select “Log in with Google,” prepare an email/password fallback before running the MCP login.** The browser launched by `overleaf-web-mcp login` uses a separate browser profile, so Google OAuth or SSO may behave differently from your everyday browser. During classroom testing, Google sign-in has sometimes failed to establish a usable session; this is an observed compatibility issue, **not proof that Google login is universally unsupported**. The upstream project documents normal browser-based login including SSO.

To prepare the fallback: sign in to your **existing** Overleaf account via your normal browser; check its account settings and primary email; if needed, use Overleaf's official [password reset form](https://www.overleaf.com/user/password/reset) to **set or reset the password for the same account**. Then use your primary Overleaf email and that **Overleaf-specific password** in the MCP-opened login browser. Do **not** change your Google Account password or create a separate Overleaf account merely to fix this.

On an institutional/managed Overleaf account, password login may be unavailable; follow the institution's supported sign-in flow or ask its administrator. After signing in, explicitly verify `auth_status` and `list_projects`. If the project list is missing or unexpectedly different, check that you authenticated to the **same account** before attempting any sync.

Never type passwords into an AI chat, save them in a GitHub repository, or bypass Google/browser security warnings. On shared or reset-protected machines, clean up the MCP session using the upstream-supported procedure before leaving.

Your everyday browser session may differ from the MCP session. The upstream documentation notes that sessions may expire after inactivity. If you encounter `AUTH_EXPIRED`, repeat login, restart the MCP client, and verify access.

### Known issue: agent-launched login and recurring profile locks

Windows classroom testing with Antigravity found that agent-launched Chrome processes did not reliably display a sign-in window. Cancelling the agent left a lock, and another agent attempt recreated chrome-profile.lock after the old lock was renamed. Manual launch opened a visible browser. The instructor subsequently reported successful setup through workspace connection on 2026-12-01.

**Agents must never launch login**, including via background tasks, agent shell tools, detached processes, or MCP sign-in tools. Do not retry agent-launched login after lock recovery. External CMD or PowerShell is recommended (Terminal on macOS/Linux). Alternatively, after installation, fully close and restart Antigravity, open its visible integrated terminal, and personally type the section 4 command. This alternative was reported successful by the instructor; restarting may refresh inherited PATH/environment variables, but the precise cause was not isolated. Notify the agent after login. If the integrated terminal fails, use an external terminal. A lock during active login is normal; never move an active lock.

### Stale login lock (Windows)

If `sign_in_in_progress` persists after cancellation, inspect `%APPDATA%\overleaf-web-mcp\chrome-profile.lock` and associated Node/Chrome processes. Only after confirming no process uses the profile and the lock is stale, obtain user approval to rename the lock directory to a unique backup name. Do not delete `chrome-profile` or terminate unrelated processes.

## 5. Choose AI clients to connect

Configure only the clients you already use.

### Codex CLI

macOS/Linux example:

```sh
codex mcp add overleaf -- /opt/homebrew/bin/overleaf-web-mcp serve
codex mcp list
```

Replace the executable path with the one discovered in section 3. On Windows, use `cmd.exe /c` with the actual `.cmd` shim as appropriate for the installed client and shell.

### Claude Code

macOS/Linux example:

```sh
claude mcp add --scope user --transport stdio overleaf -- /opt/homebrew/bin/overleaf-web-mcp serve
claude mcp list
```

Replace the path. If syntax differs, consult the [current Claude Code MCP documentation](https://code.claude.com/docs/en/mcp).

### Antigravity IDE (illustrative configuration)

Merge the following into the IDE's MCP configuration:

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

On Windows, the IDE may need `cmd.exe` with `/c` to invoke the actual `overleaf-web-mcp.cmd` shim. Preserve existing MCP settings and restart the IDE before testing.

### Cursor, VS Code, Gemini CLI, and others

Configuration schemas differ. Consult the client's current documentation and the [upstream installation guide](https://mhmdaskari.github.io/overleaf-web-mcp/install/) before configuring stdio `overleaf-web-mcp serve`.

## 6. Read-only connection test (required)

Ask the configured agent:

> Call Overleaf MCP's auth_status tool, then list_projects if the session is valid. Perform a read-only test. Do not create, modify, synchronize, or delete projects.

**Success criteria:** the client starts the MCP server, authentication is valid, and the project list returns successfully, even if empty.

For `AUTH_EXPIRED`, repeat section 4. If only one client fails, check its executable path, OS user, session, and configuration separately.

## 7. Optional: synchronize a local manuscript

Example layout; the folder name is arbitrary:

```text
overleaf/  # Example; manuscript/, paper/, or a custom name also works
├── main.tex
├── references.bib
├── sections/
│   ├── 01_introduction.tex
│   └── 02_methodology.tex
└── figures/
```

Give the agent the local folder and correct Overleaf project URL. Use read-only `get_project_tree` and `plan_sync` to inspect differences first. Confirm the source of truth and proposed additions, replacements, or deletions. `sync_directory` is a write operation and must not be invoked immediately.

Suggested prompt:

> Inspect my local LaTeX project and the specified Overleaf project. Read the remote tree and generate a plan_sync comparison. Do not synchronize, delete, overwrite, or modify files yet. Report differences, conflicts, exclusions, and a backup plan. Wait for my approval before applying changes, then verify and compile.

Exclude `.git/`, credentials, sessions, API keys, temporary build files, and unnecessary private research data. Never upload private manuscripts to a public repository accidentally.

## 8. Troubleshooting

Read-only diagnostics: run `npx.cmd overleaf-web-mcp doctor` on Windows or `npx overleaf-web-mcp doctor` on macOS/Linux; optionally append the target project ID. This upstream diagnostic does not modify manuscripts.

| Symptom | Action |
| --- | --- |
| `AUTH_EXPIRED` | Follow section 4 and verify authentication |
| `sign_in_in_progress` | Finish or close the existing sign-in window |
| PowerShell PSSecurityException | Use npm.cmd / npx.cmd; do not change Execution Policy |
| CLI not found | Check global installation, PATH, and executable location |
| Node.js `dyld` error | Repair Homebrew Node.js dependencies first |
| IDE cannot find MCP | Check schema, absolute path, and restart the IDE |
| Cannot list projects | Check `auth_status`, session, and account permissions |
| Initial sync may overwrite content | Run `plan_sync`, back up, and obtain approval |

## 9. Classroom exercise

1. Run `node -v`, `npm -v`, and `overleaf-web-mcp --help`.
2. Sign in to Overleaf in the browser.
3. Configure one AI client.
4. Test `auth_status` and `list_projects` in read-only mode.
5. Optionally use a disposable project to practice `plan_sync`. Do not write to a real manuscript without approval.

**Shared or reset-protected classroom computers:** Confirm institutional installation permission, record initial environment and versions, and use a disposable project. Before leaving, follow upstream guidance to sign out or clear the session created during this test. Do not rely on restoration software to protect credentials. After reboot, check whether installation and configuration persist. Physical testing is still pending.

**Completion criteria:** Explain the Agent → MCP server → Overleaf relationship and demonstrate a successful read-only project query.

---

### References

- [Overleaf Web MCP upstream repository](https://github.com/mhmdaskari/overleaf-web-mcp)
- [Upstream installation guide](https://mhmdaskari.github.io/overleaf-web-mcp/install/)
- [Upstream tool reference](https://mhmdaskari.github.io/overleaf-web-mcp/tools/)
- [Node.js](https://nodejs.org/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

This independent educational guide does not claim that every OS and IDE combination has passed physical testing.
