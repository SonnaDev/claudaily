---
title: "How to Open and Run Claude Code: Step-by-Step Quickstart"
description: "Learn how to install, open, and run Claude Code in your terminal on macOS, Windows, or Linux. Includes native install commands, OAuth login, and your first prompt."
date: 2026-12-08
updated: 2026-12-08
category: "tutorial"
difficulty: "Beginner"
estimatedTime: "3 mins"
prerequisites:
  - "A terminal (macOS/Linux) or PowerShell / CMD (Windows)"
  - "A Claude Pro, Max, Ultra, Team, Enterprise, or Claude Console account"
tags: ["claude-code", "quickstart", "beginner", "terminal", "setup"]
sources:
  - title: "Claude Code Quickstart, Anthropic Docs"
    url: "https://code.claude.com/docs/en/quickstart"
---

If you want to start using **Claude Code** in your terminal, you do not need a complex IDE setup. Claude Code runs directly from your command line, reads your project files, and executes tasks in plain English.

---

## Step 1: Install Claude Code (Native Installer)

Anthropic recommends using the official **native installer**, which handles automatic updates with minimal setup:

- **macOS, Linux, or WSL:**
  ```bash
  curl -fsSL https://claude.ai/install.sh | bash
  ```
- **Windows (PowerShell):**
  ```powershell
  irm https://claude.ai/install.ps1 | iex
  ```
- **Windows (Command Prompt / CMD):**
  ```cmd
  curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
  ```

*(Package managers are also supported: `brew install --cask claude-code` on macOS, or `winget install Anthropic.ClaudeCode` on Windows.)*

After installation finishes, **open a new terminal window** so your system recognizes the `claude` command.

---

## Step 2: Open and Launch Claude Code

Claude Code is designed to run **inside** your project directory.

1. Navigate to your project folder:
   ```bash
   cd path/to/your/project
   ```
2. Launch Claude Code:
   ```bash
   claude
   ```
3. **Sign in:** The first time you run `claude`, it will prompt you to authenticate via browser OAuth with your Claude account.

---

## Step 3: Run Your First Prompt

Once authenticated, type any natural-language request directly into the terminal:

- `Explain the structure of this repository.`
- `Find and fix any TypeScript errors in src/.`
- `Write unit tests for the auth helper.`

### Essential Slash Commands

- `/help` — Lists available commands and shortcuts.
- `/compact` — Compresses your conversation history to save context and [usage quota](/tutorials/claude-usage-limit-reached-8-fixes).
- `/init` — Creates a [`CLAUDE.md` file](/tutorials/claude-code-claude-md-guide) in your project root for persistent instructions.

---

## Troubleshooting: "claude: command not found"

If your terminal says `claude` is not recognized after installing:

1. **Restart your terminal** completely (a new tab is sometimes not enough on Windows).
2. On Windows, re-run the PowerShell installer or see our full guide on [how to install Claude Code on Windows 11](/tutorials/how-to-install-claude-code-on-windows-11).
3. For a deeper walkthrough of workflows, check out our [Claude Code tutorial for beginners](/tutorials/claude-code-tutorial-for-beginners).
