---
title: "How to Install Claude Code on Windows 11 (2026): Complete Step-by-Step Guide"
seoTitle: "How to Install Claude Code on Windows 11 (2026): Step-by-Step Guide"
description: "Learn how to install Claude Code on Windows 11 using PowerShell without Node.js or WSL. Complete step-by-step tutorial with Git Bash, authentication and troubleshooting."
image: "/images/claude-code-windows-11/hero-install-claude-code-windows-11.svg"
date: 2026-11-30
updated: 2026-11-30
category: "tutorial"
tags: ["claude-code", "windows-11", "powershell", "installation", "developer-tools", "tutorial"]
difficulty: "Beginner"
estimatedTime: "12 mins"
prerequisites:
  - "Windows 11 (or Windows 10 build 1903+) with PowerShell installed"
  - "An active internet connection"
  - "An eligible Claude subscription (Pro, Team) or Anthropic Console API access"
---

![How to Install Claude Code on Windows 11](/images/claude-code-windows-11/hero-install-claude-code-windows-11.svg)
*Figure 1: Installing Claude Code natively on Windows 11 using PowerShell — no Node.js or WSL configuration required.*

Are you looking for a clean, reliable way to install **Claude Code on Windows 11** and start building software with artificial intelligence?

**Claude Code** is Anthropic's agentic AI coding tool that can read your project files, edit code, execute terminal commands, and help you debug complex applications. Unlike a traditional chatbot, it operates directly inside your local development environment.

The good news is that installing Claude Code on Windows is now straightforward. **You do not need to install Node.js, configure Linux through WSL, or install Docker for the standard native Windows setup.**

In this complete tutorial, you will learn how to install Claude Code on Windows 11 using PowerShell, verify the installation, authenticate your account, configure Git for Windows, and launch your first coding project. We also cover common installation errors and practical solutions so you can get started without friction.

Whether you are a beginner, student, freelancer, or experienced developer, this guide will help you set up Claude Code correctly on Windows 11.

---

## What Is Claude Code?

Claude Code is an agentic coding assistant developed by Anthropic. It allows developers to interact with their software projects using natural-language instructions directly from their terminal.

Instead of manually searching through dozens of files, you can ask Claude Code to investigate a problem, explain the project architecture, implement a feature, or run tests.

For example, you could ask:

```text
> Analyze my React application, identify the main components and explain how the application works. Do not modify any files.
```

Claude Code can inspect the project and provide a structured explanation. You can also ask it to fix a bug, scaffold a new component, or optimize an existing application.

### Core Capabilities:
- **Reading and understanding project files:** Evaluates folder structure, dependencies, and configuration.
- **Creating and editing source code:** Proposes precise line diffs and modifies files with your approval.
- **Executing terminal commands:** Runs build tools, package managers, and test runners.
- **Debugging programming errors:** Analyzes stack traces and self-corrects broken code.
- **Working with Git:** Inspects branch history, creates commits, and reviews changes.
- **Model Context Protocol (MCP):** Connects to external services, databases, and developer tools.

Claude Code is available through several interfaces—including the terminal, IDE integrations, desktop application, and browser. This tutorial focuses on the **native Windows terminal installation**, which offers the highest speed and flexibility.

---

## 1. Requirements Before Installing Claude Code on Windows

Before installing Claude Code, make sure your computer and account are prepared.

### Hardware and Software Requirements
You need:
- **Operating System:** Windows 11 (64-bit) or Windows 10 (version 1903 or later).
- **Internet Connection:** Required for downloading the binary and sending inference requests to Anthropic's servers.
- **Terminal:** Windows PowerShell (installed by default) or the modern **Windows Terminal** app.
- **User Permissions:** Standard user permissions. You do not need an Administrator account.

> [!NOTE]
> **No Node.js or WSL Required:** You do not need to install Node.js, npm, or configure Windows Subsystem for Linux (WSL) to run Claude Code natively on Windows. Anthropic provides a standalone native Windows binary.

### Do I Need Git for Windows?
**Git for Windows is optional but highly recommended.**

