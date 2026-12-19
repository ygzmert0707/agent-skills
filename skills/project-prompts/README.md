# Project Prompts

Turn a conversation or project brief into two reusable instructions. Send `01-START.md` to the first session. Give `02-RESUME.md` to the next session unless a newer verified checkpoint is available.

## Try it

> Use Project Prompts. We are planning a library booking tool. Keep the old prototype read-only. Prepare the startup and resume files for Claude Code. Ask for approval before implementation.

The skill writes prompts without starting the project. If file writes are disabled it returns copyable text. You can ask for the resume file alone.

## Install

```sh
npx skills add ygzmert0707/agent-skills -a codex claude-code antigravity --skill project-prompts --copy -y
```

Use `$project-prompts` in Codex or `/project-prompts` in Claude Code and Antigravity. See [all installation options](../../README.md).
