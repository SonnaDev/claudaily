---
title: "How to Install Claude Code on Windows, Mac, and Linux (2026)"
seoTitle: "How to Install Claude Code on Windows, Mac, and Linux (2026)"
description: "Learn how to install Claude Code on Windows, macOS, Linux and WSL. Follow official commands, verify your installation and start coding."
date: 2026-12-09
updated: 2026-12-09
category: "tutorial"
difficulty: "Beginner"
estimatedTime: "5 mins"
prerequisites:
  - "Windows 10/11, macOS, or Linux (or WSL)"
  - "An eligible Claude subscription (Pro, Max, Ultra, Team, Enterprise) or Anthropic Console account"
tags: ["claude-code", "installation-guide", "windows-11", "macos", "linux", "anthropic", "developer-tools"]
sources:
  - title: "Claude Code Overview, Anthropic Docs"
    url: "https://code.claude.com/docs/en/overview"
  - title: "Claude Code Setup, Anthropic Docs"
    url: "https://code.claude.com/docs/en/setup"
  - title: "Claude Code Quickstart, Anthropic Docs"
    url: "https://code.claude.com/docs/en/quickstart"
  - title: "Claude Downloads"
    url: "https://claude.com/download"
---

To **install Claude Code** in 2026, Anthropic recommends using its **native installer**—a single-line command for Windows, macOS, Linux, or WSL that sets up automatic updates without requiring Node.js.

This guide covers every official way to install Claude Code, verify your setup, sign in, and start your first coding session, whether you prefer the terminal, **Claude Desktop**, **VS Code**, or **JetBrains IDEs**.

---

## What Is Claude Code?

Claude Code is Anthropic’s agentic coding tool. Unlike a standard chat window where you copy and paste snippets, Claude Code works directly inside your project directory to:

- Read and navigate your codebase.
- Edit multiple files consistently.
- Execute terminal commands and run tests.
- Assist with Git workflows, commits, and pull requests.

---

## Before You Install Claude Code

Make sure you have:

1. **A supported OS:** Windows 11/10 (native or WSL), macOS, or Linux (x64/ARM64).
2. **A terminal or shell:** PowerShell / Command Prompt (Windows), Terminal (macOS/Linux), or a supported IDE/Desktop app.
3. **An eligible account:** A **Claude Pro, Max, Ultra, Team, or Enterprise** subscription, or an **Anthropic Console (API)** account. *(Claude Code is not included in the standard Claude Free plan.)*
4. **Internet connection** for downloading the installer, OAuth login, and API requests.
5. **No Node.js required:** The recommended native installer bundles what it needs and does not require Node.js or `npm`.

---

## Which Claude Code Installation Method Should You Choose?

| Method | Operating System | Recommended For |
|---|---|---|
| **Native installer** | Windows, macOS, Linux, WSL | Most users (official default, auto-updates) |
| **Homebrew** | macOS | Developers managing tools via `brew` |
| **WinGet** | Windows | Windows package-manager users |
| **Claude Desktop** | Windows, macOS, Linux (Beta) | Users who prefer a graphical interface (Code tab) |
| **IDE Extensions** | VS Code, JetBrains IDEs | Developers who want Claude Code inside their editor |

*(Note: Legacy `npm install -g @anthropic-ai/claude-code` is no longer the preferred installation method.)*

---

## How to Install Claude Code on Windows 11

### Method 1: Install using PowerShell (Recommended Native Method)
1. Open **Windows PowerShell** (check that your prompt shows `PS`).
2. Paste and run:
   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```
3. Wait for the installation to finish, then **open a new PowerShell window**.
4. Verify with `claude --version`.

### Method 2: Install using Command Prompt (CMD)
If PowerShell execution policies block `install.ps1`, use **Command Prompt (CMD)**—which uses `curl` instead of PowerShell’s `irm`:
```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

### Method 3: Install using WinGet
```powershell
winget install Anthropic.ClaudeCode
```
To update later, run `winget upgrade Anthropic.ClaudeCode`.

### Git for Windows
For native Windows installations, **Git for Windows** is recommended when Claude Code needs Bash-compatible tooling. If Git for Windows is not installed, Claude Code can still use PowerShell. *(For a deeper OS-specific walkthrough, see our [Windows 11 Claude Code installation guide](/tutorials/how-to-install-claude-code-on-windows-11).)*

---

## How to Install Claude Code on macOS

### Method 1: Native Installation (Recommended)
Open **Terminal** and run:
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Method 2: Homebrew
```bash
brew install --cask claude-code
```
To update a Homebrew installation later, run `brew upgrade --cask claude-code`.

### Verification
Open a new Terminal window and run:
```bash
claude --version
```
A successful install prints the installed Claude Code version number.

