**Goal:** Use an AI agent to build a small todo app that runs on your laptop and uses one AI feature.

**Time:** 60 minutes · **You need:** Steps 3, 4, and 5 done, and a **personal Google account** (you must be 18 or older)

You'll copy two prompts into your agent. The finished app lets you add, complete, and delete todos. It also has a **Break it down** button that asks Google's Gemini AI for 3 subtasks. The app only runs on your laptop. You won't put it on the internet.

**Words you'll see on this page:**

- **React:** a popular library for building web pages out of reusable pieces. **TypeScript** is JavaScript with extra checks that catch mistakes early. **Vite** is the tool that creates and runs the project.
- **Build:** turn your code into files a browser can run. The build also reports errors, so agents use it to check their work.
- **Dev server:** a program (`npm run dev`) that shows your app in a browser while you work on it.
- **localhost:** your own laptop. `http://localhost:5173` is a web page served from your laptop, which only you can see.
- **API:** a way for one program to ask another program for something. Your app will ask Gemini for subtasks.
- **API key:** a secret code that proves the request comes from you. It works like a password.
- **Environment variable:** a setting kept outside your code, often in a file like `.env.local`, so secrets don't end up in your code.
- **Commit, push, public repository:** Git words you'll use in Step 7. In short, a commit saves a snapshot, pushing uploads it to GitHub, and a public repository is one anyone on the internet can see.

## 🔐 API key safety: read this first (required)

> **Treat your API key like a password. These rules are not optional.**
>
> 1. Your key goes in **one place only**: a file named exactly **`.env.local`** in your project folder.
> 2. Make sure `.gitignore` ignores that file. A **`.gitignore`** file lists files Git should never upload. Vite's default `.gitignore` has the line `*.local`, which covers `.env.local`. **A file named `.env` is not ignored.** Don't use that name.
> 3. In Step 7, run `git status` **before your first commit** and confirm `.env.local` is **not** listed.
> 4. If your key is ever pushed to GitHub, **replace it immediately**: create a new key in Google AI Studio, put the new key in `.env.local`, and delete the old key. **Deleting the commit or the repository is not enough.** Automated scanners search public GitHub for keys, and copies can survive elsewhere.
> 5. Never paste your key into an AI chat, Slack, a screenshot, or a shared doc.
> 6. **Don't let your agent read `.env.local`.** If it asks to open, print, or search that file, reject the action. Your key would be sent to the AI company and could show up in the chat.
>
> **Why this app is only for your laptop:** Vite puts any variable whose name starts with `VITE_` into the JavaScript your browser downloads, so anyone who can open the app can read the key. That's acceptable for local practice, because only you can open `localhost`. It's **never** acceptable for a deployed app. Real apps call AI APIs from a server.

## Part A: Get your Gemini API key (5 min)

Google's Gemini API terms require you to be **18 or older**. If you're under 18, don't create a key. Message {{HELP_CHANNEL}} instead. TODO(Haresh): decide the path for students under 18 (for example, pair with a teammate, or skip the AI feature).

1. Go to https://aistudio.google.com/apikey and sign in with a **personal** Google account. TODO(verify): whether CMU (andrew.cmu.edu) Google accounts are allowed to use AI Studio.
2. Accept the terms if asked. Note: on the free tier, Google may use what you send to improve its products, and people may review it. Don't send personal information.
3. On the **API Keys** page, click **Create API key**. New accounts may already have one listed. TODO(verify): whether AI Studio asks for a key name or project after clicking "Create API key", and what to choose. <!-- SCREENSHOT: Google AI Studio API Keys page with the "Create API key" button and the copy icon highlighted -->
4. **Leave this browser tab open.** You'll copy the key in Part D. Don't paste it anywhere yet.

## Part B: Make the project folder and open it (5 min)

1. In a terminal, create an empty folder for the app:

   ```
   mkdir -p ~/scottylabs/todo-app
   ```

   On Windows this prints a small table ending in `todo-app`. On Mac and Linux it prints nothing.