When installed, Git for Windows provides **Git Bash**, which gives Claude Code access to a Unix-compatible Bash shell for executing build and automation scripts. If Git for Windows is not installed, Claude Code seamlessly uses PowerShell for its shell operations.

Download Git from the official website:
- [Download Git for Windows](https://git-scm.com/downloads/win)

After installing Git, restart your terminal to register the new PATH entries.

### Do I Need a Claude Pro Subscription?
Claude Code requires an eligible access method from Anthropic:
1. **Paid Claude Plan:** Most individual developers access Claude Code through a paid Claude Pro or Claude Team plan.
2. **Anthropic Console API Account:** Developers can use pay-as-you-go API keys with positive billing credits.
3. **Third-Party Providers:** Commercial cloud integrations (such as AWS Bedrock or Google Cloud Vertex AI) are supported for enterprise teams.

Review the latest [Claude pricing](https://claude.com/pricing) and [authentication documentation](https://code.claude.com/docs/en/authentication) before choosing an access method.

---

## 2. Open PowerShell on Windows 11

The easiest and most reliable way to install Claude Code on Windows 11 is through PowerShell.

Follow these steps:
1. Click the Windows **Start** button (or press the Windows key).
2. Type `PowerShell` in the search bar.
3. Select **Windows PowerShell** or **PowerShell**.
4. Open the application (or open **Windows Terminal** and select a PowerShell tab).

You should see a prompt similar to:

```powershell
PS C:\Users\YourName>
```

The `PS` prefix indicates that you are in a PowerShell environment.

> [!IMPORTANT]
> **Standard User vs. Administrator:** You normally do **not** need to run PowerShell as Administrator for the native installation. The installer operates within your local user profile. Additionally, ensure you are using PowerShell rather than Command Prompt (CMD), as the installation commands differ.

---

## 3. Install Claude Code Using PowerShell

Now that PowerShell is open, you can install Claude Code with Anthropic's official native installer.

![PowerShell Native Installation Flow](/images/claude-code-windows-11/powershell-native-install-flow.svg)
*Figure 2: Breakdown of Anthropic's native PowerShell installation command on Windows 11.*

Copy and paste this command into your PowerShell window:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Press **Enter** and wait for the installation process to complete.

### What Does This Command Do?

Let's break down each component of the command:

1. **`irm` – Invoke-RestMethod:**
   `irm` is PowerShell's built-in alias for `Invoke-RestMethod`. It sends an HTTPS request to Anthropic's distribution server and retrieves the setup script content directly into memory.
2. **`https://claude.ai/install.ps1` – The Installation URL:**
   This is the official, signed Anthropic installation script designed specifically for Windows PowerShell.
3. **`| iex` – Invoke-Expression:**
   The pipe character (`|`) passes the script content to `iex` (`Invoke-Expression`), which executes the installer code on your machine.

> [!WARNING]
> **Security Best Practice:** Because this command downloads and executes remote code, always verify that the URL originates from Anthropic's official domain (`https://claude.ai/`) rather than copying installation snippets from unverified forum posts.

### What Happens During Installation?
The installer automatically:
- Detects your Windows system architecture (x64 / ARM64).
- Downloads the latest compiled `claude.exe` binary.
- Extracts the files to `%LOCALAPPDATA%\Programs\Claude` (or `%USERPROFILE%\.local\bin`).
- Appends the binary location to your user environment `PATH`.
- Configures automatic background updates.

You may not see a conventional progress bar while the file is downloading. Simply wait for the prompt to return.

---

## 4. Verify That Claude Code Was Installed Successfully

Once the installation finishes, **close your current PowerShell window and open a fresh one**.

This step is critical: a newly launched terminal session refreshes environment variables and loads the newly added `PATH` directory.

In your new PowerShell window, execute:

```powershell
claude --version
```

If everything installed properly, PowerShell will return the active version string:

```text
2.x.x (Claude Code)
```

*(The exact version number will reflect the latest release published by Anthropic.)*

### Run Environment Diagnostics
You can also run Anthropic's diagnostic utility:

```powershell
claude doctor
```

This command tests your network connectivity, checks authentication endpoints, verifies write permissions, and confirms whether your shell environment is fully operational.

> [!TIP]
> If `claude` is not recognized immediately after installation, do not reinstall right away. First, check your PATH configuration as explained in Section 9.

---

## 5. Alternative Installation Methods on Windows

While the native PowerShell installer is the recommended method for most Windows users, Anthropic supports two alternative approaches:

### Method A: Install Using Windows Command Prompt (CMD)
If you prefer legacy Windows Command Prompt, open CMD and run:

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

This command downloads `install.cmd`, executes the setup process, and deletes the temporary script file afterward. After completion, open a new CMD window and verify:

```cmd
claude --version
```

*Note: This syntax uses `&&`, which is specific to CMD and does not run identically in PowerShell.*

### Method B: Install Using WinGet (Windows Package Manager)
If you manage your software catalog through WinGet, open PowerShell and execute:

```powershell
winget install Anthropic.ClaudeCode
```

Verify the installation:

```powershell
claude --version
```

#### Updating WinGet Installations
Unlike the native PowerShell installer (which updates automatically in the background), WinGet packages must be updated manually. To update later:

```powershell
winget upgrade Anthropic.ClaudeCode
```

### Which Installation Method Is Best?
For most Windows 11 users, **Method 1 (Native PowerShell Installer)** is the best choice: it requires zero external package managers and updates seamlessly in the background.

---

## 6. Authenticate and Sign In to Claude Code

Installing the CLI places the binary on your system, but you must authenticate with your Anthropic account before you can generate code or analyze projects.

![Claude Code Windows 11 Authentication](/images/claude-code-windows-11/claude-code-windows-authentication.svg)
*Figure 3: Secure browser-based authentication connecting your Windows terminal to your Claude account.*

Open PowerShell and execute:

```powershell
claude
```

On your initial launch, Claude Code initiates the authentication flow:

```text
Welcome to Claude Code! Let's connect your Anthropic account.
Press Enter to open your browser and authenticate...
```

Follow these steps:
1. Press **Enter** in your terminal.
2. Your default Windows web browser (Microsoft Edge, Google Chrome, etc.) will open Anthropic's authorization page.
3. Sign in to your Claude account.
4. Review the requested permissions and click **Approve / Authorize**.
5. Once confirmed, return to your PowerShell window.

Claude Code will display a success message and initialize the interactive prompt:

```text
✔ Authentication successful!
Working Directory: C:\Users\YourName
> What would you like to work on today?
```

> [!NOTE]
> **API Key Users:** If you are using an Anthropic Console account or operating on a headless server, you can authenticate directly by setting an environment variable in PowerShell:
> ```powershell
> $env:ANTHROPIC_API_KEY="sk-ant-api03-your-actual-key-here"
> ```

---

## 7. Configure Git for Windows (Recommended)

While Git for Windows is not strictly mandatory, configuring it provides significant advantages for serious development on Windows 11.

![Git for Windows and Git Bash Integration](/images/claude-code-windows-11/git-for-windows-integration.svg)
*Figure 4: Comparing Claude Code's native PowerShell fallback with Git Bash tool integration on Windows.*

### Why Git for Windows Matters
1. **Git Version Control:** Allows Claude Code to inspect file diffs, track commit history, and safely revert changes.
2. **Git Bash Shell Tool:** Git for Windows includes `bash.exe`. When detected, Claude Code uses Bash for executing command-line instructions. This ensures that cross-platform developer tools, npm scripts, and Unix commands execute identically on Windows.

### Installation Steps:
1. Download the installer from [git-scm.com/downloads/win](https://git-scm.com/downloads/win).
2. Run the installer and keep the recommended defaults (especially **"Git from the command line and also from 3rd-party software"**).
3. Once installation is finished, close and re-open PowerShell.
4. Verify that Git is detected:

```powershell
git --version
```

If a version string appears (e.g., `git version 2.x.x.windows.1`), Claude Code will automatically discover Git Bash and leverage it for shell tool operations.

---

## 8. Launch Your First Claude Code Project

Now that Claude Code is installed and authenticated, let's create a test project to see how the assistant works in practice.

![First Claude Code Project Workflow on Windows 11](/images/claude-code-windows-11/windows-first-project-workflow.svg)
*Figure 5: Step-by-step workflow for launching and building your first project with Claude Code.*

### Step 1: Create a Project Folder
In PowerShell, create a dedicated directory and navigate inside:

```powershell
mkdir my-first-project
cd my-first-project
```

### Step 2: Start Claude Code
Launch the CLI inside your new folder:

```powershell
claude
```

Claude Code begins an interactive session with `my-first-project` set as its root working directory.

### Step 3: Issue a Read-Only Exploration Instruction
Copy and paste this starter instruction into Claude Code:

```text
I am learning how to use Claude Code. Analyze the current project directory. 
Explain: 
1. What files and folders exist. 
2. What the project currently contains. 
3. What technologies would be suitable for this project. 
Do not create, delete or modify any files. I want to understand the project before making changes.
```

Claude Code will inspect the directory and report that the folder is currently empty, explaining what you can build next.

### Step 4: Build a Responsive Website
Now, instruct Claude Code to scaffold a clean personal portfolio website:

```text
Create a simple, professional personal portfolio website. 
Use: 
- HTML5 
- CSS3 
- Vanilla JavaScript 

Include: 
- A homepage with hero section
- An About Me section 
- A Skills section 
- A Projects section 
- A Contact section 

Requirements: 
- Responsive design for mobile and desktop
- Modern typography 
- Professional layout 
- Accessible HTML 
- Organized CSS with CSS variables
- No unnecessary external dependencies 

Create the required files and explain how I can run the website.
```

Claude Code will:
1. Plan the file structure (`index.html`, `styles.css`, `app.js`).
2. Show you proposed file contents and diffs.
3. Prompt you for confirmation before writing to disk.

Approve each file by typing `y` or hitting **Enter**.

### Step 5: Preview Your Website in the Browser
Once the files are created, preview the site locally. If you have Python installed on Windows:

```powershell
python -m http.server 8000
```

Alternatively, double-click `index.html` inside File Explorer to open it directly in Microsoft Edge or Google Chrome. You can also view it at:

```text
http://localhost:8000
```

Congratulations! You have successfully installed Claude Code on Windows 11 and used it to generate a complete, working website project.

---

## 9. Common Claude Code Installation Errors on Windows

While the installation process is usually smooth, here are solutions for the most frequent issues Windows users encounter:

### Error 1: `'claude' is not recognized as an internal or external command`
- **Cause:** Windows cannot find `claude.exe` because the installation directory is missing from your user `PATH` environment variable.
- **Location:** The native installer places the binary in `%LOCALAPPDATA%\Programs\Claude` or `%USERPROFILE%\.local\bin`.
- **Diagnosis:** Run this PowerShell test to see if the file exists:
  ```powershell
  Test-Path "$env:USERPROFILE\.local\bin\claude.exe"
  ```
- **Solution:** If the file exists, add the folder to your user `PATH` manually or follow the official [PATH troubleshooting documentation](https://code.claude.com/docs/en/troubleshooting). After modifying PATH, restart your terminal.

### Error 2: `'irm' is not recognized as an internal or external command`
- **Cause:** You are running the command in Command Prompt (CMD) rather than PowerShell. `irm` is a PowerShell alias for `Invoke-RestMethod`.
- **Solution:** Open **PowerShell** and re-run the command, or use the CMD-specific installation string provided in Section 5.

### Error 3: `The token '&&' is not a valid statement separator`
- **Cause:** You pasted a Command Prompt command containing `&&` into PowerShell. Older PowerShell versions do not support `&&` chaining.
- **Solution:** Use the native PowerShell command (`irm https://claude.ai/install.ps1 | iex`).

### Error 4: PowerShell Script Execution Policy Restriction
- **Error:** `File install.ps1 cannot be loaded because running scripts is disabled on this system.`
- **Solution:** Open PowerShell and temporarily permit script execution for your current session:
  ```powershell
  Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
  ```
  Then re-run the installation command.

### Error 5: Installation Fails with a 403 or Network Error
- **Cause:** Corporate firewalls, enterprise proxies, or strict VPNs blocking requests to Anthropic's script distribution endpoints.
- **Solution:** Check corporate proxy settings or disconnect temporarily from restrictive VPNs. Never disable core Windows Defender security protections to bypass an error.

---

## 10. How to Update Claude Code on Windows

Keeping Claude Code up-to-date ensures you have access to the latest frontier model capabilities, bug fixes, and security patches.

### If You Used the Native PowerShell Installer:
Claude Code automatically checks for and applies updates in the background. You can also trigger an update manually at any time:

```powershell
claude update
```

### If You Used WinGet:
To update via Windows Package Manager:

```powershell
winget upgrade Anthropic.ClaudeCode
```

---

## 11. Is WSL Necessary to Run Claude Code on Windows?

**No.**

One of the most persistent misconceptions among developers is that you must set up Windows Subsystem for Linux (WSL) to use Claude Code.

**You can run Claude Code natively in Windows 11 through standard PowerShell.**

However, WSL 2 remains an excellent option if:
- Your application relies strictly on Linux-only binaries or system libraries.
- You already conduct all development inside an Ubuntu WSL environment.
- You require deep integration with Linux Docker daemon containers.

For beginners and developers building general web, Python, Node, or mobile applications, **native Windows installation is the simplest and fastest setup.**

---

## Frequently Asked Questions (FAQ)

### Can I install Claude Code on Windows 11 for free?
Installing the CLI binary is free. However, running Claude Code requires an active access method: an eligible paid Claude subscription (Pro, Team) or an Anthropic Console account with prepaid API credits.

### Do I need Node.js to install Claude Code?
No. The official native Windows installer (`install.ps1`) distributes a precompiled standalone binary that runs without Node.js or npm.

### Do I need Administrator privileges?
Normally, no. The native installer places Claude Code directly inside your user profile directory (`%LOCALAPPDATA%` or `%USERPROFILE%\.local\bin`), requiring only standard user permissions.

### Is Git Bash mandatory?
No. Git for Windows is optional. If Git Bash is not detected, Claude Code uses native PowerShell for its shell tool operations.

### Can I use Claude Code with Visual Studio Code?
Yes. Anthropic provides an official VS Code extension that connects Claude Code directly into your editor's sidebar and terminal panels. See the [official VS Code integration guide](https://code.claude.com/docs/en/vs-code).

### How do I know if Claude Code is installed correctly?
Open a new terminal window and run:
```powershell
claude --version
```
If a version number appears, Claude Code is properly installed and ready to use.

---

## Conclusion & Next Steps

Installing **Claude Code on Windows 11** is far simpler than many developers realize. With Anthropic's native PowerShell installer, you can get up and running in minutes without touching Node.js or configuring WSL.

### Quick Summary of Key Steps:
1. Open **PowerShell**.
2. Run `irm https://claude.ai/install.ps1 | iex`.
3. Open a fresh terminal and verify with `claude --version`.
4. Run `claude` and complete the one-time browser sign-in.
5. Install **Git for Windows** for optimal Bash tool compatibility.
6. Navigate into a project directory and start coding!

Now that your Windows environment is fully configured, continue your learning journey with our in-depth [Complete Claude Code Tutorial for Beginners](/tutorials/claude-code-tutorial-for-beginners), where we explore advanced prompts, multi-file refactoring, and session workflows—and learn how to standardize project conventions in our [How to Use CLAUDE.md in Claude Code](/tutorials/claude-code-claude-md-guide) guide.

For additional documentation and updates, consult the [official Claude Code documentation](https://code.claude.com/docs/en/overview) and explore [Claudaily](/tutorials) for daily guides on Anthropic's AI ecosystem.