---

## How to Install Claude Code on Linux

On **Ubuntu, Debian, Fedora**, and other supported Linux distributions (x64 and ARM64), open your terminal and run the native installer:
```bash
curl -fsSL https://claude.ai/install.sh | bash
```
Open a new terminal window and run `claude --version` to verify.

---

## How to Install Claude Code on WSL

**Windows Subsystem for Linux (WSL)** lets you run a full Linux environment inside Windows—ideal if your team’s stack relies on Linux tooling.

1. Open your WSL distribution (e.g., Ubuntu) from the Start menu or Windows Terminal.
2. Run the Linux native installer inside WSL:
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```
3. Navigate to your project directory inside WSL and run `claude`.

*(Note: WSL is separate from native Windows—you do **not** need Git for Windows inside WSL.)*

---

## How to Install Claude Code Without Using the Terminal

If you prefer a graphical interface, you can use **Claude Desktop**:
1. Visit [claude.com/download](https://claude.com/download) and download the app for Windows, macOS, or Linux (Beta).
2. Install and launch Claude Desktop.
3. Sign in with an eligible paid Claude account.
4. Open the **Code** tab, select a local project folder, and start a session.

---

## How to Install Claude Code in VS Code and JetBrains IDEs

- **VS Code:** Search for the official **Claude Code** extension in the VS Code Marketplace, install it, open a project folder, and sign in.
- **JetBrains IDEs:** Install the official **Claude Code** plugin from the JetBrains Marketplace.

Depending on your setup, IDE integrations work alongside your Claude Code CLI/account authentication—having the CLI installed ensures full terminal and `claude doctor` diagnostics remain available.

---

## How to Verify Your Claude Code Installation

Open a **new** terminal window and run:
```bash
claude --version
claude doctor
```
`claude doctor` checks your installation health, settings syntax, and network connectivity.

---

## How to Start Your First Claude Code Session

Always launch Claude Code inside a **dedicated project folder**, not your entire home directory:

1. Create or navigate to a test folder:
   ```bash
   mkdir claude-test && cd claude-test
   ```
2. Launch Claude Code:
   ```bash
   claude
   ```
3. Complete the browser OAuth sign-in when prompted.
4. Ask Claude to inspect the folder or create a simple `README.md`, then review the proposed changes.

Next, learn how to [configure Claude Code with CLAUDE.md](/tutorials/claude-code-claude-md-guide) or follow our [Claude Code tutorial for beginners](/tutorials/claude-code-tutorial-for-beginners).

---

## How to Update and Uninstall Claude Code

- **Update:** Native installations update automatically, or you can run `claude update`. Homebrew users run `brew upgrade --cask claude-code`; WinGet users run `winget upgrade Anthropic.ClaudeCode`.
- **Uninstall:** First remove any VS Code/JetBrains extensions, then remove the CLI binary via your package manager or native install path. Note that removing the binary does **not** automatically delete your `~/.claude` configuration or credentials—only remove `~/.claude` and `~/.claude.json` if you intentionally want to clear local settings and state.

---

## Common Claude Code Installation Errors

| Error / Symptom | Likely Cause | Fix | Verify |
|---|---|---|---|
| `claude: command not found` / not recognized | `PATH` not refreshed | Open a **new** terminal window or re-run the native installer | `claude --version` |
| PowerShell script blocked | Execution policy | Use the CMD installer (`install.cmd`) or `winget` | `claude --version` |
| Login loop / `403` | VPN or blocked `localhost` callback | Disable VPN; run `/login` | Interactive prompt loads |
| Network / TLS error | Corporate SSL proxy | Set `NODE_EXTRA_CA_CERTS` | `claude doctor` |

For 15 detailed fixes, see our guide on [how to fix common Claude Code errors](/tutorials/fix-common-claude-code-errors).

---

## Frequently Asked Questions

**Is Claude Code free?**  
No. Claude Code requires an eligible paid Claude plan (Pro, Max, Ultra, Team, or Enterprise) or Anthropic Console API billing.

**Do I need Node.js to install Claude Code?**  
No. Anthropic’s native installer does not require Node.js.

**Can I use Claude Code without a terminal?**  
Yes, via the **Code** tab in Claude Desktop or through VS Code / JetBrains IDE integrations.

**How do I update Claude Code?**  
Run `claude update` (or `brew upgrade --cask claude-code` / `winget upgrade Anthropic.ClaudeCode`).

---

## Conclusion

For most developers, the **native installer** is the fastest, cleanest way to install Claude Code on Windows, macOS, Linux, or WSL. Once `claude --version` succeeds, head over to our [Claude Code tutorial for beginners](/tutorials/claude-code-tutorial-for-beginners) to run your first real project workflow.
