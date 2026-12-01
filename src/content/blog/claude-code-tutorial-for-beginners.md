---
title: "The Complete Claude Code Tutorial for Beginners: From Installation to Your First AI-Powered Project (2026)"
seoTitle: "Claude Code Tutorial for Beginners (2026): Step-by-Step Guide"
description: "Learn how to install Claude Code, use essential commands and build your first AI-powered website. Complete beginner guide with practical examples."
image: "/images/claude-code-tutorial/featured-claude-code-tutorial.svg"
date: 2026-11-30
updated: 2026-11-30
category: "tutorial"
tags: ["claude-code", "tutorial", "ai-coding", "developer-tools", "terminal", "beginners"]
difficulty: "Beginner"
estimatedTime: "25 mins"
prerequisites:
  - "A computer running macOS, Windows (10/11), or Linux / WSL"
  - "An active Anthropic Console account (with API credits) or an eligible Claude subscription"
  - "Basic familiarity with opening and typing in a terminal or command prompt"
---

![Claude Code Tutorial for Beginners](/images/claude-code-tutorial/featured-claude-code-tutorial.svg)
*Figure 1: The complete beginner journey — setting up Anthropic's agentic command-line assistant and building your first project.*

Artificial intelligence has transformed modern software development, moving beyond simple chat interfaces into autonomous, agentic coding partners. If you want to accelerate your programming workflow, learning how to use an **AI coding assistant** directly inside your terminal is one of the highest-leverage skills you can acquire in 2026.

This comprehensive **Claude Code tutorial for beginners** walks you through everything you need to know: from system requirements and one-line terminal installations across Windows, macOS, and Linux, to mastering core commands and building your very first AI-assisted web application from scratch.

Whether you are a student writing your first lines of code, a self-taught programmer, a freelancer looking to boost delivery speed, or an experienced developer curious about agentic command-line workflows, this guide provides a clear, step-by-step roadmap.

---

## What Is Claude Code? (And Why Does It Matter?)

Most developers first encounter AI through web chatbots like ChatGPT or Claude.ai. While web chat windows are helpful for answering self-contained syntax questions, they suffer from a frustrating disconnect: **they know nothing about your local files, your project structure, or your build errors.** You find yourself constantly copying code back and forth, pasting stack traces, and manually applying diffs.

**Claude Code** changes this paradigm entirely.

Developed by Anthropic, Claude Code is an **agentic command-line developer assistant** that operates natively inside your local project folders. Unlike passive autocomplete plugins or isolated chat panels, Claude Code has tool-use capabilities that allow it to:

1. **Inspect your codebase:** Search files, read code, analyze repository architecture, and trace imports.
2. **Edit files directly:** Propose precise line-by-line diffs across multiple files and apply approved modifications.
3. **Run terminal commands:** Execute test suites, linters, compilers, package managers (`npm`, `pip`, `cargo`), and Git operations.
4. **Self-correct errors:** When a build or test fails, Claude Code reads the compiler output, diagnoses the root cause, and proposes an immediate fix.
5. **Respect your control:** Every file modification and command execution requires your explicit approval unless you configure automatic permissions.

Under the hood, Claude Code harnesses Anthropic's frontier reasoning models—primarily **Claude Sonnet 5.5** for lightning-fast coding precision, with the ability to leverage **Claude Opus 5.5** for high-complexity architectural planning (see our detailed guide to [Claude Models in 2026](/news/claude-models-in-2026-fable-opus-sonnet-haiku)).

---

## System Requirements & Pre-Installation Checklist

Before running any installation commands, let's verify that your local environment is prepared.

### 1. Operating System Compatibility
Claude Code supports all major developer platforms:
- **macOS:** Apple Silicon (M1/M2/M3/M4) and Intel x64.
- **Windows:** Windows 10 (version 1903+) and Windows 11. Claude Code can be run natively in Windows PowerShell, Command Prompt, or via Windows Subsystem for Linux (WSL).
- **Linux:** Any modern Linux distribution (Ubuntu, Debian, Fedora, Arch) running x64 or ARM64.

### 2. Authentication and Account Access
To use Claude Code, you need an eligible access method from Anthropic:
- **Anthropic Console Account:** An API key with active prepaid billing credits.
- **Claude Subscription:** Select Claude Pro, Team, or Enterprise subscriptions that feature developer CLI access.

### 3. Optional Environment Helpers
- **Git:** Highly recommended. Having Git installed allows Claude Code to examine repository history, inspect branch states, and generate safe atomic commits.
- **Git for Windows (Windows Users):** If you are running Windows natively, having Git for Windows installed gives Claude Code access to a standard Bash shell environment for Unix-compatible tool execution.

