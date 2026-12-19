# Orchestrator Agent

Version 2.1.0 adds host-specific delegation instructions to the v2 workflow. The coordinator identifies prerequisites, separates write scopes, schedules ready work and checks evidence before accepting results.

## Try it

> Use Orchestrator Agent. Review the API contract and client assumptions with at most two workers. Read only. Report incompatible fields and cite the source locations.

For an implementation task, agree on the shared API contract first. Client and server changes can then proceed concurrently if their files, inputs and test resources are independent. One owner checks the integrated revision. A worker's completion message alone cannot release dependent work.

## Runtime requirements

Use a session with native delegation enabled. The skill checks for Codex worker controls, the [Claude Code Agent tool](https://code.claude.com/docs/en/sub-agents) or [Antigravity subagents](https://antigravity.google/docs/subagents/). Some sessions restrict worker models or disable delegation. The coordinator must disclose those limits. Model preferences are local instructions and require no external routing service.

See the [workflow](SKILL.md) and [domain checks](references/checks.md) for review rules, conflict handling and recovery.

## Install this skill

```sh
npx skills add ygzmert0707/codex-skills -a codex claude-code antigravity --skill orchestrator-agent --copy -y
```

See the [installation guide](../../README.md) for single-host installation and invocation syntax.