2. Open **Cursor** (or VS Code, if you're using Copilot).
3. **File → Open Folder…** → go to `scottylabs` the same way as in [Step 4](Bootcamp-0-Step-4-Install-IDEs) (on Windows, type `%USERPROFILE%\scottylabs` in the address bar) → select **todo-app** → open it. Trust the folder if asked.
4. Open the agent panel: **Ctrl+I** / **Cmd+I** in Cursor, or the Chat view in VS Code. Make sure it's in **Agent** mode, so it can edit files and run commands.

## Part C: Prompt 1, build the todo app (15–20 min)

1. Copy this whole prompt into the agent and send it:

   ```text
   I'm a beginner. Build a small todo app in the current folder.
   Run each terminal command on its own. Don't chain commands with &&.

   1. Check that the current folder is empty. If it isn't, stop and tell me.
   2. Run this exact command to create a Vite + React + TypeScript project here:
      npm create --yes vite@latest . -- --template react-ts --no-interactive
   3. Run: npm install
   4. Replace the starter page with a todo app:
      - A text box and an "Add" button. Pressing Enter also adds. Ignore empty input.
      - Each todo shows a checkbox to mark it complete (completed todos are crossed out), its text, and a "Delete" button.
      - Save todos in localStorage so they stay after a page refresh.
      - Put the component in src/App.tsx and its styles in src/App.css. Remove the starter logos and demo content. Keep the design simple and readable.
      - Don't add any other libraries.
   5. Run: npm run build. Fix any errors until it succeeds.
   6. Don't start the dev server. When you're done, tell me in 2-3 sentences what you built.
   ```

2. The agent will ask permission for some actions. **Read each one before you click.**
   - **Allow:** `npm` commands, commands that only look at files (like `ls`, `dir`, `cat`, or `Get-ChildItem`), and creating, editing, or deleting files **inside `todo-app`**. Deleting starter files like logos is expected.
   - **Reject:** anything that deletes a whole folder, anything outside `todo-app`, and anything that opens or prints `.env.local`. If you're unsure, reject it and ask the agent why it needs it.
3. Wait until the agent says it's done. Warnings in yellow during `npm install` or `npm run build` are safe to ignore, including `npm warn deprecated`, "packages are looking for funding", and "Some chunks are larger than 500 kB".
4. Open the terminal in your editor (**Terminal → New Terminal**) and start the app:

   ```
   npm run dev
   ```

5. Hold **Ctrl** (Mac: **Cmd**) and click the `http://localhost:5173/` link in the terminal. Your browser opens the app.

**✅ Success after Prompt 1:** you see a page with a text box, an **Add** button, and an empty list. Add three todos, check one off (it gets crossed out), delete one, then refresh the page. The remaining todos are still there. <!-- SCREENSHOT: browser at localhost:5173 showing the todo app with three todos, one crossed out -->

6. Stop the app before Prompt 2: click in the terminal and press **Ctrl+C** (on Mac too). If asked `Terminate batch job (Y/N)?`, type `Y`.

## Part D: Prompt 2, add the "Break it down" button (15–20 min)

1. Copy this whole prompt into the agent and send it:

   ```text
   Add an AI feature to this todo app.
   Run each terminal command on its own. Don't chain commands with &&.

   1. Run: npm install @google/genai
   2. Create src/ai.ts with a function breakItDown(todoText: string): Promise<string[]> that:
      - reads the key from import.meta.env.VITE_GEMINI_API_KEY, and throws the error "Missing API key" if it is empty or still equals "paste-your-key-here"
      - creates the client with new GoogleGenAI({ apiKey })
      - calls ai.models.generateContent with model "gemini-flash-latest" and config { responseMimeType: "application/json" }
      - asks for exactly 3 short, concrete subtasks as a JSON array of strings, then parses response.text and returns the 3 strings
   3. In src/App.tsx, add a "Break it down" button to each todo. When clicked, show "Thinking..." and then show the 3 subtasks as a list under that todo. If it fails, show the error message under that todo in red.
   4. Create a file named exactly .env.local in the project root (next to package.json) containing this one line:
      VITE_GEMINI_API_KEY=paste-your-key-here
      Don't create a file named .env. Don't put a real API key in any file, and don't ask me for my key. After creating .env.local, never open, print, or search it again.
   5. Make sure .gitignore ignores .env.local (the line *.local counts). If it doesn't, add a line: .env.local
   6. Run: npm run build. Fix any errors until it succeeds.
   7. Don't start the dev server. Tell me in 2-3 sentences what changed.
   ```

2. When the agent is done, do this **key-safety checkpoint** yourself:
   1. In the file list on the left, find **`.env.local`**. It must be at the top level, next to `package.json`, not inside `src`.
   2. The name must be exactly `.env.local`. If the agent made a file named `.env`, right-click it → **Rename** → `.env.local`.
   3. Open **`.gitignore`** and confirm it has a line `*.local` or `.env.local`. If neither is there, add `.env.local` on its own line and save.
3. Open `.env.local`. Replace `paste-your-key-here` with your key from the AI Studio tab. No quotes, no spaces:

   ```text
   VITE_GEMINI_API_KEY=your-actual-key-goes-here
   ```

4. Save the file (**Ctrl+S** / **Cmd+S**), then close its tab.
5. Start the app again. Vite only reads `.env.local` when it starts, so you **must** restart it after changing that file:

   ```
   npm run dev
   ```

6. Refresh the browser tab. Add a todo like `Plan a birthday party` and click **Break it down**.

**✅ Success after Prompt 2:** "Thinking..." appears briefly, then 3 subtasks appear under that todo, such as "Pick a date", "Make a guest list", and "Order a cake". <!-- SCREENSHOT: todo app with "Plan a birthday party" expanded into 3 AI subtasks -->

## 📸 Screenshot checkpoint (needed for the form)

Take a screenshot now, while the app is running:

- Show the browser window with your app, **including the address bar showing `localhost`**.
- Show at least one todo with its 3 AI subtasks.
- **Don't** include `.env.local` or your key.

How to take one:

- **Windows:** press **Windows+Shift+S** and drag over the window. Windows 11 saves it in `Pictures\Screenshots`, or `OneDrive\Pictures\Screenshots` if OneDrive backs up your pictures.
- **Mac:** press **Cmd+Shift+4** and drag over the window. It saves to your Desktop.
- **Linux:** press **Print Screen**. It usually saves to `Pictures/Screenshots`.

## If something breaks: the fix-it template

Errors are normal. Most beginners need one or two rounds of this. Find the **exact** error text:

- **Terminal:** red text after running a command.
- **Browser page:** a red error box, or the red error message under a todo.
- **Browser console:** if the page is blank, press **F12** (Mac: **Cmd+Option+J**), click **Console**, and copy the red lines. The **console** is where the browser shows your app's error messages.

Before sending an error, make sure your key isn't in it: open `.env.local`, look at the first 6 characters of your key, close the file, and check that those characters don't appear in the error. If they do, replace the key in the error text with `XXXX`. Then send this to your agent:

```text
Here's the exact error I see: <paste>. Fix it, then explain what went wrong in one sentence.
```

After the agent fixes it, stop the app (**Ctrl+C**), start it again, and refresh the browser:

```
npm run dev
```

**Still broken after 2 rounds?** Stop and get help. See [Troubleshooting → Step 6](Troubleshooting#step-6-build-the-todo-app), or post in {{HELP_CHANNEL}} with a screenshot of the error. Don't include your key.

## Using only a chat website?

If your AI only lives in a chat website (like the Gemini app, ChatGPT, or Claude.ai), it can't run commands or create files. You do those parts by hand, in the terminal inside your `todo-app` folder.

1. Do Parts A and B above. Then create the project and install its packages:

   ```
   npm create --yes vite@latest . -- --template react-ts --no-interactive
   ```

   ```
   npm install
   ```

2. Paste this line first, then Prompt 1, into the chat:

   ```text
   I'm using a chat window, so you can't run commands or edit files. I already created the project and ran npm install. Skip the steps that run commands, and skip anything about .env.local. Give me the complete final contents of every file you create or change, one code block per file, with the file path written above each block.
   ```

3. For each file the chat gives you, open it in your editor (or create it: right-click the folder → **New File**), select everything (**Ctrl+A** / **Cmd+A**), paste the new contents, and save.
4. Start the app and check the Prompt 1 success description above:

   ```
   npm run dev
   ```

5. Stop the app (**Ctrl+C**). Install the Gemini package yourself:

   ```
   npm install @google/genai
   ```

6. Paste the same first line again, then Prompt 2, into the chat. Update the files it gives you. **If it gives you a `.env.local` file, skip it.**
7. Now create `.env.local` yourself: right-click the empty space in the file list → **New File** → name it `.env.local` → add the line `VITE_GEMINI_API_KEY=` followed by your key → save. Then do the key-safety checkpoint in Part D. **Never paste `.env.local` into the chat.**
8. Start the app again and check the Prompt 2 success description:

   ```
   npm run dev
   ```

9. Use the fix-it template the same way. Paste the full error into the chat, after checking it doesn't contain your key.

## ✅ Check that it worked

In the terminal inside `todo-app`:

```
npm run dev
```

Expected (the version and time will differ):

```text
> todo-app@0.0.0 dev
> vite

  VITE v8.3.0  ready in 900 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

Then, in the browser at that address: you can add, complete, and delete todos. They survive a refresh. **Break it down** shows 3 subtasks. You've saved your screenshot.

## If this didn't work

- **The app shows "Missing API key".** The file must be named exactly `.env.local`, sit next to `package.json`, and contain `VITE_GEMINI_API_KEY=` followed by your key. Then **restart** `npm run dev`.
- **Creating the project said "Operation cancelled".** The folder wasn't empty. Create a new empty folder (like `~/scottylabs/todo-app-2`), open that, and send Prompt 1 again. Wherever this wiki says `todo-app` afterward, use your new folder name.
- **The browser page is blank.** Open the browser console (F12 → **Console**) and use the fix-it template with the red error text.

More fixes: [Troubleshooting → Step 6](Troubleshooting#step-6-build-the-todo-app)

## Optional stretch: extra features for fun

> **Not required and not submitted.** Only do this after Steps 7–9, and try it on a branch (see [Feature branch workflow](Feature-Branch-Workflow)).

Ideas to try with your agent:

- An **Add all as todos** button that turns the 3 subtasks into real todos.
- Filters: **All**, **Active**, and **Completed**.
- Double-click a todo to edit its text.
- Due dates, with overdue todos highlighted.
- A counter like "3 left" and a **Clear completed** button.
- A dark mode toggle.

Before committing stretch work, check `git status` again. `.env.local` must never appear.

---

[← Previous: Step 5](Bootcamp-0-Step-5-Student-AI-Benefits) · [Back to checklist](Bootcamp-0) · [Next: Step 7 →](Bootcamp-0-Step-7-Push-to-GitHub)