---

## Step-by-Step Claude Code Installation Guide

Anthropic provides two official installation paths: **native standalone installers** (recommended for speed and automatic updates) and **global npm installation**.

![Windows PowerShell Installation](/images/claude-code-tutorial/windows-powershell-installation.svg)
*Figure 2: Installing Claude Code on Windows PowerShell using Anthropic's official native install script.*

### Method A: Official Native Installation (Recommended)

Open your preferred terminal application and paste the official command for your operating system:

#### 1. macOS, Linux, and Windows Subsystem for Linux (WSL)
Open Terminal and run:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

This script downloads the latest compiled binary for your architecture, installs it to `~/.local/bin` (or `/usr/local/bin`), and configures your shell configuration file (`.zshrc` or `.bashrc`).

#### 2. Windows PowerShell
Open Windows PowerShell (Run as Administrator or standard user) and execute:

```powershell
irm https://claude.ai/install.ps1 | iex
```

This PowerShell one-liner downloads the Windows executable, extracts it to `%LOCALAPPDATA%\Programs\Claude`, and updates your user environment `PATH`.

#### 3. Windows Command Prompt (CMD)
If you prefer legacy CMD:

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

---

### Method B: Global npm Package Installation

If you already have **Node.js (v18.0.0 or higher)** installed on your machine, you can install Claude Code as a global package via npm:

```bash
npm install -g @anthropic-ai/claude-code
```

> [!TIP]
> **Linux/macOS Permission Tip:** If you encounter an `EACCES: permission denied` error when installing globally, do not use `sudo npm install`. Instead, configure a user prefix (`npm config set prefix ~/.npm-global`) or use a Node version manager such as `nvm` or `fnm`.

---

### Verifying Your Installation

Once the installation command finishes, **close and re-open your terminal window** to ensure your shell picks up the updated environment paths. Then, run:

```bash
claude --version
```

You should see output similar to:

```text
claude-code version 0.2.x (Anthropic Agentic CLI)
```

If the version string appears, Claude Code is successfully installed on your machine.

---

## Authenticating Your Workstation

Before Claude Code can analyze projects or write code, it needs to link to your Anthropic account.

### 1. Browser-Based OAuth Login (Standard)

Simply type:

```bash
claude
```

Because it is your first time launching the tool, Claude Code detects that no credentials exist and initiates the login sequence:

```text
Welcome to Claude Code! Let's connect your Anthropic account.
Press Enter to open your browser and authenticate...
```

Press **Enter**. Your default browser will open Anthropic's secure authorization portal. Log in with your credentials and click **Authorize**. Once authenticated, your browser will display a confirmation message, and your terminal will immediately acknowledge the successful connection.

### 2. Manual API Key Authentication (Headless & CI Environments)

If you are working on a remote virtual machine, inside a Docker container, or in an environment without a desktop browser, you can authenticate using an environment variable.

In Linux/macOS/WSL:

```bash
export ANTHROPIC_API_KEY="sk-ant-api03-your-actual-api-key-here"
```

In Windows PowerShell:

```powershell
$env:ANTHROPIC_API_KEY="sk-ant-api03-your-actual-api-key-here"
```

To make this permanent on Windows:

```powershell
[System.Environment]::SetEnvironmentVariable('ANTHROPIC_API_KEY', 'sk-ant-api03-your-key-here', 'User')
```

---

## Understanding Claude Code's Core Architecture

To get the most out of Claude Code, you must understand how it operates. Rather than guessing answers in a vacuum, Claude Code utilizes an **Agentic Action Loop**:

1. **Perception:** Claude reads your prompt and evaluates your current directory structure, Git status, and project configuration files.
2. **Formulation:** It devises a step-by-step implementation strategy.
3. **Tool Invocation:** It invokes internal tools to gather context:
   - `View`: Inspects file contents around specific line ranges.
   - `Grep` / `Glob`: Scans the filesystem for function definitions or filenames.
   - `Edit`: Proposes an exact replacement diff.
   - `Bash`: Runs a terminal build, test, or package command.
4. **Human-in-the-Loop Approval:** When Claude Code wants to make a file edit or run a command, it presents a clear diff and asks: `Approve? (Y/n)`. You remain in total control.
5. **Validation:** After making edits, it can run your project's test suite to ensure no regressions were introduced.

---

## Essential Claude Code Commands & Shortcuts

Inside the interactive Claude Code terminal session, you can issue conversational prompts as well as dedicated **slash commands** to manage the session.

### Core Slash Commands

