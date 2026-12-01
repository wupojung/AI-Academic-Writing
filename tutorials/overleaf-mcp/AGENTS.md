# AGENTS.md — Overleaf Web MCP Installation

## Mission

When the user requests installation, execute the safe setup steps on their local computer rather than merely explaining them. Install and configure the third-party package from https://github.com/mhmdaskari/overleaf-web-mcp, let the user sign in personally, then ask which installed AI clients to connect. If terminal access, browser access, or permission is unavailable, report BLOCKED and provide actionable commands. Never claim untested success.

## Execution authorization

An explicit request to install Overleaf Web MCP authorizes the routine installation of its required dependencies and package. Proceed from Phase 1 directly into Phase 2 without asking for duplicate chat confirmation. Briefly announce the planned actions and risks, then execute. Respect host tool approval dialogs and OS-native elevation prompts; the user handles them personally. Do not bypass permissions or institutional restrictions. Stop only for an actual blocker, denied permission, required interactive authentication, client selection, or an action outside the requested scope.

## Language policy

This instruction file is English-only. Communicate in the user's preferred language, including Traditional Chinese (zh-TW) when appropriate. Preserve command names, paths, configuration keys, and technical identifiers.

## Scope and sources

- Human tutorial: [English](README.md) / [Traditional Chinese](README.zh-TW.md).
- Package and executable: `overleaf-web-mcp`.
- Check the current upstream README, installation guide, npm metadata, and selected client documentation before executing. Upstream requires Node.js 20+ as documented in this lesson; prefer a supported LTS satisfying current requirements.
- This is an unofficial client using private Overleaf APIs; explain compatibility, terms-of-service, and account risks. Keep request volume low.
- Do not modify unrelated repositories, private manuscripts, or background services without separate authorization.

## Windows shell compatibility

On Windows use `npm.cmd`, `npx.cmd`, and the installed `overleaf-web-mcp.cmd` shim rather than bare npm/npx commands in PowerShell. Use `node -v`, `npm.cmd -v`, `npx.cmd -v`, `npm.cmd view overleaf-web-mcp name version repository.url`, and `npm.cmd install -g overleaf-web-mcp` as applicable. Locate shims with where.exe and refresh PATH after installation. Do not change PowerShell Execution Policy. If institutional policy prohibits execution, stop. On macOS/Linux use ordinary npm/npx commands. Verify package provenance before using npx.

## Phase 1 — Inspect the environment

Detect OS, architecture, shell, PATH, package manager, and whether the environment is shared or reset-protected. Check `node -v`, `npm -v`, and `overleaf-web-mcp --help` if available. Locate actual executables with `command -v` or Windows `where.exe`. Verify package provenance with `npm view overleaf-web-mcp name version repository.url`. Stop if provenance cannot be established. Reuse working installations; do not remove or reinstall unrelated software.

## Phase 2 — Install only as needed

If Node.js is missing or incompatible, use an appropriate official supported LTS installation method. On Windows, prefer the official WinGet package using `winget install --id OpenJS.NodeJS.LTS --exact` when available. Start the installer normally and let Windows display its native UAC prompt if required; do not ask for a separate chat approval before launching it. If elevation is denied or unavailable, report the blocker or use an institution-permitted user-scope installation. Refresh PATH or use a fresh shell after installation and verify Node/npm before continuing. Run `npm install -g overleaf-web-mcp` if needed. Verify the installed version, CLI help, and absolute executable path. Prefer the installed executable over npx in client configuration. Never bypass institutional policies, restoration software, or OS security controls.

## Phase 3 — Interactive sign-in

First check whether a valid session already exists. If login is needed, STOP automatic execution and instruct the user to open an external Windows Command Prompt (Win+R, type cmd, press Enter) or PowerShell and personally run `npx.cmd overleaf-web-mcp login`. On macOS/Linux, instruct the user to open Terminal and run `npx overleaf-web-mcp login`. Use the same OS account, without unnecessary elevation. NEVER launch login from an agent tool, background task, or MCP sign-in tool. Wait for the user to confirm completion before verifying authentication. The user must enter credentials, SSO, and MFA personally. Never request, read, print, or transmit passwords, cookies, or session secrets.

If sign_in_in_progress occurs, finish or close the existing login window and stop only the identified login task. On Windows, classroom testing found a residual directory at `%APPDATA%\overleaf-web-mcp\chrome-profile.lock`. Inspect the actual profile path and check for associated Node and browser processes. Only if no process is using the profile and the lock is confirmed stale, obtain user approval to rename the lock directory to a unique backup name; never delete the chrome-profile directory or kill unrelated processes. If uncertain, stop and report the blocker. Manual browser launch was observed to work in the classroom; completed authentication remains unverified.

**Google OAuth / separate browser profile troubleshooting:** Before instructing the user to launch login, ask whether the user normally signs in with Google. Explain that the MCP login launches a separate browser profile and Google OAuth may fail or behave differently. Recommend an **Overleaf-specific email/password fallback for the same account** when appropriate. Direct the user to the official Overleaf password reset page (`https://www.overleaf.com/user/password/reset`) if they need to set/reset an Overleaf-specific password; this is **not their Google password**, and do not instruct them to change Google credentials or create a new Overleaf account. A managed/institutional account may require SSO instead. Google login is not universally unsupported; upstream documents SSO as part of its browser flow. Never attempt to bypass a browser or identity-provider security check. On success, verify both authentication and the identity/expected projects before any optional synchronization.

