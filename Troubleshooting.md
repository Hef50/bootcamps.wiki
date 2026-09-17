Fixes for the most common Bootcamp 0 problems, organized by step. Search this page for your exact error text: **Ctrl+F** (Mac: **Cmd+F**).

Still stuck after trying the fix? Post in {{HELP_CHANNEL}} with your **step number**, **operating system**, the **exact error text**, and a **screenshot**. Never include API keys, passwords, or recovery codes. Or come to [Bootcamp 0.5 office hours](Bootcamp-0.5-Office-Hours).

## Before anything else

### "not recognized" / "command not found"

The error looks like one of these:

- Windows: `git : The term 'git' is not recognized as the name of a cmdlet, function, script file, or operable program.`
- Mac: `zsh: command not found: git`
- Linux: `git: command not found`

**Why:** the program isn't installed, or your terminal was opened before you installed it. A terminal only learns about new programs when it starts. Technically, it looks them up in a list of folders called the **PATH**.

**Fix:**

1. Close the terminal **window** completely (not just the tab) and open a new one. If you're using VS Code or Cursor, quit the whole app and reopen it.
2. Still failing? Redo the install step for that program, then open a new terminal again.
3. Still failing on Windows? Restart your laptop.

### Am I in the right folder?

Many errors (like `Could not read package.json`) happen because the terminal is in a different folder than your project. Check where you are:

```
pwd
```

List what's in this folder:

```
ls
```

If you don't see the files you expect (like `package.json` in your todo app), open the correct folder in your editor (**File → Open Folder…**) and open a new terminal there.

## Step 0: Slack and TartanConnect

- **The invite link is expired or invalid.** Ask your team lead or a Labrador officer for a new link.
- **Slack says your email domain isn't allowed.** Try your other CMU address (`@andrew.cmu.edu` or `@cmu.edu`).
- **You can't find a channel.** Click **Channels → Browse channels** and search for it. Private channels don't appear in search. Someone has to add you.

## Step 1: GitHub account

- **The verification email didn't arrive.** Check spam. Resend it from https://github.com/settings/emails. CMU mail can take a few minutes.
- **Your username is taken.** Add a middle initial or `-cmu`, for example `jordan-t-lee`.
- **The 2FA code is rejected.** Use the newest code, and make sure your phone's date and time are set automatically.
- **You lost your phone or authenticator app.** Sign in with a recovery code. See https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/recovering-your-account-if-you-lose-your-2fa-credentials

## Step 2: Install Git

### Windows

- **`winget` is not recognized.** winget comes with the **App Installer** app. Open the Microsoft Store, search for **App Installer**, update it, then open a new Terminal window. Microsoft's guide: https://learn.microsoft.com/en-us/windows/package-manager/winget/
- **winget asks "Do you agree to all the source agreements terms?"** Type `Y` and press Enter.
- **`git` works but `gh` doesn't (or the reverse).** Open a new Terminal **window**. GitHub says a new tab isn't enough.

### macOS

- **`zsh: command not found: brew` after installing Homebrew.** You skipped Homebrew's "Next steps". On Apple Silicon Macs (M1 or newer), run these three commands, one at a time:

  ```bash
  echo >> ~/.zprofile
  ```

  ```bash
  echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> ~/.zprofile
  ```

  ```bash
  eval "$(/opt/homebrew/bin/brew shellenv zsh)"
  ```

- **A popup says a command "requires the command line developer tools".** Click **Install** and wait for it to finish, then run your command again.
- **Homebrew asks for a password and nothing appears as you type.** That's normal. Type your Mac login password and press Enter.

### Linux

- **`apt update` shows a signature or `NO_PUBKEY` error for `cli.github.com`.** GitHub changed its signing key. Run the whole GitHub CLI install block from [Step 2](Bootcamp-0-Step-2-Install-Git) again.

### All systems: logging in and pushing