| Slash Command | Function & Usage | Why It Matters |
| :--- | :--- | :--- |
| `/help` | Displays available commands and keybindings | Quick reference whenever you feel lost |
| `/init` | Scaffolds a starter `CLAUDE.md` memory file | Stores project conventions and style guides |
| `/compact` | Compresses previous conversation history | Frees up context tokens and lowers billing |
| `/cost` | Displays tokens consumed and current session cost | Real-time monitoring of API spend |
| `/clear` | Resets conversation context while keeping session open | Perfect when transitioning to an unrelated task |
| `/doctor` | Diagnoses installation, network, and permission health | Instant troubleshooting for connection issues |
| `/review` | Analyzes uncommitted Git diffs before committing | Quality assurance review of AI changes |

---

## Step-by-Step Hands-On Project: Build a Responsive Website with Claude Code

The best way to master Claude Code is to build a real project. In this section, we will scaffold, build, and customize a modern, responsive personal portfolio website featuring a clean hero section, a skills showcase, interactive project cards, and a working dark mode toggle.

![First Project Workflow](/images/claude-code-tutorial/claude-code-first-project.svg)
*Figure 3: Scaffolding a complete personal portfolio website with Claude Code in the terminal.*

### Step 1: Create a Dedicated Project Directory

Open your terminal and create a fresh directory for your project:

```bash
mkdir my-portfolio
cd my-portfolio
```

Initialize a local Git repository (this allows Claude Code to track diffs cleanly):

```bash
git init
```

### Step 2: Launch Claude Code and Initialize Memory (`CLAUDE.md`)

Launch Claude Code inside the new folder:

```bash
claude
```

Once the prompt loads, let's create a `CLAUDE.md` file using the `/init` command:

```text
> /init
```

Claude Code will examine the empty directory and generate a starter `CLAUDE.md` file. 

#### What Is `CLAUDE.md`?
`CLAUDE.md` is Claude Code's **persistent project memory**. Every time you launch `claude` in this directory, the assistant automatically reads this markdown document before processing any prompt. You can customize `CLAUDE.md` to specify:
- Preferred coding conventions (e.g., "Use semantic HTML5 and modern CSS custom properties").
- Testing and build commands (e.g., "Preview with `npx serve .`").
- Rules and constraints (e.g., "Do not use heavy external JavaScript frameworks; keep it pure vanilla JS").

For a deeper dive into scopes, React and Next.js templates, and `.claude/rules/`, read our complete [How to Use CLAUDE.md in Claude Code](/tutorials/claude-code-claude-md-guide) guide.

### Step 3: Scaffold the Website with a Clear Initial Prompt

Now, issue your first construction prompt. Be specific about your architectural expectations:

```text
> I want to build a modern, high-performance personal portfolio website for a developer. 
Create the project structure with three files:
1. index.html - Semantic HTML5 with accessible markup, a hero section, skills grid, projects section, and contact footer.
2. styles.css - Clean typography, responsive grid layout, accessible color palette, and smooth dark mode styling using CSS variables.
3. app.js - Vanilla JavaScript handling a smooth dark mode toggle (saved in localStorage) and mobile navigation toggle.

Keep it dependency-free and lightweight. Propose the files and create them.
```

Claude Code will analyze your request and outline its proposed plan:

```text
● Analyzing prompt requirements...
  I will scaffold the portfolio website using vanilla HTML, CSS, and JavaScript.
  Proposed files:
  + index.html (semantic document structure, metadata, responsive viewport)
  + styles.css (CSS custom properties, flexbox/grid, dark/light themes)
  + app.js (theme toggle logic, persistence via localStorage)
```

Claude Code will present the file diffs for your approval. Type `y` or hit **Enter** to approve writing each file to disk.

### Step 4: Inspect and Review the Generated Code

Let's examine how Claude Code structures the CSS theme variables in `styles.css`:

```css
:root {
  --bg-primary: #FAF9F5;
  --bg-surface: #F2EFEB;
  --text-primary: #1F1E1D;
  --text-muted: #5F5C56;
  --accent-color: #B84A33;
  --border-color: #E2DDD5;
}

[data-theme="dark"] {
  --bg-primary: #1A1918;
  --bg-surface: #242220;
  --text-primary: #EDEBE6;
  --text-muted: #A8A49C;
  --accent-color: #E07A5F;
  --border-color: #35322F;
}

body {
  background-color: var(--bg-primary);
  color: var(--text-primary);
  font-family: -apple-system, BlinkMacSystemFont, 'Inter', sans-serif;
  transition: background-color 0.3s ease, color 0.3s ease;
}
```

