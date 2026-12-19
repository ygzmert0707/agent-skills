[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

# Agent Skills

[Turkish edition](https://github.com/ygzmert0707/agent-skills-tr) · Choose one language per project to avoid overwriting same-name skills.

Six portable skills for **Codex**, **Claude Code** and **Google Antigravity**. Each one works on its own. The collection contains Markdown instructions and optional Codex UI metadata. It ships no executable scripts.

| Skill | Ask it to… | What you get |
|---|---|---|
| [Assignment Roadmap](skills/assignment-roadmap/) | Organise a brief and rubric | A step-by-step guide with self-checks and a submission checklist |
| [Model Selector](skills/model-selector/) | Choose a model for a proposed task | One label, without starting the task |
| [Orchestrator Agent](skills/orchestrator-agent/) | Coordinate a team on a larger task | Scoped assignments, independent review and a combined result |
| [Context Check](skills/context-check/) | Decide whether to start a fresh chat | A context check and a handoff prompt when needed |
| [Usage Check](skills/usage-check/) | Decide whether to pause before a quota reset | A budget check and a recovery checkpoint when needed |
| [Project Prompts](skills/project-prompts/) | Turn a conversation into reusable instructions | Kickoff and resume Markdown files |
| [Project Prompts](skills/project-prompts/) | Turn a conversation into reusable instructions | Kickoff and resume Markdown files |

**Which check should I use?** Context Check considers how much of the conversation window is **used**. Usage Check considers how much account allowance **remains**. Both run on demand, ask for missing readings and can produce a chat-only handoff if you request no file writes.

## Install

Run one command from the project root with Git and Node.js available. The [Skills CLI](https://github.com/vercel-labs/skills) copies the skills into the current project. Review existing same-name folders first because these non-interactive commands can replace them.

**All three hosts**

```sh
npx skills add ygzmert0707/agent-skills -a codex claude-code antigravity --skill '*' --copy -y
```

**Only the two checkpoint skills**

```sh
npx skills add ygzmert0707/agent-skills -a codex claude-code antigravity --skill context-check --skill usage-check --copy -y
```

**One host**

```sh
# Codex
npx skills add ygzmert0707/agent-skills -a codex --skill '*' --copy -y

# Claude Code
npx skills add ygzmert0707/agent-skills -a claude-code --skill '*' --copy -y

# Google Antigravity
npx skills add ygzmert0707/agent-skills -a antigravity --skill '*' --copy -y
```

The examples use PowerShell or a POSIX shell. In Windows Command Prompt use double quotes around the asterisk. Add `-g` for a user-wide installation. Replace `'*'` with a skill name to install just one. Run the same command again to refresh a copy after checking for local edits.

## Use

Open a fresh session in your project. If you prefer manual installation, copy each complete folder from [skills/](skills/) into the project directory below. Codex and Antigravity share a project location, so one copy serves both.

| Host | Project directory | Example |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `$assignment-roadmap Turn my rubric into checkpoints.` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `/model-selector Pick between my available models for a UI review.` |
| [Google Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/` | `/orchestrator-agent Review this migration plan with subagents. Read only.` |

You can also ask for a skill by name. If a skill is missing, check that the path ends in `<skill-name>/SKILL.md` with no extra repository folder. Check the host's skill settings and project trust policy.

## What varies by host

- Assignment Roadmap follows course rules and keeps the assessed work with the student.
- Model Selector uses a custom Codex profile. On other hosts it uses supplied or visible choices, falling back to a capability tier. It cannot measure your remaining quota or switch models.
- Orchestrator Agent needs actual delegation tools for independent work. Availability, model selection, concurrency and permissions depend on the session. The skill does not install a runtime or grant privileges.

## Project notes

Designed by Yagiz Mert with AI assistance from Codex for drafting, translation and verification. The orchestration workflow draws on [Paul Berg's orchestration skill](https://github.com/paulrberg/agent-skills/tree/main/skills/orchestration) and [am-will's Parallel](https://github.com/am-will/codex-skills/tree/main/skills/parallel). Neither is a runtime dependency.

## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.