- **The browser didn't open during `gh auth login`.** Open https://github.com/login/device and paste the one-time code from the terminal.
- **`remote: Invalid username or token. Password authentication is not supported for Git operations.`** GitHub doesn't accept your account password from the terminal. Connect Git to the GitHub CLI login, then try again:

  ```
  gh auth setup-git
  ```

  If that doesn't help, log in again:

  ```
  gh auth login
  ```

- **The terminal asks for a GitHub username and password.** Press **Ctrl+C** to cancel, run `gh auth setup-git`, then try again.
- **You logged in to the wrong GitHub account.** Log out, then log in again:

  ```
  gh auth logout
  ```

  ```
  gh auth login
  ```

## Step 3: Install Node.js

- **Windows: `npm : File C:\Program Files\nodejs\npm.ps1 cannot be loaded because running scripts is disabled on this system.`** Run this, type `Y` if asked, then try again:

  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```

- **Windows: `Set-ExecutionPolicy` fails, saying the setting is "overridden by a policy defined at a more specific scope".** Your laptop is managed by an organization. Type `npm.cmd` instead of `npm` in every command (for example, `npm.cmd -v` and `npm.cmd run dev`). Tell your AI agent to do the same.
- **Linux: `nvm: command not found`.** Open a new terminal, or run:

  ```bash
  \. "$HOME/.nvm/nvm.sh"
  ```

- **`node -v` shows an old version (like v18, v21, or anything below v20.19 or v22.12).** Install the LTS version again from [Step 3](Bootcamp-0-Step-3-Install-Nodejs), then open a new terminal.

### npm install problems (any step)

- **Lots of yellow `npm warn` lines, "packages are looking for funding", or "found N vulnerabilities".** Safe to ignore for Bootcamp 0.
- **`npm error enoent Could not read package.json`.** You're in the wrong folder. See [Am I in the right folder?](#am-i-in-the-right-folder)
- **Windows: `EPERM`, `EBUSY`, or "operation not permitted".** Another program is locking files. Close other editors and terminals using the project, and make sure the project isn't inside OneDrive. Then run the command again.
- **Mac/Linux: `EACCES` permission errors.** Don't use `sudo` with npm. Reinstall Node using [Step 3](Bootcamp-0-Step-3-Install-Nodejs) (the installer on Mac, nvm on Linux).
- **`ETIMEDOUT`, `ECONNRESET`, or other network errors.** Check your internet connection. On campus, use CMU-SECURE rather than a guest network. Run the command again.

## Step 4: Install VS Code and Cursor

- **Mac: `zsh: command not found: code`.** Open VS Code, press **Cmd+Shift+P**, and run **Shell Command: Install 'code' command in PATH**. Then open a new terminal.
- **Windows: `code` is not recognized.** Quit VS Code and all terminals, then reopen. If it still fails, run the VS Code installer again and make sure **Add to PATH** is checked.
- **Cursor opens a chat-style Agents window instead of the editor.** Press **Ctrl+Shift+P** (Mac: **Cmd+Shift+P**), type `Open IDE`, and press Enter.
- **The editor shows "Restricted Mode".** Click **Manage** in the banner and trust the folder.
- **Windows: the terminal inside VS Code or Cursor isn't PowerShell.** Press **Ctrl+Shift+P**, run **Terminal: Select Default Profile**, choose **PowerShell**, and open a new terminal.

## Step 5: Student AI benefits

- **Cursor says you've used your free Agent requests.** Switch to Copilot in VS Code (Copilot Free) for now. Both agents follow the same Step 6 prompts.
- **VS Code only shows paid Copilot plans.** Sign in from the Chat view with your GitHub account. Without a plan, signing in enrolls you in Copilot Free. Don't buy a plan for Bootcamp 0.
- **Your GitHub Education application was rejected.** Read the reason on https://github.com/settings/education/benefits. Common causes: the proof isn't dated for the current term, the name doesn't match your document, or 2FA is off. Fix it and reapply.
- **Your application was approved, but Copilot still isn't free.** Activation can take a few more days. Use Copilot Free until then.
- **Google AI Pro asks for a credit card.** That's expected for this offer. It charges $19.99/month after the free year unless you cancel. It's optional, so skip it if you're not comfortable.

## Step 6: Build the todo app

### Creating and running the project

- **`Operation cancelled` right after the `npm create vite` command.** The folder wasn't empty. Create a new empty folder, open it in your editor, and send Prompt 1 again. Wherever the wiki says `todo-app` afterward, use your new folder name.

  ```
  mkdir -p ~/scottylabs/todo-app-2
  ```

- **`Need to install the following packages: create-vite… Ok to proceed? (y)`.** Click in the terminal where it appeared, type `y`, and press Enter.
- **Windows: `The token '&&' is not a valid statement separator in this version.`** Windows PowerShell doesn't support `&&`. The agent chained two commands. Send it: `I'm on Windows PowerShell 5.1. Run each command separately, without &&.`
- **The agent only describes what to do, and doesn't create files or run commands.** It's in the wrong mode. Switch the agent panel to **Agent** mode, or follow the chat-only section in [Step 6](Bootcamp-0-Step-6-Build-Todo-App).
- **`Port 5173 is in use, trying another one...`.** That's fine. Open the address it prints instead, like `http://localhost:5174/`. To free port 5173, find the other terminal running `npm run dev` and press **Ctrl+C** there.
- **The browser says "This site can't be reached" at localhost.** The app isn't running. Run `npm run dev` in your `todo-app` terminal and keep that terminal open.
- **`npm run build` shows "Some chunks are larger than 500 kB".** That's a warning, not an error. Ignore it.
- **The page is blank, or shows a red error box.** Open the browser console (**F12**, or **Cmd+Option+J** on Mac), click **Console**, copy the red text, and use the fix-it template.
- **The agent made a mess and can't fix it.** Ask it: `Undo all the changes you made in your last response.` Cursor also has a restore button on earlier messages. If it's still broken, start over in a new empty folder. Prompt 1 only takes about 10 minutes.