Notice how clean and maintainable this is: it mirrors the accessible design tokens used across professional platforms like Claudaily.

### Step 5: Test and Preview the Site Locally

Ask Claude Code to launch a lightweight preview server:

```text
> Launch a local preview server so I can inspect the site in my browser.
```

Claude Code will identify available tools and execute a command such as:

```bash
npx serve . --listen 3000
```

Open your browser and navigate to `http://localhost:3000`. You will see your newly generated portfolio website rendered with typography, responsive layouts, and interactive theme toggling!

![Finished Project Result](/images/claude-code-tutorial/portfolio-website-result.svg)
*Figure 4: The completed, responsive personal portfolio website viewed across desktop and mobile devices.*

### Step 6: Iterate and Refine

One of Claude Code's greatest strengths is **iterative refinement**. While keeping your preview server open, you can ask Claude to polish specific details:

```text
> In index.html, add an interactive copy-email button in the contact section with tooltip feedback.
```

Claude Code will locate the contact section in `index.html`, add the copy button, update `app.js` with the clipboard API logic, and present the diff for your confirmation. Approve the change, and refresh your browser to see the instant update.

---

## Five High-Yield Starter Prompts for Beginners

When starting with Claude Code, knowing *how* to frame your instructions makes a dramatic difference in output quality. Here are five practical, field-tested prompts you can use on any existing codebase:

### 1. Codebase Exploration (Read-Only)
> *"Explain this project in five bullet points and identify its main entry point. Do not modify or edit any files."*

*Why it works:* It forces Claude Code into an exploratory mode without making accidental edits, allowing you to rapidly orient yourself in an unfamiliar repository.

### 2. Feature Architecture Tracing
> *"Find where user authentication is implemented in this codebase. Show the relevant files, trace the token verification flow, and explain it clearly. Do not change anything."*

*Why it works:* Identifies files and control flow across complex directories without touching code.

### 3. Focused Accessibility Improvement
> *"Review index.html for Web Content Accessibility Guidelines (WCAG) compliance. Identify one missing ARIA attribute or contrast flaw, explain why it matters, and propose the fix before implementing."*

*Why it works:* Promotes educational understanding by requiring an explanation prior to execution.

### 4. Test-Driven Debugging
> *"Run the project's existing test suite. If any test fails, explain the exact failure reason and propose a minimal fix before making edits."*

*Why it works:* Combines command execution with diagnostic analysis, ensuring changes stay focused on passing tests.

### 5. Pre-Commit Review & Verification
> *"Review all unstaged changes in this Git repository. List every file modified, summarize what was changed, and provide a bulleted list of manual test steps I should run before committing."*

*Why it works:* Acts as an automated second pair of eyes, catching unexpected file modifications before you commit them to version control.

---

## The Safety and Security Checklist

Because Claude Code has access to your terminal and filesystem, adhering to basic security practices ensures your machine and credentials remain protected.

- **Keep API Keys and Secrets Out of Prompts:** Never type raw passwords, AWS secret keys, or database connection strings directly into Claude Code. Use `.env` files and ensure `.env` is listed in your `.gitignore`.
- **Review Every Diff Before Approving:** Do not press `Enter` automatically. Inspect which files Claude Code plans to touch and verify that the changes make sense.
- **Commit Early, Commit Often:** Commit your work with Git before asking Claude Code to perform large refactorings. If an edit ever produces unexpected results, you can revert instantly with `git reset --hard HEAD`.
- **Sandbox Destructive Commands:** Claude Code will ask for confirmation before running commands like `rm -rf`, `drop table`, or database migrations. Never approve commands you do not fully comprehend.
- **Export and Archive Important Sessions:** If you have spent hours debugging a complex architecture with Claude Code, consider using a session publishing tool like [Claude Chronicle](/news/claude-chronicle-6-5-real-ai-model-explained) to curate and export your terminal conversations into portable, permanent HTML documentation.

---

## Managing Usage Limits and Token Costs

Because Claude Code communicates with Anthropic's cloud APIs, managing token consumption is essential for cost-efficient development.

### Practical Tips for Lowering Token Spend:
1. **Compact Long Sessions:** Terminal conversations retain historical context. When a debugging thread reaches 20–30 messages, run `/compact` to summarize history and discard redundant diagnostic logs.
2. **Clear Context Between Unrelated Tasks:** When switching from frontend styling to backend database work, run `/clear`. This empties the active context window while keeping your terminal session open.
3. **Monitor Spend with `/cost`:** Type `/cost` at any time to inspect total input tokens, output tokens, and dollar spend for your active session.
4. **Learn the Recovery Strategies:** If you ever run into account limits or token restrictions during an intensive coding sprint, read our comprehensive guide on [Claude Usage Limit Reached: 8 Fixes That Work](/tutorials/claude-usage-limit-reached-8-fixes) to resume productivity quickly.

