Two kinds of files that tell AI coding agents how to work in a repository. You don't need to write either one for Bootcamp 0, but you'll see both in Labrador team repos.

## AGENTS.md

**What it is:** a Markdown file, usually at the top level of a repository, with instructions for AI coding agents. Think of it as a README written for agents instead of people. It's an open format described at https://agents.md/

**What goes in it:** anything an agent should know before changing code, such as:

- How to install, run, and test the project.
- Code style and naming rules.
- Where things live, and which example to copy.
- What not to do (for example, "never commit `.env` files").

**Why it matters on a team:** without it, every teammate's agent guesses. One writes code in one style, another in a different style, and reviews fill up with "please match the rest of the code" comments. With an `AGENTS.md`, every agent starts from the same instructions, so its changes are more consistent and easier to review. The file lives in the repo, so the team changes it through pull requests like any other code.

**Example:** ScottyStack, the ScottyLabs full-stack template, has one: https://github.com/scottylabs-labrador/ScottyStack/blob/main/AGENTS.md

It's short on purpose. It points agents to ScottyStack's style guides, and to a demo branch that shows how to structure a project. A short file that links to real documentation is easier to keep up to date than a long one.

## SKILL.md

**What it is:** a **skill** is a folder of instructions for one specific kind of task, like reviewing code or fixing a bug. The main file is `SKILL.md`. It starts with a `name` and a `description`, followed by step-by-step instructions. It's an open format described at https://agentskills.io/

**How agents use it:** an agent first reads only each skill's name and description. When your request matches a description, the agent loads that skill's full instructions and follows them. This keeps agents focused, because detailed instructions only load when they're needed.

**Why it matters on a team:** a skill turns "how our team does X" into something every agent follows the same way. For example, "how we review a PR" produces the same kind of review no matter who asks.

**Examples in ScottyStack:**

- All skills: https://github.com/scottylabs-labrador/ScottyStack/tree/main/.agents/skills
- A code-review skill: https://github.com/scottylabs-labrador/ScottyStack/blob/main/.agents/skills/code-review/SKILL.md
- `skills-lock.json` records where each skill came from. Many of ScottyStack's skills are copied from a public skills collection: https://github.com/scottylabs-labrador/ScottyStack/blob/main/skills-lock.json

## AGENTS.md vs. SKILL.md

| | AGENTS.md | SKILL.md |
|---|---|---|
| Scope | The whole repository | One kind of task |
| When the agent reads it | At the start of work in the repo | Only when a request matches the skill's description |
| Typical content | Setup, style rules, project structure | A step-by-step procedure |
| Where it lives | Top level of the repo | Its own folder, like `.agents/skills/<skill-name>/SKILL.md` |

Which agents read these files automatically, and from which folders, varies by tool and changes often. Check your agent's documentation. TODO(verify): add a short list of which agents (Cursor, Copilot, Claude Code, Codex, Antigravity) read `AGENTS.md` and `.agents/skills` automatically.

## Try it (optional)

In your todo app, ask your agent:

```text
Write a short AGENTS.md for this project: how to install and run it, where the main code lives, and a rule that API keys only go in .env.local.
```

Read what it writes, fix anything wrong, and commit it on a branch (see [Feature branch workflow](Feature-Branch-Workflow)). Before committing, run `git status` and make sure no file starting with `.env` is listed.

---

[Back to Bootcamp 0 checklist](Bootcamp-0) · Related: [IDE agents vs. terminal agents](IDE-Agents-vs-Terminal-Agents)