### The "Break it down" button

- **"Missing API key".** Check all of these, then stop and restart `npm run dev`:
  - The file is named exactly `.env.local`. Not `.env`, not `.env.local.txt`.
  - It's in the project root, next to `package.json`, not inside `src`.
  - The line is `VITE_GEMINI_API_KEY=` followed by your key, with no quotes and no spaces.
  - You replaced `paste-your-key-here` and saved the file.
- **Windows: the file is secretly named `.env.local.txt`.** This happens if you created it outside your editor. Rename it inside VS Code or Cursor.
- **`API key not valid` (error 400).** Copy the key again from https://aistudio.google.com/apikey. Make sure you copied the whole key with no extra spaces. If it still fails, create a new key.
- **`PERMISSION_DENIED` (error 403).** Create a **new** key in AI Studio and use that. Google is phasing out older key types.
- **`RESOURCE_EXHAUSTED` (error 429).** You hit the free tier's rate limit. Wait a minute and try again. Daily limits reset at midnight Pacific time.
- **Model `NOT_FOUND` (error 404).** Send your agent: `The Gemini model name isn't found. Change it to a current free-tier Flash model listed at https://ai.google.dev/gemini-api/docs/models and run npm run build.`
- **`Failed to fetch` or another network error.** Check your internet connection and try again.
- **`Unexpected token` or a JSON parsing error.** Gemini's answer wasn't in the expected format. Use the fix-it template with the exact error.

## Step 7: Push to GitHub

- **`.env.local` appears in `git status`.** Don't commit. Open `.gitignore`, add `.env.local` on its own line, save, and run `git status` again.
- **`.env` (or another file starting with `.env`) appears in `git status`.** Don't commit. Rename the file to `.env.local` in your editor's file list, then run `git status` again.
- **You committed `.env.local` but have NOT pushed yet.** First add `.env.local` on its own line in `.gitignore` and save. Then remove the file from the commit by running these one at a time. The last one replaces your commit with a fixed one.

  ```
  git rm --cached .env.local
  ```

  ```
  git add .gitignore
  ```

  ```
  git commit --amend -m "Build todo app with AI Break it down button"
  ```

  Check that `.env.local` is no longer in the commit. It must not appear in this list:

  ```
  git show --stat HEAD
  ```

  **Not sure whether you pushed?** Treat it as pushed and replace your key.

