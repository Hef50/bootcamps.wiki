How Labrador teams change code together: **branch → commit → push → pull request → review → merge**.

You'll use this every week on your team. You already used part of it in [Step 8](Bootcamp-0-Step-8-Goldador-PR). This page explains the whole loop and gives you a short practice exercise on your todo app.

## The words

- **Branch:** a separate line of work in a repository. You make changes on a branch without affecting anyone else.
- **`main`:** the primary branch. It should always work.
- **Commit:** a saved snapshot of your changes, with a message.
- **Push:** upload your branch's commits to GitHub.
- **Pull request (PR):** a request to merge your branch into `main`, where teammates can see and comment on your changes.
- **Review:** a teammate reads your changes and approves them or asks for fixes.
- **Merge:** add your branch's changes into `main`.
- **Merge conflict:** Git can't combine two changes to the same lines by itself, so a person has to choose.
- **Diff:** a line-by-line view of what changed. Removed lines are usually red, and added lines green.

## Why teams never commit straight to `main`

- **`main` has to keep working.** If you push a broken change to `main`, everyone who pulls it is stuck.
- **Someone else should see your code first.** Reviews catch bugs, leaked secrets, and confusing code before they spread.
- **Changes stay separate and easy to undo.** A PR groups one change, so it's easy to understand, discuss, and revert.
- **Fewer collisions.** Five people editing `main` at once creates constant conflicts. Branches let everyone work in parallel.

Many team repos block direct pushes to `main`, so a PR is the only way in.

## The loop

```mermaid
flowchart LR
    A["Update main"] --> B["Create a branch"]
    B --> C["Commit changes"]
    C --> D["Push the branch"]
    D --> E["Open a pull request"]
    E --> F["Teammate reviews"]
    F -- "changes requested" --> C
    F -- "approved" --> G["Merge into main"]
    G --> A
```

## The commands

Run these in a terminal inside your project folder. Replace `feature/short-name` with a short description, like `feature/clear-completed`.

**1. Start from the latest `main`:**

```
git switch main
```

```
git pull
```

**2. Create your branch and switch to it:**

```
git switch -c feature/short-name
```

**3. Make your changes** (by hand or with your agent). Check what changed:

```
git status
```

```
git diff
```

If `git diff` fills the screen, press `q` to get back to the prompt.

**4. Commit:**

```
git add .
```

```
git commit -m "Describe the change in a few words"
```

You can make several commits on one branch.

**5. Push your branch to GitHub.** The first push needs `-u origin` plus your branch name. After that, plain `git push` works:

```
git push -u origin feature/short-name
```

**6. Open a pull request.** This opens a pre-filled PR page in your browser:

```
gh pr create --web
```

Write a title and a short description of what changed and how you tested it. Click **Create pull request**.

**7. Review.** A teammate opens the PR's **Files changed** tab, leaves comments, and approves or requests changes. To fix something, commit on the same branch and `git push` again. The PR updates automatically.

**8. Merge.** Once approved, click **Merge pull request** on GitHub (your team may use **Squash and merge**), then **Delete branch**.

**9. Update your laptop and clean up:**

```
git switch main
```

```
git pull
```

```
git branch -d feature/short-name
```

If the PR was squash-merged, Git may say the branch is "not fully merged". That's expected. Use `-D` instead of `-d`.

## Practice exercise (10 minutes, optional)

Do this on your todo app from [Step 6](Bootcamp-0-Step-6-Build-Todo-App) and [Step 7](Bootcamp-0-Step-7-Push-to-GitHub). It isn't submitted.

1. Open your `todo-app` folder and a terminal. Create a branch:

   ```
   git switch -c feature/clear-completed
   ```

2. Send this to your agent:

   ```text
   Add a "Clear completed" button that removes all completed todos. Don't change anything else. Run npm run build and fix any errors.
   ```

3. Run `npm run dev` and test the button. Press **Ctrl+C** when you're done.
4. Check your changes. **`.env.local` must not be listed:**

   ```
   git status
   ```

5. Commit and push:

   ```
   git add .
   ```

   ```
   git commit -m "Add Clear completed button"
   ```

   ```
   git push -u origin feature/clear-completed
   ```

6. Open the PR:

   ```
   gh pr create --web
   ```

7. On GitHub, open the **Files changed** tab and read your own diff, as a reviewer would. (GitHub doesn't let you approve your own PR, so skip approving.)
8. Click **Merge pull request** → **Confirm merge** → **Delete branch**.
9. Update your laptop:

   ```
   git switch main
   ```

   ```
   git pull
   ```

**✅ Done when:** your repo's **Pull requests** tab on GitHub shows one merged PR, and running `npm run dev` on `main` shows the **Clear completed** button.

---

[Back to Bootcamp 0 checklist](Bootcamp-0) · Having trouble? [Troubleshooting](Troubleshooting)
