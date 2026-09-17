**Goal:** Install the LTS version of Node.js, which also installs npm.

**Time:** 10 minutes · **You need:** Step 2 done, and the terminal from Step 2

**Node.js** runs JavaScript on your laptop instead of only in a browser. The tools that build React apps need it. **npm** comes with Node. It downloads **packages**: code libraries other people wrote that your project uses.

**LTS** means "long-term support": the stable version most people should use. Always pick LTS, not "Current".

## Do this

Follow **only** the section for your operating system.

### Windows

1. Go to https://nodejs.org/en/download
2. Find the prebuilt installer section. Check that the version says **LTS** and the system says **Windows**, then click **Windows Installer (.msi)**. <!-- SCREENSHOT: nodejs.org download page with the LTS version and "Windows Installer (.msi)" button highlighted -->
   - Most laptops are **x64**. Pick **ARM64** only if your laptop has a Snapdragon processor.
3. Run the downloaded file and click **Next** through the installer, keeping the defaults.
   - On the **Tools for Native Modules** page, **leave the box unchecked**. You don't need those tools.
4. Close every Terminal window, then open a new one.
5. Allow npm to run in PowerShell. Windows blocks PowerShell scripts by default, and npm uses one. This setting allows scripts on your own user account only:

   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

   If it asks "Do you want to change the execution policy?", type `Y` and press Enter.

### macOS

1. Go to https://nodejs.org/en/download
2. Check that the version says **LTS** and the system says **macOS**, then click **macOS Installer (.pkg)**.
3. Open the downloaded file and click **Continue** through the installer, keeping the defaults. Enter your Mac password when asked.
4. Quit Terminal (Cmd+Q) and open it again.

### Linux (Ubuntu or Debian)

Node's website recommends **nvm**, a tool that installs and switches Node versions.

1. Make sure `curl` is installed:

   ```bash
   sudo apt install curl -y
   ```

2. Install nvm:

   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.7/install.sh | bash
   ```

3. Load nvm into this terminal:

   ```bash
   \. "$HOME/.nvm/nvm.sh"
   ```

4. Install the current LTS version of Node:

   ```bash
   nvm install --lts
   ```

## ✅ Check that it worked

```
node -v
```

Expected (the exact number may differ). Any current LTS version (v24 or newer) works. Older versions must be at least **v20.19** or **v22.12**.

```text
v24.21.0
```

```
npm -v
```

Expected (any number is fine):

```text
11.19.0
```

## If this didn't work

- **Windows: "npm.ps1 cannot be loaded because running scripts is disabled on this system."** You skipped step 5 above. Run the `Set-ExecutionPolicy` command, then try `npm -v` again.
- **"node is not recognized" or "command not found: node".** Close the terminal window completely and open a new one. On Linux, run step 3 again.
- **`node -v` shows an older version, like v18, v21, or v22.5.** You had an older Node installed. Install the LTS version again using the steps above, then open a new terminal.

More fixes: [Troubleshooting → Step 3](Troubleshooting#step-3-install-nodejs)

---

[← Previous: Step 2](Bootcamp-0-Step-2-Install-Git) · [Back to checklist](Bootcamp-0) · [Next: Step 4 →](Bootcamp-0-Step-4-Install-IDEs)
