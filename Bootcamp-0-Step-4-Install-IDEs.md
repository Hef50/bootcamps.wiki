**Goal:** Install VS Code and Cursor, and learn to open a folder and a terminal in each.

**Time:** 25 minutes · **You need:** Steps 2 and 3 done

An **IDE** (code editor) is the app where you read and write code. **VS Code** is the most widely used free editor. **Cursor** is built on VS Code and adds a built-in AI agent. They look almost the same. Labrador teams use both, so install both.

## Do this

### 1. Install VS Code

Go to https://code.visualstudio.com/download and follow your system:

- **Windows:** click the **Windows** button (the "User Installer"). Run it.
  - On the **Select Additional Tasks** page, check both **Add "Open with Code" action…** boxes.
  - Leave **Add to PATH** checked. The **PATH** is the list of places your terminal looks for programs. This setting lets you start VS Code by typing `code`.
- **macOS:** click the **Mac** button. Open the downloaded file and drag **Visual Studio Code** into your **Applications** folder. Open it from Applications.
  - Then press **Cmd+Shift+P**, type `shell command`, and choose **Shell Command: Install 'code' command in PATH**.
- **Linux (Ubuntu/Debian):** click the **.deb** button. Then, in Terminal:

  ```bash
  cd ~/Downloads && sudo apt install ./code_*.deb
  ```

Official guides: [Windows](https://code.visualstudio.com/docs/setup/windows) · [macOS](https://code.visualstudio.com/docs/setup/mac) · [Linux](https://code.visualstudio.com/docs/setup/linux)

### 2. Install Cursor

1. Go to https://cursor.com/download and download the version for your system:
   - **Windows:** the **User** installer, **x64** (pick ARM64 only on a Snapdragon laptop).
   - **macOS:** **Universal**.
   - **Linux:** the **.deb** file. Install it the same way as VS Code: in Terminal, run `cd ~/Downloads`, then `sudo apt install ./` followed by the file's name.
2. Open Cursor and click **Sign up** or **Log in**. You can sign up with your GitHub account. The free **Hobby** plan doesn't need a credit card.
3. If Cursor offers to import VS Code settings, either choice is fine.
4. If Cursor opens a chat-style **Agents** window instead of a file editor, press **Ctrl+Shift+P** (Mac: **Cmd+Shift+P**), type `Open IDE`, and press Enter.

### 3. Close and reopen your terminal

Close every terminal window and open a new one, so the `code` and `cursor` commands work.

### 4. Make a folder for your Labrador work

Run this in your terminal. It creates a `scottylabs` folder in your home folder (on Windows, `C:\Users\<you>\scottylabs`):

```
mkdir -p ~/scottylabs
```

On Windows this prints a small table with `Mode`, `LastWriteTime`, and `Name scottylabs`. On Mac and Linux it prints nothing. If you see "already exists", that's fine: the folder is there.

Windows tip: keep code out of OneDrive folders. OneDrive syncing breaks npm installs.

### 5. Open the folder and a terminal in VS Code

1. Open VS Code.
2. Click **File → Open Folder…** and go to the `scottylabs` folder:
   - **Windows:** click the address bar at the top of the dialog, type `%USERPROFILE%\scottylabs`, and press Enter. Then click **Select Folder**.
   - **Mac:** press **Cmd+Shift+H** to jump to your home folder, click **scottylabs**, then click **Open**.
   - **Linux:** click **Home** in the sidebar, click **scottylabs**, then click **Open**.
3. If VS Code asks **Do you trust the authors of the files in this folder?**, click **Yes, I trust the authors**. It's your own folder.
4. Click **Terminal → New Terminal**. A terminal panel opens at the bottom, already inside your folder. On Windows it's PowerShell, the same terminal you've been using. <!-- SCREENSHOT: VS Code with the scottylabs folder open and the integrated terminal panel visible at the bottom -->

From now on you can run commands here instead of in a separate terminal app. Shortcut to show or hide it: **Ctrl+`** (the backtick key, left of 1), on Mac too.

### 6. Do the same in Cursor

1. Open Cursor.
2. **File → Open Folder…** → go to **scottylabs** the same way as in VS Code, and open it.
3. **Terminal → New Terminal**.
4. Find the AI agent panel: press **Ctrl+I** (Mac: **Cmd+I**). You'll use it in Steps 5 and 6.

### 7. Make VS Code Git's text editor

Sometimes Git asks you to write a message. This makes it open VS Code for that, instead of a confusing terminal editor:

```
git config --global core.editor "code --wait"
```

## ✅ Check that it worked

```
code --version
```

Expected: three lines, similar to this (your numbers will differ):

```text
1.137.0
645f29cc3176500b4b5762ba887cf2a7f0ffdf2c
x64
```

```
cursor --version
```

Expected: the same three-line pattern with Cursor's version, like `3.14.7`. If `cursor` isn't found on a Mac, that's fine; Cursor opening is enough.

Then, in the VS Code terminal with the `scottylabs` folder open:

```
pwd
```

Expected: a path ending in `scottylabs`. On Windows it looks like this:

```text
Path
----
C:\Users\jordan\scottylabs
```

On Mac it looks like `/Users/jordan/scottylabs`, and on Linux like `/home/jordan/scottylabs`.

## If this didn't work

- **`code` is not recognized / command not found.** Close all terminals and open a new one. On a Mac, run the "Shell Command: Install 'code' command in PATH" step.
- **The terminal panel doesn't open.** Use the menu **Terminal → New Terminal**. Some laptop keyboards need Fn for shortcuts.
- **The VS Code or Cursor window shows "Restricted Mode".** Click **Manage** in the banner and choose **Trust**.

More fixes: [Troubleshooting → Step 4](Troubleshooting#step-4-install-vs-code-and-cursor)

---

[← Previous: Step 3](Bootcamp-0-Step-3-Install-Nodejs) · [Back to checklist](Bootcamp-0) · [Next: Step 5 →](Bootcamp-0-Step-5-Student-AI-Benefits)
