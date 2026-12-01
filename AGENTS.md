# Available AI Agent Installers

This file is the **installation catalog** for AI Academic Writing. Each listed tool has its own `AGENTS.md` containing the executable installation workflow.

When a user requests a tool, select its entry below, read the linked lesson-specific `AGENTS.md` in full, and follow its instructions. Do not install every tool in the catalog automatically.

## Available Installers

### 1. Overleaf Web MCP

**Agent instructions:** [`tutorials/overleaf-mcp/AGENTS.md`](tutorials/overleaf-mcp/AGENTS.md)

**Purpose:** Install and configure the third-party `overleaf-web-mcp` server so compatible AI agents and IDEs can access the user's Overleaf projects. It supports project inspection, LaTeX file operations, compilation, and planned synchronization between local manuscript folders and Overleaf.

**What the installer does:** Detects the operating system and existing dependencies, installs the required MCP package when necessary, requires the user to run interactive sign-in manually in an external CMD, PowerShell, or Terminal (recommended), or in Antigravity's visible integrated terminal after fully restarting the IDE (agents must never launch login), asks which installed AI clients to connect, configures those clients, and runs read-only connection checks. Local manuscript synchronization is optional and requires explicit user approval.

**Use when the user asks to:** Install Overleaf MCP, connect an AI agent to Overleaf, or configure Overleaf integration for Codex, Claude Code, Antigravity, or another compatible MCP client.

**Status:** Windows Antigravity setup through workspace connection was reported successful by the instructor on 2026-12-01; independent logs and broader cross-platform validation remain pending.

## Catalog Rules

1. **Select by intent.** Match the user's request to an installer above. If the request is ambiguous, briefly describe the available installer and ask which one they want. Do not install unrelated tools.
2. **Delegate to the lesson.** Follow the linked lesson-specific `AGENTS.md` as the authoritative execution procedure. Do not replace it with assumptions or a generic installation guide.
3. **Act when authorized.** Perform environment checks and authorized installation steps if you have local terminal access. Otherwise, explain the limitation and supply the next actionable steps.
4. **Respect user control.** Never request passwords, cookies, MFA codes, or session tokens. Let the user authenticate personally. Obtain explicit approval before changing sensitive settings, accessing manuscripts, or performing remote writes or synchronization.
5. **Verify and report.** Distinguish actual success from untested configuration. Report PASS, FAIL, BLOCKED, PENDING, or SKIPPED as appropriate.
6. **Use the user's language.** These agent instructions are maintained in English, but communicate with the user in their preferred language.

## Adding Future Installers

Add one catalog entry per released lesson using the same structure: tool name, link to its `AGENTS.md`, purpose, installation scope, suitable user requests, and verification status. List only installers whose instruction files actually exist in this repository.
