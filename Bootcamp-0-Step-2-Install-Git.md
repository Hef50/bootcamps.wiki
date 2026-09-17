**Goal:** Install Git and the GitHub CLI, tell Git who you are, and log in to GitHub from your laptop.

**Time:** 25 minutes · **You need:** Step 1 done

**Git** is a tool that records every change to your code, so you can undo mistakes and work with a team. The **GitHub CLI** (`gh`; CLI means "command-line interface") is a small tool that logs you in to GitHub and does GitHub tasks from the terminal.

## Before you start: the terminal

A **terminal** is an app where you type commands instead of clicking. You'll use it a lot. The terminal for each system:

| Your laptop | Terminal we use | How to open it |
|---|---|---|
| Windows | **PowerShell**, inside the Terminal app | Press the Windows key, type `Terminal`, press Enter |
| macOS | **Terminal** | Press Cmd+Space, type `Terminal`, press Enter |
| Linux | **Terminal** | Press Ctrl+Alt+T, or find "Terminal" in your apps |

How to run a command from this wiki:

1. Hover over a gray code box and click the copy button in its corner.
2. Click in your terminal and paste: **Ctrl+V** on Windows, **Cmd+V** on Mac, **Ctrl+Shift+V** on Linux.
3. Press **Enter**. Wait until the command finishes before running the next one. You'll know it's done when a new line appears ready for typing: it starts with `PS C:\Users\...>` on Windows, and ends in `%` or `$` on Mac and Linux.

When a command asks for your password (Mac and Linux), nothing appears as you type. That's normal. Type it and press Enter.

## Do this

Follow **only** the section for your operating system, then continue with "All systems".

### Windows

1. Open **Terminal** (it opens PowerShell).
2. Install Git using **winget**, the app installer built into Windows 11:

   ```powershell
   winget install --id Git.Git -e --source winget
   ```

   - If winget asks you to agree to source terms, type `Y` and press Enter.
   - If Windows asks "Do you want to allow this app to make changes?", click **Yes**. If the terminal seems frozen, look for a flashing shield icon on the taskbar and click it. The question may be hiding behind other windows.

3. Install the GitHub CLI:

   ```powershell
   winget install --id GitHub.cli --source winget
   ```

4. **Close the Terminal window completely** (not just the tab) and open a new one. New programs only show up in new windows.

### macOS

1. Open **Terminal**.
2. Install Homebrew, a tool that installs developer software on Macs:

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

   - Enter your Mac login password when asked, then press Enter to continue.
   - If it installs Apple's "Command Line Tools", let it finish. They include Git. This can take 5–15 minutes.
   - At the end, Homebrew prints **Next steps** with one or two commands. **Copy and run those commands.** They let your terminal find Homebrew.

3. Install the GitHub CLI:

   ```bash
   brew install gh
   ```

4. Quit Terminal (Cmd+Q) and open it again.

### Linux (Ubuntu or Debian)

1. Open **Terminal**.
2. Install Git:

   ```bash
   sudo apt update && sudo apt install git -y
   ```

3. Install the GitHub CLI from GitHub's official package source. Copy the whole block at once:

   ```bash
   (type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
       && sudo mkdir -p -m 755 /etc/apt/keyrings \
       && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
       && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
       && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
       && sudo mkdir -p -m 755 /etc/apt/sources.list.d \
       && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
       && sudo apt update \
       && sudo apt install gh -y
   ```

   Don't use Ubuntu's own `gh` package. GitHub says some of those versions are broken. This block comes from https://github.com/cli/cli/blob/trunk/docs/install_linux.md

### All systems: tell Git who you are

Git stamps your name and email on every change you save. Run each command, replacing the example text but keeping the quotes:

```
git config --global user.name "Your Name"
```

```
git config --global user.email "you@example.com"
```

Use your **CMU email**, which you added to GitHub in Step 1. That links your commits to your GitHub profile. This email will be visible in public repositories. If you'd rather keep it private, use your GitHub "noreply" address instead: find it at https://github.com/settings/emails (it ends in `@users.noreply.github.com`).

Name the first branch of new projects `main` (a **branch** is a separate line of work in a project; `main` is the primary one):

```
git config --global init.defaultBranch main
```

### All systems: log in to GitHub

GitHub does **not** accept your account password when you upload code from the terminal. Instead, the GitHub CLI logs you in through your browser once and remembers it.

```
gh auth login
```

Answer the questions with the arrow keys and Enter:

| Question | Choose |
|---|---|
| Where do you use GitHub? | **GitHub.com** |
| What is your preferred protocol for Git operations on this host? | **HTTPS** |
| Authenticate Git with your GitHub credentials? | **Yes** |
| How would you like to authenticate GitHub CLI? | **Login with a web browser** |

Then:

1. The terminal shows a one-time code like `ABCD-1234`. Don't press Ctrl+C to copy it: in a terminal that cancels the command. Just remember the code. Newer versions also copy it for you.
2. Press Enter. Your browser opens a GitHub page.
3. Type or paste the code, click **Continue**, then **Authorize GitHub**. <!-- SCREENSHOT: GitHub device activation page with the one-time code field -->
4. Back in the terminal, wait for `Logged in as your-username`.

## ✅ Check that it worked

```
git --version
```

Expected (any version starting with `2.` is fine):

```text
git version 2.55.0
```

On Windows it ends in `.windows.1`. On a Mac it may end in `(Apple Git-...)`. Both are fine.

```
git config --global user.name
```

Expected: the name you entered, like `Jordan Lee`.

```
git config --global user.email
```

Expected: the email you entered, like `jlee@andrew.cmu.edu`.

```
gh auth status
```

Expected (your username and details will differ):

```text
github.com
  ✓ Logged in to github.com account jordan-lee (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

## If this didn't work

- **`git` or `gh` is "not recognized" (Windows) or "command not found" (Mac/Linux).** Close the terminal window completely and open a new one. On a Mac, make sure you ran Homebrew's "Next steps" commands.
- **`winget` is not recognized (Windows).** Update **App Installer** from the Microsoft Store, then open a new Terminal window.
- **The browser didn't open during `gh auth login`.** Open https://github.com/login/device yourself and paste the code.

More fixes: [Troubleshooting → Step 2](Troubleshooting#step-2-install-git)

---

[← Previous: Step 1](Bootcamp-0-Step-1-GitHub-Account) · [Back to checklist](Bootcamp-0) · [Next: Step 3 →](Bootcamp-0-Step-3-Install-Nodejs)
