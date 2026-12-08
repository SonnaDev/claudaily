---
title: "How to Fix Common Claude Code Errors (15 Solutions)"
description: "Claude Code not working? Learn how to fix common installation, authentication, network, MCP and configuration errors with practical solutions."
date: 2026-12-08
updated: 2026-12-08
category: "tutorial"
difficulty: "Beginner"
estimatedTime: "12 mins"
prerequisites:
  - "Claude Code installed (or attempting to install)"
  - "Terminal (macOS/Linux) or PowerShell / CMD (Windows)"
tags: ["claude-code", "troubleshooting", "anthropic", "developer-tools", "claude-ai"]
sources:
  - title: "Claude Code Troubleshooting, Anthropic Docs"
    url: "https://code.claude.com/docs/en/troubleshooting"
  - title: "Claude Code Setup, Anthropic Docs"
    url: "https://code.claude.com/docs/en/setup"
  - title: "Claude Code Authentication, Anthropic Docs"
    url: "https://code.claude.com/docs/en/authentication"
  - title: "Claude Code Changelog, Anthropic Docs"
    url: "https://code.claude.com/docs/en/changelog"
---

Claude Code errors usually stem from one of four areas: **installation and `PATH` setup**, **authentication**, **network or API limits**, or **local project configuration** (`CLAUDE.md`, `.mcp.json`, or permissions).

The fastest way to fix any issue is to **read the exact error message, check your environment and version, and apply the targeted fix below**. Because commands vary by operating system and installation method (native installer vs. `npm`), this guide separates Windows, macOS, and Linux steps wherever they differ.

---

## Before You Start: Basic Claude Code Diagnostics

Before diving into individual fixes, run these quick checks to pinpoint where the failure is happening:

1. **Check if Claude Code is installed and check the version:**
   ```bash
   claude --version
   ```
2. **Run the built-in diagnostic tool:**
   - Outside a session:
     ```bash
     claude doctor
     ```
   - Inside an active session: type `/doctor` (checks skills, hooks, MCP servers, and `CLAUDE.md` health).
3. **Confirm your current working directory:**
   - macOS / Linux: `pwd`
   - Windows (PowerShell): `Get-Location`
4. **Check your OS and shell:**
   - macOS / Linux: `uname -a && echo $SHELL`
   - Windows (PowerShell): `$PSVersionTable.PSVersion`
