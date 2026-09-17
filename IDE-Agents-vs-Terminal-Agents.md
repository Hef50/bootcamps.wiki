AI coding agents come in two main styles. Both can read your project, edit files, and run commands. The difference is where you talk to them and how you see what they did.

- **In-editor agents** live in a side panel of your code editor. Examples: **Cursor Agent** in Cursor, **GitHub Copilot** (Agent mode) in VS Code.
- **Terminal agents** run as a program in your terminal. You type requests, and they edit files and run commands. Examples: **Claude Code**, **OpenAI Codex CLI**, **Google Antigravity CLI**.

Note: Google's **Gemini CLI** stopped serving free and Google AI Pro users on June 18, 2026. Google replaced it with Antigravity CLI ([announcement](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)).

## Tradeoffs

Checked September 16, 2026. Plans and prices change often.

| | In-editor agents (Cursor Agent, Copilot in VS Code) | Terminal agents (Claude Code, Codex CLI, Antigravity CLI) |
|---|---|---|
| **Seeing changes** | Easy. Edits show up in your open files, usually highlighted, with buttons to keep or undo each change. | Less visual. The agent describes changes in text. Review them with `git diff` (a line-by-line list of what changed) or by opening the files in your editor. |
| **Beginner friendliness** | Friendlier. You click buttons to approve commands and see everything in one window. | Harder at first. You need to be comfortable in a terminal and with Git to check and undo changes. |
| **Cost** | Cursor: free Hobby plan with limited Agent requests; Pro is $20/month. Copilot: Copilot Free for everyone; Copilot Student is free for verified students. | Claude Code: needs a paid Claude plan (Pro or higher) or API credits. Codex CLI: included with ChatGPT Plus; free-plan access TODO(verify). Antigravity CLI: free quota that refreshes weekly. |
| **When to use** | Learning, small focused changes, and whenever you want to watch every edit. **Use this for Bootcamp 0.** | Larger multi-step tasks, working across many files, and scripting repeated work, once you're comfortable reviewing diffs. |

## Our recommendation

- **New to coding:** use an in-editor agent. Start with Cursor Agent, and switch to Copilot in VS Code if you hit Cursor's free limit.
- **Already paying for Claude or ChatGPT:** try its terminal agent. Run it in the terminal inside VS Code or Cursor, so you can watch the files change in the editor at the same time.
- **Whatever you use:** read commands before approving them, check `git status` before committing, and never paste API keys into an agent chat.

## Official setup links

- Cursor: https://cursor.com/download
- GitHub Copilot in VS Code: https://code.visualstudio.com/docs/setup/copilot
- Claude Code: https://code.claude.com/docs/en/setup
- OpenAI Codex CLI: https://github.com/openai/codex
- Google Antigravity CLI: https://antigravity.google/docs/cli/install/

To make any agent behave consistently on a team repo, see [AGENTS.md and SKILL.md](AGENTS-md-and-SKILL-md). For costs and access for each tool, see [AI tools and API access](AI-Tools-and-API-Access).

---

[Back to Bootcamp 0 checklist](Bootcamp-0) · [Step 5: Student AI benefits](Bootcamp-0-Step-5-Student-AI-Benefits)
