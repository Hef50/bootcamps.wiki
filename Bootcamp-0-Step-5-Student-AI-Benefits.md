**Goal:** Get at least one AI coding agent working today, and apply for free student upgrades that take days to approve.

**Time:** 15 minutes of your time (approvals happen in the background) · **You need:** Steps 1 and 4 done

An **AI coding agent** is an AI assistant that can read your project, edit files, and run commands when you ask it to in plain English. You'll use one in Step 6.

## What's available right now

Offers change often. This was checked on **September 16, 2026**. If something below is out of date, tell us in {{HELP_CHANNEL}}.

| Offer | Status for CMU students | Cost |
|---|---|---|
| **Cursor Hobby plan** | Available to anyone. Includes limited Agent requests. | Free, no credit card |
| **Cursor student discount** | **Ended for new sign-ups on June 25, 2026.** There's no SheerID verification anymore. ([Cursor help page](https://cursor.com/help/account-and-billing/student-discount)) | n/a |
| **GitHub Copilot Free** (in VS Code) | Available to anyone with a GitHub account, as soon as you sign in. Monthly allowance of suggestions and AI credits. | Free |
| **GitHub Student Developer Pack + Copilot Student** | Apply with proof you're a student. Approval takes days. Copilot Student is a free Copilot plan for verified students. | Free |
| **Google AI Pro for students** | 1 year free for eligible U.S. college students **18+**. Redeem by **December 31, 2026**. | Free for 12 months, then **$19.99/month unless you cancel**. Needs a payment method. |

In Step 6 you'll also get a Gemini **API key**: a secret code that lets your own app use Google's AI. It's separate from everything above and needs no student verification.

## Do this

### Part A (required): get one agent working now

Pick **one**. You installed both editors, so if you hit a free limit in one, switch to the other.

**Option 1, recommended: Cursor Agent (free Hobby plan)**

1. Open Cursor and make sure you're logged in (Step 4).
2. Open your `scottylabs` folder: **File → Open Folder…**
3. Press **Ctrl+I** (Mac: **Cmd+I**) to open the agent panel.
4. Type this and press Enter:

   ```text
   Reply with one sentence confirming you can see the files in this folder.
   ```

**Option 2: GitHub Copilot in VS Code (Copilot Free)**

1. Open VS Code and open your `scottylabs` folder.
2. Open the Chat view: press **Ctrl+Alt+I** (Mac: **Ctrl+Cmd+I**), or click the chat icon at the top of the window. TODO(verify): confirm the current Chat view shortcut and icon location in VS Code.
3. Click **Sign in** and choose **Continue with GitHub**. Authorize in the browser. If you don't have a Copilot plan, this signs you up for Copilot Free.
4. In the chat box, set the mode dropdown to **Agent**, then send the same test message as Option 1.

Official guide: https://code.visualstudio.com/docs/setup/copilot

**Option 3: a terminal agent you already pay for**

If you already have Claude Pro/Max or ChatGPT Plus, you can use Claude Code or Codex CLI instead. See [IDE agents vs. terminal agents](IDE-Agents-vs-Terminal-Agents) before choosing. Beginners should pick Option 1 or 2.

**Only have a chat website (like the Gemini app, ChatGPT, or Claude.ai)?** That still works for Step 6. There's a chat-only section on that page.

### Part B (recommended): apply for the GitHub Student Developer Pack

Approval can take several days, so apply now even if you don't need it yet.

1. Make sure your CMU email is added and verified, and 2FA is on (Step 1).
2. Use your **legal name**, the one on your student ID. GitHub's student FAQ says the name in your GitHub billing information should match your proof document. TODO(verify): link the current GitHub page where students set their billing name.
3. Go to https://github.com/settings/education/benefits and click **Start an application**.
4. Choose **Student**, select your CMU email and Carnegie Mellon University, and follow the prompts.
5. Upload proof dated for this semester: a photo of your CMU ID with a current date, your class schedule, or an enrollment letter.
6. Click **Submit application**.

After approval, Copilot Student can take a few more days to turn on. **If you only see paid Copilot options, don't buy anything.** Wait, or use Copilot Free in the meantime.

Official guide: https://docs.github.com/en/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student

### Part C (optional): Google AI Pro for students

This gives you higher limits in the Gemini app (a chat website). It isn't needed for Bootcamp 0. Read these first:

- You must be **18 or older** and a U.S. college student.
- Use a **personal Google account**, not your CMU account. You'll verify with your school email through SheerID.
- It asks for a **payment method**. After 12 months it charges **$19.99/month** unless you cancel. If you sign up, put a reminder in your calendar now.

Sign up at https://gemini.google/students/

## Which agent should I use?

- **For Bootcamp 0:** an in-editor agent. Cursor Agent or Copilot in VS Code shows you every change it makes, which is easier to follow when you're new.
- **Later:** many experienced developers also use terminal agents. See [IDE agents vs. terminal agents](IDE-Agents-vs-Terminal-Agents).
- For a full list of tools and costs, see [AI tools and API access](AI-Tools-and-API-Access).

## ✅ Check that it worked

Your agent replies to the test message. For example:

```text
I can see this folder. It's currently empty.
```

For Part B, check https://github.com/settings/education/benefits. Your application shows as submitted (pending) or approved.

## If this didn't work

- **Cursor says you've reached your free limit.** Switch to Option 2 (Copilot in VS Code) for now.
- **VS Code only offers paid Copilot plans.** Close the dialog and sign in again from the Chat view. Signing in without a plan should enroll you in Copilot Free.
- **Your GitHub student application was rejected.** Read the reason on the benefits page. Usually the proof wasn't dated, or the name didn't match. Fix it and apply again.

More fixes: [Troubleshooting → Step 5](Troubleshooting#step-5-student-ai-benefits)

---

[← Previous: Step 4](Bootcamp-0-Step-4-Install-IDEs) · [Back to checklist](Bootcamp-0) · [Next: Step 6 →](Bootcamp-0-Step-6-Build-Todo-App)
