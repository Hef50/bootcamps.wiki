Bootcamp 0 is the setup you do alone, on your own laptop, before Bootcamp 1. It covers everything that would waste live time: accounts, installs, and a first small app built with an AI agent. At Bootcamp 1 we'll walk through it briefly, then run open office hours for anyone who's stuck.

| | |
|---|---|
| **Deadline** | Submit the form by {{FORM_DEADLINE}} |
| **Bootcamp 1** | {{BOOTCAMP1_WHEN_WHERE}} |
| **Time** | About 3–4 hours if this is all new to you, so plan 2–3 sittings and don't start the night before the deadline. About 1 hour if you've done this before. |
| **Slides** | {{SLIDES_URL}} |

Use the laptop you'll bring to Bootcamp 1 and team meetings.

## Checklist

Do the steps in order. Later steps depend on earlier ones.

| Step | What you'll do | Time |
|---|---|---|
| 0 | [Join Slack and TartanConnect](Bootcamp-0-Step-0-Slack-and-TartanConnect) | 10 min |
| 1 | [Create your GitHub account](Bootcamp-0-Step-1-GitHub-Account) | 20 min |
| 2 | [Install Git and log in to GitHub](Bootcamp-0-Step-2-Install-Git) | 25 min |
| 3 | [Install Node.js](Bootcamp-0-Step-3-Install-Nodejs) | 10 min |
| 4 | [Install VS Code and Cursor](Bootcamp-0-Step-4-Install-IDEs) | 25 min |
| 5 | [Set up an AI agent and student benefits](Bootcamp-0-Step-5-Student-AI-Benefits) | 15 min |
| 6 | [Build a todo app with an AI agent](Bootcamp-0-Step-6-Build-Todo-App) | 60 min |
| 7 | [Push your app to GitHub](Bootcamp-0-Step-7-Push-to-GitHub) | 15 min |
| 8 | [Open your Goldador pull request](Bootcamp-0-Step-8-Goldador-PR) | 30 min |
| 9 | [Submit the form](Bootcamp-0-Step-9-Submit-Form) | 10 min |

Also required: read the [Feature branch workflow](Feature-Branch-Workflow) page (10 min). Its practice exercise is optional.

Tip: you can apply for the GitHub Student Developer Pack ([Step 5, Part B](Bootcamp-0-Step-5-Student-AI-Benefits)) right after Step 1. Approval can take several days.

## Already set up? Fast path

<details>
<summary>Click to open the fast path</summary>

If you already use Git, Node, and an AI coding agent, run these checks. Skip any step whose check passes. Steps 6–9 are deliverables, so everyone does those.

**Step 0.** You're in ScottyLabs Slack, you can see {{HELP_CHANNEL}}, and you've joined Labrador on TartanConnect.

**Step 1.** Your GitHub account has your CMU email added and two-factor authentication turned on: https://github.com/settings/security

**Step 2.** Git is installed, has your name and email, and the GitHub CLI is logged in:

```
git --version
```

```
git config --global user.email
```

```
gh auth status
```

**Step 3.** Node is v20.19+ or v22.12+ (any current LTS works):

```
node -v
```

**Step 4.** VS Code and Cursor both open, and the `code` command works:

```
code --version
```

**Step 5.** An AI coding agent (Cursor Agent, Copilot in VS Code, Claude Code, Codex CLI, or Antigravity CLI) answers a prompt.

**Step 6.** Build the app with [the two prompts](Bootcamp-0-Step-6-Build-Todo-App). Don't skip the key-safety rules.

**Step 7.** Your todo repo is public, and your key file is ignored. Run these inside the todo app folder:

```
gh repo view --json url,visibility
```

```
git check-ignore -v .env.local
```

**Step 8.** Your Goldador pull request exists:

```
gh pr list --repo scottylabs-labrador/goldador --author "@me" --state all
```

**Step 9.** Submit the form: {{FORM_URL}}

</details>

## Stuck?

> **Ask for help early.** A 10-minute wait for an answer beats an hour of guessing.
>
> - Check [Troubleshooting](Troubleshooting) for your step.
> - Post in {{HELP_CHANNEL}} on Slack. Include your step number, your operating system, the exact error text, and a screenshot.
> - Come to optional [Bootcamp 0.5 office hours](Bootcamp-0.5-Office-Hours), one hour before Bootcamp 1: {{OH_WHEN_WHERE}}