- **You pushed `.env.local` or your key.** Follow [If your key was pushed](Bootcamp-0-Step-7-Push-to-GitHub#if-your-key-was-pushed) right now. Replacing the key is the only real fix.
- **`gh repo create` says the name already exists.** Pick another name:

  ```
  gh repo create todo-app-bootcamp --public --source=. --remote=origin --push
  ```

- **`error: src refspec main does not match any`.** You haven't made a commit yet. Run `git add .` and `git commit -m "..."` first.
- **`git status` says `On branch master` instead of `main`.** Rename the branch:

  ```
  git branch -m main
  ```

- **`push declined due to email privacy restrictions` (GH007).** Your GitHub settings hide your email, but your commit uses it. Find your noreply address at https://github.com/settings/emails (it ends in `@users.noreply.github.com`), then run these, using your noreply address:

  ```
  git config --global user.email "12345678+your-username@users.noreply.github.com"
  ```

  ```
  git commit --amend --reset-author --no-edit
  ```

  ```
  git push -u origin main
  ```

- **The repo was created, but the push failed.** Fix the error above, then push:

  ```
  git push -u origin main
  ```

## Step 8: Goldador PR

- **A check says your Keycloak user isn't linked to GitHub or Slack.** Do Part A of [Step 8](Bootcamp-0-Step-8-Goldador-PR). The GitHub account you link must match your member file name. Then ask for the checks to be re-run in a comment on your PR.
- **A check says your Andrew ID doesn't match a Keycloak user.** Sign in to the Keycloak page once with your CMU account (Step 8, Part A), and check the spelling of your Andrew ID.
- **`At most one file may be added or modified in 'members/' per PR`.** You changed more than one file. See what's changed:

  ```
  git status
  ```

  Undo changes to a file that shouldn't be in the PR (replace the path):

  ```
  git restore members/other-file.toml
  ```

  Then commit and push again.
- **Pull requests adding a new member are rejected unless you opened them yourself.** Open the PR from your own GitHub account, not a friend's.
- **A check fails on key order or formatting.** `full-name` must come first, then `andrew-id`. Both values need double quotes. The file must end with a newline. Installing Goldador's recommended VS Code extensions formats the file for you.
- **`git push` says `Permission to scottylabs-labrador/goldador.git denied`.** You cloned the original repo instead of your fork. Inside the `goldador` folder, run this. It adds your fork as `origin` and renames the original to `upstream`:

  ```
  gh repo fork --remote
  ```

  Then push again:

  ```
  git push -u origin add-myself
  ```

- **Windows: after committing, you fixed the capitalization of your member file name, but Git and GitHub still show the old name.** Windows treats `Jordan-Lee.toml` and `jordan-lee.toml` as the same name. Rename through a temporary name, replacing both names with yours:

  ```
  git mv members/Jordan-Lee.toml members/temp.toml
  ```

  ```
  git mv members/temp.toml members/jordan-lee.toml
  ```

  Then commit and push again.

- **You opened the PR against your own fork by mistake.** Close it. Open a new PR where **base repository** is `scottylabs-labrador/goldador`.
- **The PR says workflows are "awaiting approval".** That's normal. A reviewer approves the checks to run.
- **The Keycloak page won't let you sign in.** TODO(verify): the correct sign-in path and who to contact. For now, post in {{HELP_CHANNEL}}.

## Step 9: Submit the form

- **The form says you need permission, or won't accept file uploads.** Switch to your CMU Google account using the profile picture in the top right.
- **Your repo link doesn't work for others.** Open it in a private/incognito window. If you see a 404 page, the repo is private or the link is wrong. Run `gh repo view --json url,visibility` in your `todo-app` folder.
- **The screenshot won't upload.** Use a `.png` or `.jpg`, and take a smaller screenshot of just the browser window.

---

[Back to Bootcamp 0 checklist](Bootcamp-0)