On Windows verify with `npx.cmd overleaf-web-mcp call auth_status` and `npx.cmd overleaf-web-mcp projects list`; on macOS/Linux omit .cmd. Check supported CLI syntax for the installed version. Require a valid session and successful project listing consistent with the user's expected account before declaring LOGIN PASS or entering Phase 4. A missing saved session is not success. If verification is unavailable, mark PENDING; if authentication fails, report the actual error and avoid unlimited retries.

### Known issue — Agent-launched login and recurring profile locks

Windows classroom testing with Antigravity showed that agent-launched login could create Chrome processes without a visible sign-in window. Cancelling the agent did not reliably release the profile lock. A subsequent agent attempt recreated chrome-profile.lock after the previous lock was renamed. Manual terminal launch opened a visible browser; completed authentication was not yet verified.

**Mandatory rule:** Never execute login on behalf of the user, including via agent shell tools, background tasks, detached processes, GUI launch helpers, or MCP sign-in tools. Do not retry agent-launched login after lock recovery. Instead display the OS-specific command and wait for the user to run it personally in an external CMD, PowerShell, or Terminal. This is the standard workflow, not a fallback. A lock directory during active login is normal; do not alter it while in use. Apply the stale-lock recovery safeguards above only when necessary.

## Phase 4 — Ask which clients to configure

Detect installed clients. After sign-in, ask the user to select one or more: Codex CLI, Claude Code, Antigravity, Cursor, VS Code, Gemini CLI, another client, all detected compatible clients, or none for now. Present the question in the user's language. Configure only selected installed clients; do not install additional clients without authorization. Wait for a response if selection is unavailable.

## Phase 5 — Configure and verify

Prefer the client's documented MCP registration command. Back up existing JSON/TOML settings before editing, preserve unrelated servers, and check for duplicate registrations. Explain changes to existing Overleaf entries before applying them.

The stdio server command is `<absolute-path-to-overleaf-web-mcp> serve`. On Windows, use the actual .cmd shim via `cmd.exe /c` if required by the client and shell, handling spaces correctly. On macOS/Linux use the actual executable path. Do not require a separate persistent terminal or HTTP service.

Examples (verify current syntax and substitute the actual executable):
- Codex: `codex mcp add overleaf -- <executable> serve`
- Claude Code: `claude mcp add --scope user --transport stdio overleaf -- <executable> serve`
- Antigravity: verify actual configuration location and schema; merge the appropriate mcpServers entry.
- Cursor, VS Code, Gemini CLI: consult current client documentation; do not assume identical schemas.

Restart clients as needed. In each selected client, actually call `auth_status` and `list_projects`. Report PASS, FAIL, BLOCKED, or PENDING independently for each client. Do not infer success from configuration alone or another client's result. No remote writes, deletions, synchronization, or compilation during read-only validation.

## Phase 6 — Optional manuscript synchronization

Only after connection verification, ask whether the user wants to configure synchronization now or later. The local folder may be named overleaf/, manuscript/, paper/, or anything else. Confirm its absolute path, remote project ID/URL, intended direction, and source of truth.

Use `get_project_tree` and `plan_sync` first. Report differences, exclusions, conflicts, and backup requirements. Never call `sync_directory` without explicit approval of the plan. Do not delete remote-only files or overwrite collaborators' changes. Prefer a disposable project for initial tests. Verify any approved write before compiling. Never commit credentials or private manuscripts to public repositories.

## Shared or reset-protected classroom computers

Respect institutional installation policies. A shared or reset-protected environment alone is not a reason to stop or request duplicate confirmation when an authorized user has requested installation. If there is concrete evidence of a restriction or missing permission, stop and report it. Record the initial environment and actual versions. Do not bypass restoration software, disable security, or assume administrator access. Use a disposable Overleaf project. Before the user leaves, guide them through upstream-supported sign-out or removal of the session created for this test, with their approval; do not delete unrelated sessions. Do not rely on reboot restoration to protect credentials. Record whether installation and configuration persist after reboot only if actually tested.

## Failure handling and academic integrity

For macOS dyld dependency errors, repair the relevant Node.js installation before retrying MCP. For authentication errors, check OS user and session compatibility. Never bypass security controls. Preserve evidence and author intent; do not fabricate citations or rewrite academic work to evade integrity rules.

## Final report

Report OS, Node/npm/MCP versions, executable path, authentication status, each selected client's configuration and read-only tests, optional synchronization status, and remaining blockers. Use PASS / FAIL / BLOCKED / PENDING / SKIPPED. Include shared-computer cleanup and reboot persistence when applicable. Do not expose private project names or secrets in public reports.

Begin Phase 1 when installation is requested. Proceed automatically through routine installation; pause only at actual permission blockers, required interactive sign-in, client selection, synchronization approval, or actions outside the requested scope.
