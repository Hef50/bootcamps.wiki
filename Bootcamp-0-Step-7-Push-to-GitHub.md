**Goal:** Save your todo app with Git and upload it to a public repository on your GitHub account, without your API key.

**Time:** 15 minutes · **You need:** Step 6 done (app working, screenshot saved)

**Words you'll see on this page:**

- **Repository (repo):** a project folder tracked by Git, including its full history. Your repo will live on your laptop and on GitHub.
- **Commit:** a saved snapshot of your files, with a short message describing what changed.
- **Push:** upload your commits to GitHub.
- **Public:** anyone on the internet can see the code. The form needs a public link.

## 🔐 Key-safety checkpoint (required, do this first)

> Your repo will be **public**. Before anything is uploaded:
>
> 1. Your key lives **only** in `.env.local`, next to `package.json`.
> 2. `.gitignore` contains `*.local` or `.env.local`.
> 3. You'll run `git status` **before the first commit** and confirm `.env.local` is **not** listed. The steps below walk you through it.
> 4. If a key is **ever** pushed, **replace it immediately**: see [If your key was pushed](#if-your-key-was-pushed) below. Deleting the commit is **not** enough.
> 5. Remember: `VITE_` variables end up in browser code. Fine on your laptop; never OK in a deployed app.

## Do this

1. Open your `todo-app` folder in your editor, and open a terminal (**Terminal → New Terminal**). If the app is still running in a terminal, press **Ctrl+C** to stop it first.
2. **Search the project for your key.** Press **Ctrl+Shift+F** (Mac: **Cmd+Shift+F**) and paste the **first 10 characters** of your key. The only result allowed is `.env.local` (seeing no results at all is also fine). If the key shows up in any other file, stop. Remove it from that file, then ask your agent to make the code read the key from `import.meta.env.VITE_GEMINI_API_KEY` instead.
3. Turn the folder into a Git repository:

   ```
   git init
   ```

   Expected: `Initialized empty Git repository in …/todo-app/.git/`

4. See which files Git would include:

   ```
   git status
   ```

   Expected: a list like the one below. **No file starting with `.env` may appear** (not `.env.local`, not `.env`). `node_modules` must not appear either.

   ```text
   On branch main

   No commits yet

   Untracked files:
     (use "git add <file>..." to include in what will be committed)
       .gitignore
       .oxlintrc.json
       README.md
       index.html
       package-lock.json
       package.json
       public/
       src/
       tsconfig.app.json
       tsconfig.json
       tsconfig.node.json
       vite.config.ts

   nothing added to commit but untracked files present (use "git add" to track)
   ```

   > **🛑 If any file starting with `.env` is in that list, STOP.** Don't run any more commands.
   >
   > - If it's `.env.local`: add a line `.env.local` to `.gitignore` and save.
   > - If it's `.env` or another `.env…` name: rename it to `.env.local` in your editor's file list.
   >
   > Then run `git status` again until no `.env` file appears.

5. Double-check that Git ignores the key file:

   ```
   git check-ignore -v .env.local
   ```

   Expected: one line ending in `.env.local`, like `.gitignore:13:*.local	.env.local`. **If nothing prints, the file is not ignored. Go back to the 🛑 box above.**

6. Choose all files for your first commit. The `.` means "everything in this folder that isn't ignored":

   ```
   git add .
   ```

   On Windows you may see many `LF will be replaced by CRLF` warnings. They're safe to ignore.

7. Save the snapshot:

   ```
   git commit -m "Build todo app with AI Break it down button"
   ```

8. Create a public repo on GitHub and upload your commit, all in one command:

   ```
   gh repo create todo-app --public --source=. --remote=origin --push
   ```

   This creates a repo named `todo-app` on your account, connects your folder to it (that connection is named `origin`), and **pushes** your commit.

9. Open the repo in your browser:

   ```
   gh repo view --web
   ```

   Check what you see: the repo name has a **Public** label, your files are listed, and **there is no `.env.local`** in the file list. <!-- SCREENSHOT: GitHub repo page for todo-app showing the Public label and the file list without .env.local -->

## ✅ Check that it worked

```
gh repo view --json url,visibility
```

Expected (with your username):

```text
{
  "url": "https://github.com/jordan-lee/todo-app",
  "visibility": "PUBLIC"
}
```

Copy that `url` somewhere. You'll need it for the form in Step 9.

```
git status
```

Expected: the last line says `nothing to commit, working tree clean`.

## If your key was pushed

If `.env.local` or your key appears anywhere on GitHub, even for a minute:

1. **Replace the key now.** Go to https://aistudio.google.com/apikey, create a **new** key, and put it in your `.env.local`.
2. **Delete the old key** so it stops working. TODO(verify): confirm the delete option on AI Studio's API Keys page. Google's leak checklist says to disable or delete it in Google Cloud Console: https://ai.google.dev/gemini-api/docs/api-key
3. Tell us in {{HELP_CHANNEL}}. We'll help you clean up the repo. Don't post the key.

**Deleting the commit, the file, or even the whole repo does not make the old key safe.** Anyone could have copied it already. Only replacing the key does. GitHub says the same: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository

## If this didn't work

- **`.env.local` shows up in `git status`.** Add `.env.local` on its own line in `.gitignore`, save, and run `git status` again. If you already committed but haven't pushed, see [Troubleshooting → Step 7](Troubleshooting#step-7-push-to-github).
- **`gh repo create` says the name already exists on your account.** Run it again with a different name:

  ```
  gh repo create todo-app-bootcamp --public --source=. --remote=origin --push
  ```
- **`git commit` says "Author identity unknown".** Redo "tell Git who you are" in [Step 2](Bootcamp-0-Step-2-Install-Git), then run the commit again.

More fixes: [Troubleshooting → Step 7](Troubleshooting#step-7-push-to-github)

---

[← Previous: Step 6](Bootcamp-0-Step-6-Build-Todo-App) · [Back to checklist](Bootcamp-0) · [Next: Step 8 →](Bootcamp-0-Step-8-Goldador-PR)
