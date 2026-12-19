# Usage Check

Decide when to pause based on remaining usage. Run this check on demand in Codex, Claude Code or Google Antigravity. It does not monitor your account in the background.

## Example

> Use Usage Check. My short-term allowance has 40% left and my weekly allowance has 12% left.

With 12% left in the tighter window, the default recommendation is to save progress and pause. A fresh chat alone cannot restore the allowance.

If the indicator is unavailable, the skill asks you for the displayed value. Thresholds are adjustable preferences. They do not predict the host's behaviour.

## Install this skill

```sh
npx skills add ygzmert0707/agent-skills -a codex claude-code antigravity --skill usage-check --copy -y
```

In Codex use `$usage-check`. In Claude Code or Antigravity use `/usage-check`. You can also request the skill by name.

## What gets saved

A handoff can update existing project notes or create a private local checkpoint when permitted. For a chat-only result, say “Do not write files.” The resume prompt then contains the essential state. Review the [decision rules](SKILL.md), [handoff procedure](references/handoff.md) and [installation options](../../README.md).
