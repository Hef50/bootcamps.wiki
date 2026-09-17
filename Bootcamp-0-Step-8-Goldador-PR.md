**Goal:** Register yourself as a Labrador member by opening a pull request that adds your file to the Goldador repository.

**Time:** 30 minutes · **You need:** Steps 0, 1, 2, and 4 done, your GitHub username, and your Andrew ID

> **TODO(Hana):** Confirm this step order matches the current Goldador process. Also confirm (1) whether students should add only their member file in Bootcamp 0, or also add themselves to a team file, and (2) whether "PR submitted" (open, not yet merged) is enough for Bootcamp 1.

## What Goldador is

**Goldador** is the repository that decides who gets access to what in Labrador. When your member file is merged, you're added to Labrador's GitHub organization, shared Google Drive, and Google Group. Team files give access to team repos and Slack channels. Instead of an admin clicking buttons, access is managed by files that everyone can review.

The official member guide is https://goldador.scottylabs.org/. This page follows it step by step.

**Words you'll see on this page:**

- **Fork:** your own copy of someone else's repository, on your GitHub account. You can change your fork freely without touching the original.
- **Clone:** download a repository from GitHub to your laptop.
- **Pull request (PR):** a request to copy your changes from your fork (or branch) into the original repository. Reviewers look at the changes before accepting them.
- **Merge:** accept a pull request, so its changes become part of the original repository.

Why a fork? You can't change Goldador directly, and that's on purpose. You change your copy, then ask for your change to be pulled in. This is how most open-source projects work.

## Do this

### Part A: Link your accounts in Keycloak (5 min)

**Keycloak** is the ScottyLabs login system. Goldador's automatic checks look you up there. **Your PR will fail unless your Keycloak account is linked to both GitHub and Slack.**

1. Make sure you're signed in to ScottyLabs Slack in your browser: https://scottylabs.slack.com
2. Open the Keycloak linked-accounts page: https://idp.scottylabs.org/realms/labrador/account/account-security/linked-accounts
3. Sign in with your CMU account. This creates your Keycloak account the first time. TODO(verify): the exact sign-in button label (Goldador's config names the CMU login "CMU SAML").
4. Next to **GitHub**, click **Link account** and authorize. <!-- SCREENSHOT: Keycloak "Linked accounts" page showing GitHub and Slack rows with Link buttons -->
5. Next to **Slack**, click **Link account** and authorize.

### Part B: Fork and clone Goldador (3 min)

1. In a terminal, go to your `scottylabs` folder:

   ```
   cd ~/scottylabs
   ```

2. Fork Goldador to your account and download your fork, in one command:

   ```
   gh repo fork scottylabs-labrador/goldador --clone
   ```

   Expected: messages that it created your fork (or found an existing one) and cloned it into a `goldador` folder.

3. Go into the new folder:

   ```
   cd goldador
   ```

4. Open the `goldador` folder in **VS Code**: **File → Open Folder…** → go to `scottylabs` (on Windows, type `%USERPROFILE%\scottylabs` in the address bar) → select **goldador** → open it. Trust the folder if asked.
5. If VS Code offers to install the repo's recommended extensions, click **Install**. They format files the way Goldador expects.

### Part C: Add your member file (3 min)

1. Opening a folder closes VS Code's old terminals, so open a new one: **Terminal → New Terminal**. Check that you're in the right folder:

   ```
   pwd
   ```

   Expected: a path ending in `goldador`.

2. Create a **branch** for your change. A branch keeps your change separate from `main`. You'll read more about branches after this step.

   ```
   git switch -c add-myself
   ```

3. In VS Code's file list, right-click the **members** folder → **New File**.
4. Name the file **exactly your GitHub username**, followed by `.toml`. Match the capitalization on your GitHub profile. Example: `jordan-lee.toml`.
5. Paste this into the file and replace the values with yours:

   ```toml
   full-name = "Your Name"
   andrew-id = "yourandrewid"
   ```

   - Keep `full-name` on the first line and `andrew-id` on the second. Goldador checks the order.
   - Your Andrew ID is lowercase letters and numbers only, with no `@andrew.cmu.edu`.
   - Press **Enter** after the last line, so the file ends with an empty line.

6. Save the file.
7. Check that this is the **only** changed file. Goldador rejects PRs that change more than one member file:

   ```
   git status
   ```

   Expected: `On branch add-myself`, with only `members/your-username.toml` under "Untracked files".

### Part D: Commit, push, and open the PR (4 min)

1. Choose your file for the commit:

   ```
   git add members
   ```

2. Commit, replacing `Your Name`. This follows Goldador's commit title style:

   ```
   git commit -m "feat(member): add Your Name"
   ```

3. Push your branch to your fork. **origin** is the name Git uses for your fork on GitHub:

   ```
   git push -u origin add-myself
   ```

4. Open the pull request in your browser:
   1. Go to https://github.com/scottylabs-labrador/goldador. You should see a yellow banner, **add-myself had recent pushes**. Click **Compare & pull request**.
   2. At the top, check the arrow: **base repository: scottylabs-labrador/goldador**, **base: main** ← **head repository: your-username/goldador**, **compare: add-myself**. <!-- SCREENSHOT: GitHub "Open a pull request" page with base scottylabs-labrador/goldador main and head your-username/goldador add-myself -->
   3. Title: `feat(member): add Your Name`.
   4. Click **Create pull request**.

   No banner? Click **Pull requests → New pull request → compare across forks**, and choose the repositories and branches listed above.

### What happens next

These steps come from Goldador's [CONTRIBUTING.md](https://github.com/scottylabs-labrador/goldador/blob/main/.github/CONTRIBUTING.md). You don't have to do anything unless a reviewer asks.

- Reviewers are requested automatically.
- A reviewer approves the automatic checks to run. All checks must pass before merging.
- The reviewer merges approved PRs. You don't need to ping them unless there's no response after a few days.
- If something needs fixing, the reviewer may turn your PR into a **draft** and leave comments. Fix your file and save it. Then, in the `goldador` terminal, run these one at a time:

  ```
  git add members
  ```

  ```
  git commit -m "fix(member): update Your Name"
  ```

  ```
  git push
  ```

  Finally, click **Ready for review** on the PR.

**Next (required, 10 min):** read [Feature branch workflow](Feature-Branch-Workflow). You just used most of it. The practice exercise at the end is optional.

## ✅ Check that it worked

```
gh pr list --repo scottylabs-labrador/goldador --author "@me" --state all
```

Expected (your number, name, and time will differ):

```text
Showing 1 of 1 pull request in scottylabs-labrador/goldador that matches your search

ID    TITLE                           BRANCH      CREATED AT
#123  feat(member): add Jordan Lee    add-myself  about 1 minute ago
```

## If this didn't work

- **A check fails saying your Keycloak user isn't linked to GitHub or Slack.** Finish Part A. Make sure the GitHub account you linked is the same one you're using now.
- **`git push` says "Permission denied" to `scottylabs-labrador/goldador`.** You cloned the original instead of your fork. Inside the `goldador` folder, run this, then push again:

  ```
  gh repo fork --remote
  ```
- **A check fails about key order or a formatting problem.** `full-name` must come before `andrew-id`, both values need quotes, and the file must end with an empty line.

More fixes: [Troubleshooting → Step 8](Troubleshooting#step-8-goldador-pr)

---

[← Previous: Step 7](Bootcamp-0-Step-7-Push-to-GitHub) · [Back to checklist](Bootcamp-0) · [Next: Step 9 →](Bootcamp-0-Step-9-Submit-Form)
