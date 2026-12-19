# Context Check

Decide when to move a conversation to a fresh chat. Run this check on demand in Codex, Claude Code or Google Antigravity. It does not monitor your account in the background.

## Example

> Use Context Check. I have 18% context left and a large migration review coming up.

With 82% used and a large review ahead, the default recommendation is a fresh chat with a checkpoint.

If the indicator is unavailable, the skill asks you for the displayed value. Thresholds are adjustable preferences. They do not predict the host's behaviour.

## Install this skill

```sh
npx skills add ygzmert0707/codex-skills -a codex claude-code antigravity --skill context-check --copy -y
```

In Codex use `$context-check`. In Claude Code or Antigravity use `/context-check`. You can also request the skill by name.

## What gets saved

A handoff can update existing project notes or create a private local checkpoint when permitted. For a chat-only result, say “Do not write files.” The resume prompt then contains the essential state. Review the [decision rules](SKILL.md), [handoff procedure](references/handoff.md) and [installation options](../../README.md).