---

## Troubleshooting Common Beginner Errors

If you encounter issues during installation or execution, consult these straightforward remedies:

### 1. `claude: command not found` after installation
- **Cause:** The installer placed the binary in a folder that is not yet registered in your shell's `PATH`.
- **Solution:** 
  - On macOS/Linux: Run `source ~/.bashrc` or `source ~/.zshrc`. Ensure `export PATH="$HOME/.local/bin:$PATH"` is present in your shell configuration.
  - On Windows: Close all PowerShell and Command Prompt windows and restart your terminal.

### 2. PowerShell Script Execution Policy Error on Windows
- **Error:** `File install.ps1 cannot be loaded because running scripts is disabled on this system.`
- **Solution:** Open PowerShell and allow user-level script execution:
  ```powershell
  Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
  ```
  Then re-run `irm https://claude.ai/install.ps1 | iex`.

### 3. `ANTHROPIC_API_KEY missing or invalid`
- **Cause:** The environment variable is empty or expired.
- **Solution:** Re-run `claude` and choose the browser login option, or verify your key with `echo $ANTHROPIC_API_KEY` (Linux/macOS) or `$env:ANTHROPIC_API_KEY` (PowerShell).

### 4. Git Bash Tool Errors on Windows
- **Cause:** Claude Code attempts to run standard shell utilities (`ls`, `grep`, `cat`) that PowerShell interprets differently.
- **Solution:** Install [Git for Windows](https://gitforwindows.org/) and select "Add to PATH" during installation. Claude Code will automatically detect and utilize Git's embedded Bash environment.

---

## Frequently Asked Questions (FAQ)

### Is Claude Code free to use?
Claude Code requires an active Anthropic account. If you connect via an Anthropic Console API key, usage is billed per million tokens consumed based on standard model pricing (e.g., Claude Sonnet 5.5 rates). If you access Claude Code through an eligible Claude Pro or Team subscription, usage falls under your account's plan allowances.

### Can Claude Code accidentally delete my project files?
Claude Code is designed with strict human-in-the-loop safeguards. It cannot delete files or overwrite code without showing you the planned action and waiting for your explicit approval (`Y/n`). As an additional safeguard, maintaining a Git repository ensures you can undo any change at any time.

### How does Claude Code compare to GitHub Copilot or Cursor?
While tools like GitHub Copilot and Cursor excel at in-editor inline code completion, Claude Code is an **agentic terminal assistant**. It is uniquely capable of executing multi-step terminal commands, running test suites, parsing compilation errors, refactoring across dozens of files autonomously, and diagnosing system-level dependencies. Many developers use both side-by-side.

### What programming languages does Claude Code support?
Claude Code is language-agnostic. It works seamlessly with JavaScript, TypeScript, Python, Go, Rust, Java, C++, PHP, Ruby, SQL, shell scripts, and HTML/CSS. Because it inspects your local environment, it uses whichever compilers and testing tools are installed on your machine.

### Does Claude Code work offline?
No. Claude Code requires an active internet connection to communicate with Anthropic's AI inference servers. However, all file modifications and commands run directly on your local machine.

---

## Conclusion & Next Steps

You have now mastered the fundamentals of **Claude Code**: from running native installation commands on Windows, macOS, or Linux, to authenticating your workstation, configuring project memory with `CLAUDE.md`, and building your first complete website.

As software development continues its shift toward agentic AI workflows, the developers who thrive will not be those who avoid AI, but those who learn to orchestrate command-line assistants with precision, safety, and architectural discipline.

### Recommended Next Steps on Claudaily:
- **Level up your model knowledge:** Read our detailed breakdown of [Claude Models in 2026: Fable, Opus, Sonnet & Haiku Compared](/news/claude-models-in-2026-fable-opus-sonnet-haiku) to choose the optimal engine for your CLI tasks.
- **Master usage limits:** Check out [Claude Usage Limit Reached: 8 Fixes That Work](/tutorials/claude-usage-limit-reached-8-fixes) to avoid downtime during critical coding sessions.
- **Archive your sessions:** Explore how [Claude Chronicle](/news/claude-chronicle-6-5-real-ai-model-explained) turns messy terminal logs into professional HTML documentation.

---

*Did you find this tutorial helpful? Bookmark [Claudaily](/tutorials) and join our community for daily technical guides, prompting frameworks, and verified updates across the Claude AI ecosystem.*