5. **Check official service status & docs:** If you suspect an outage, check [status.claude.com](https://status.claude.com) and the [official Claude Code troubleshooting docs](https://code.claude.com/docs/en/troubleshooting).

---

## 15 Common Claude Code Errors and How to Fix Them

### Error 1: `claude: command not found` (or Not Recognized)

**What you may see**
- macOS / Linux: `zsh: command not found: claude` or `bash: claude: command not found`
- Windows: `'claude' is not recognized as an internal or external command, operable program or batch file.`

**Why it happens**  
Your shell cannot find the `claude` binary in your system `PATH`, or you haven't opened a fresh terminal window since installing.

**How to fix it**
1. **Close all open terminal windows** and open a brand-new terminal (`PATH` updates only apply to new sessions).
2. Re-run the official native installer for your OS:
   - **macOS / Linux / WSL:**
     ```bash
     curl -fsSL https://claude.ai/install.sh | bash
     ```
   - **Windows (PowerShell):**
     ```powershell
     irm https://claude.ai/install.ps1 | iex
     ```
3. If you installed via `npm`, verify your global npm `bin` directory is in your `PATH` (`npm config get prefix`).

**How to verify the fix**  
Run `claude --version`. It should return the installed version number.

**If it still doesn't work**  
See our [Windows 11 Claude Code installation guide](/tutorials/how-to-install-claude-code-on-windows-11) or check the [Claude Code setup docs](https://code.claude.com/docs/en/setup).

---

### Error 2: Claude Code Installation Failed

**What you may see**  
Illustrative examples: `curl: (7) Failed to connect`, script execution policy errors in PowerShell, or an incomplete download.

**Why it happens**  
Network interruptions, corporate firewalls blocking `claude.ai`, or PowerShell's default execution policy blocking remote scripts.

**How to fix it**
1. **Windows PowerShell:** If `irm https://claude.ai/install.ps1 | iex` is blocked by execution policy, use the **Command Prompt (CMD)** installer instead:
   ```cmd
   curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
   ```
2. **macOS / Windows package managers:** Use an alternative official method:
   - macOS: `brew install --cask claude-code`
   - Windows: `winget install Anthropic.ClaudeCode`

**How to verify the fix**  
Open a new terminal and run `claude doctor`.

**If it still doesn't work**  
Check whether a VPN or corporate proxy is blocking `claude.ai` and consult the [official setup documentation](https://code.claude.com/docs/en/setup).

---

### Error 3: Node.js or `npm` `EACCES` Permission Errors

**What you may see**  
`npm ERR! code EACCES` or `permission denied` when installing or updating via `npm`.

**Why it happens**  
Older guides recommend `npm install -g @anthropic-ai/claude-code`, which fails if your global `npm` directory is owned by `root` or requires Node.js 18+.

**How to fix it**
1. **Switch to the native installer** (recommended by Anthropic—it does not require Node.js or `npm`).
2. If you must use `npm`, **do not use `sudo`**. Instead, use a Node version manager (`nvm`) or configure a user-owned npm prefix:
   ```bash
   mkdir -p ~/.npm-global
   npm config set prefix '~/.npm-global'
   ```
   Add `~/.npm-global/bin` to your shell `PATH`.

**How to verify the fix**  
Run `claude --version` without `sudo`.

**If it still doesn't work**  
Check `node -v` (must be Node 18+ for `npm` installs) or switch to the native installer.

---

### Error 4: Claude Code Version Mismatch or Outdated Build

**What you may see**  
Missing slash commands, unexpected bugs, or prompts to update.

**Why it happens**  
You are running an older build, or you have both a legacy `npm` install and a native install on your machine.

**How to fix it**
1. Update Claude Code using the built-in command:
   ```bash
   claude update
   ```
2. Check which binary your shell is actually running:
   - macOS / Linux: `which claude`
   - Windows (PowerShell): `Get-Command claude`

**How to verify the fix**  
Run `claude --version` and confirm it matches the latest release in the [Claude Code Changelog](https://code.claude.com/docs/en/changelog).

**If it still doesn't work**  
Uninstall the duplicate `npm` package (`npm uninstall -g @anthropic-ai/claude-code`) if you migrated to the native installer.

---

### Error 5: Login, OAuth, or Sign-In Loop (`403 Forbidden`)

**What you may see**  
Browser authentication hangs, loops back to login, or fails with `403 Forbidden` / callback timeout.

**Why it happens**  
The browser OAuth callback cannot reach the local CLI—often due to a VPN, corporate firewall, remote SSH session, or devcontainer.

**How to fix it**
1. Temporarily disconnect from your VPN or ensure `localhost` callbacks aren't blocked.
2. Inside Claude Code, run `/login` to restart authentication.
3. If the browser does not open automatically, press `c` to copy the login URL and paste it manually into your browser.

**How to verify the fix**  
Claude Code displays your authenticated account and returns to the interactive prompt.

**If it still doesn't work**  
Review the [Claude Code authentication docs](https://code.claude.com/docs/en/authentication) for headless/SSH or third-party cloud (Bedrock/Vertex/Foundry) setups.

---

### Error 6: `401 Unauthorized` or Invalid API Key

**What you may see**  
`API Error: 401 Unauthorized` or invalid credentials.

**Why it happens**  
An expired, mistyped, or revoked `ANTHROPIC_API_KEY` environment variable is overriding your Claude subscription login.

**How to fix it**
1. Check if `ANTHROPIC_API_KEY` is set in your shell:
   - macOS / Linux: `echo $ANTHROPIC_API_KEY` (only check if non-empty; never share the key).
   - Windows (PowerShell): `$env:ANTHROPIC_API_KEY`
2. If you want to use your **Claude Pro/Max/Team subscription** instead of an API key, unset the environment variable (`unset ANTHROPIC_API_KEY` on macOS/Linux) and run `/login`.
3. If you *intend* to use an API key, generate a fresh one in the Claude Console and export it:
   ```bash
   export ANTHROPIC_API_KEY="sk-ant-your-key-here"
   ```

**How to verify the fix**  
Send a simple prompt like `Hello` in Claude Code.

**If it still doesn't work**  
Verify your organization's API key permissions in the Claude Console.

---

### Error 7: Subscription Usage Limit Reached

**What you may see**  
`Claude usage is rate limited right now`, `You've used 90% of your session limit`, or `Your monthly spend limit is set to 0`.

**Why it happens**  
You hit your 5-hour rolling session cap or weekly cap (shared across Claude.ai, Desktop, and Claude Code), and pay-as-you-go usage credits are disabled.

**How to fix it**
1. Check your status with `/usage` or in **Settings > Usage** on Claude.ai.
2. Run `/compact` to shrink conversation context, or start a fresh session.
3. For full details on fixing `"monthly spend limit is set to 0"` and `/limit-reset`, see our dedicated guide: [Claude Usage Limit Reached: 8 Fixes](/tutorials/claude-usage-limit-reached-8-fixes).

**How to verify the fix**  
Check `/usage` to confirm remaining quota or wait for the displayed reset time.

---

### Error 8: Network Connection & TLS Certificate Errors

**What you may see**  
`unable to get local issuer certificate`, `ECONNREFUSED`, or `ETIMEDOUT`.

**Why it happens**  
Corporate networks using SSL-inspecting proxies or strict firewalls block Node/CLI TLS requests.

**How to fix it**
1. Test basic connectivity to Anthropic's API:
   ```bash
   curl -I https://api.anthropic.com
   ```
2. If you are behind a corporate SSL proxy, configure your corporate CA certificate in your environment (`NODE_EXTRA_CA_CERTS=/path/to/cert.pem`) rather than disabling TLS verification.

**How to verify the fix**  
Run `claude doctor` and confirm network checks pass.

**If it still doesn't work**  
Ask your IT team to allowlist `api.anthropic.com` and `claude.ai`, or check [Claude Code troubleshooting](https://code.claude.com/docs/en/troubleshooting).

---

### Error 9: Claude Code Timeouts, Hangs, or High CPU/Memory

**What you may see**  
Claude Code freezes mid-response, consumes high RAM/CPU, or times out on large repositories.

**Why it happens**  
Oversized conversation context, massive unignored build/dependency folders, or a misbehaving MCP server/plugin.

**How to fix it**
1. Press `Esc` to interrupt a hung turn, or press `Ctrl + C` twice to exit safely.
2. Resume your session with:
   ```bash
   claude -c
   ```
3. Run `/compact` to compress context, or launch in safe mode to isolate plugins/MCP servers:
   ```bash
   claude --safe-mode
   ```

**How to verify the fix**  
Response latency returns to normal in `--safe-mode`.

---

### Error 10: API Rate-Limit (`429`) & Server Errors (`500` / `529`)

**What you may see**  
`API Error: 429 Rate Limit`, `500 Internal Server Error`, or `529 Overloaded`.

**Why it happens**  
- `429`: Your API key exceeded requests-per-minute (RPM) or tokens-per-minute (TPM) limits.
- `500` / `529`: Temporary server-side load or outage on Anthropic's end.

**How to fix it**
1. For `429`, wait for the `retry-after` window, reduce parallel subagents/requests, or use `/compact` to lower token volume per turn.
2. For `500` / `529`, check [status.claude.com](https://status.claude.com), wait a moment, and resume with `claude -c`.

**How to verify the fix**  
Re-run your last prompt and confirm a normal response.

---

### Error 11: `CLAUDE.md` Not Being Recognized

**What you may see**  
Claude Code ignores your project rules, build commands, or coding conventions.

**Why it happens**  
`CLAUDE.md` is in the wrong directory, you launched `claude` from a parent/unrelated folder, or the file has bloated/conflicting rules.

**How to fix it**
1. Ensure `CLAUDE.md` is in the **root of your project** (the directory where you run `claude`).
2. Inside a session, run `/doctor prompt-audit` to check for dead file references, bloat (keep `CLAUDE.md` under ~200 lines), or conflicting directives.

**How to verify the fix**  
Ask Claude: `What build commands are defined in CLAUDE.md?` For more tips, see our [CLAUDE.md guide](/tutorials/claude-code-claude-md-guide).

---

### Error 12: MCP Server Connection Errors

**What you may see**  
An MCP (Model Context Protocol) tool fails to load, times out, or shows disconnected in `/mcp`.

**Why it happens**  
A local MCP server crashed on startup, `.mcp.json` has invalid JSON, or required environment variables are missing.

**How to fix it**
1. Inside Claude Code, run `/mcp` to inspect which server failed.
2. Test running the MCP server command directly in your terminal outside Claude Code to see its exact startup error.
3. If needed, remove and re-add the server:
   ```bash
   claude mcp remove <server-name>
   claude mcp add <server-name> <command>
   ```

**How to verify the fix**  
Run `/mcp` and confirm the server status is connected.

---

### Error 13: Permission Denied Errors (Files, Directories, or Tools)

**What you may see**  
`EACCES` / `Permission denied` when Claude Code tries to read/write files or run a shell command.

**Why it happens**  
The file or directory is owned by another user (e.g., `root`), or Claude Code's tool permission settings block the action.

**How to fix it**
1. Check file ownership (`ls -la` on macOS/Linux) and ensure your user owns the project directory.
2. Check `.claude/settings.json` for valid JSON syntax and review your allowed/denied tool rules.

**How to verify the fix**  
Ask Claude to read or edit a test file in the project.

---

### Error 14: Claude Code Not Recognizing Project Files

**What you may see**  
Claude says it cannot find files that exist in your repository.

**Why it happens**  
You launched `claude` from the wrong working directory (such as `~` or `C:\Users\name`), or the files are excluded by `.gitignore`.

**How to fix it**
1. Exit Claude Code, `cd` into the actual project root, and re-run `claude`.
2. Check `.gitignore` if you intentionally want Claude to see a normally ignored file.

**How to verify the fix**  
Ask Claude: `List the top-level files in this project.`

---

### Error 15: Terminal or Shell Integration Problems (Windows, macOS, Linux)

**What you may see**  
Garbled UI rendering, broken keybindings, or PowerShell/Git Bash quirks on Windows.

**Why it happens**  
Running Claude Code inside an outdated terminal emulator or an unsupported shell environment.

**How to fix it**
- **Windows:** Use **Windows Terminal** with PowerShell 7+ or **WSL2** for the smoothest experience.
- **macOS / Linux:** Use a modern terminal (iTerm2, macOS Terminal, Ghostty, WezTerm, or VS Code's integrated terminal).

**How to verify the fix**  
Launch `claude` and confirm the prompt renders cleanly without visual artifacts.

---

## Quick Troubleshooting Reference

| Problem | Likely Cause | First Action |
|---|---|---|
| `claude: command not found` | `PATH` not updated or not installed | Open a new terminal; run `claude --version` |
| Install script blocked | PowerShell policy or firewall | Use CMD installer or `winget` / `brew` |
| `npm EACCES` error | Legacy `npm -g` permissions | Switch to native installer |
| Login loop / `403` | VPN or blocked `localhost` callback | Disable VPN; run `/login` |
| `401 Unauthorized` | Stale `ANTHROPIC_API_KEY` env var | Unset `ANTHROPIC_API_KEY`; run `/login` |
| Usage limit reached | 5-hour/weekly cap or `$0` spend limit | Run `/usage` and `/compact` |
| TLS / network error | Corporate SSL-inspecting proxy | Set `NODE_EXTRA_CA_CERTS` |
| Freezes / high CPU | Context bloat or bad MCP/plugin | Press `Esc`; run `claude --safe-mode` |
| `429` / `529` API error | Rate limit or server load | Wait/retry; resume with `claude -c` |
| `CLAUDE.md` ignored | Wrong directory or bloated rules | Run `/doctor prompt-audit` |
| MCP server failed | Bad `.mcp.json` or crashed server | Run `/mcp` and test server command |

---

## When Should You Reinstall Claude Code?

Only reinstall if `claude doctor` reports a corrupted binary or `claude update` fails repeatedly. **Do not** delete your project files, `.claude/` credentials, or `CLAUDE.md` files. Simply re-run the official native installer (`install.sh`, `install.ps1`, or `install.cmd`) over the existing installation.

---

## How to Prevent Claude Code Errors

- Keep Claude Code updated with `claude update`.
- Use the official native installer instead of legacy `npm` global installs.
- Keep `CLAUDE.md` concise (under 200 lines) and run `/doctor prompt-audit` periodically.
- Use `/compact` during long sessions to avoid context bloat and usage-limit surprises.
- Always launch `claude` from your project's root directory.

---

## Frequently Asked Questions

**How do I update Claude Code?**  
Run `claude update` in your terminal.

**How do I check my Claude Code version?**  
Run `claude --version`.

**How do I restart or resume a stuck Claude Code session?**  
Press `Esc` to interrupt a turn, or `Ctrl + C` twice to exit. Resume your last session with `claude -c`.

**Where can I check if Claude Code is down?**  
Visit [status.claude.com](https://status.claude.com) for real-time Anthropic service status.

---

## Conclusion

Most Claude Code issues come down to `PATH` setup, stale `ANTHROPIC_API_KEY` variables, network proxies, or bloated context. Start with `claude doctor`, apply the targeted fix above, and explore our [Claude Code tutorial for beginners](/tutorials/claude-code-tutorial-for-beginners) or [Claude Code quickstart](/tutorials/how-to-open-and-run-claude-code) to keep your workflow running smoothly.
