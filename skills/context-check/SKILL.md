---
name: context-check
description: "Check conversation context when asked whether to start a fresh chat or hand off a long session. Exclude account quotas, general context questions, quoted prompts and skill editing."
---

# Context Check

Check the active conversation only. If the user already wants a handoff, skip measurement and proceed to the checkpoint.

Use a reliable current indicator or a value supplied by the user. Convert remaining context to used context by subtracting it from 100%. Never infer context from account quota, time, message count or an old reading. If the direction is ambiguous or the value unavailable, ask once and wait:

> What does your context indicator show? For example, 82% used or 18% remaining. If you cannot see it, say so.

If the user already said the value is unavailable, proceed without a number. If interruption is imminent, use the [handoff procedure](references/handoff.md) to save a short recovery note before asking, where permitted.

## Decide

Use user-specified thresholds first. These defaults refer to **context used**, not automatic compaction limits.

- **85% or more** — hand off to a new chat.
- **70% to under 85%** — hand off before a long analysis, broad review, multi-agent implementation or large new phase. Stay for short work.
- **Below 70%** — normally stay. Repeated loss of decisions or length errors that impede progress justify a handoff at any reading. One successful compaction alone does not.
- **Unknown** — compare the task and recent decisions with current records. Stay if the state is coherent and the next step is small. Hand off for a major phase or inconsistent history.

If staying, lead with “Continue in this chat”, give the reason and next check point, then stop. For a handoff, follow the [handoff procedure](references/handoff.md). Recommend a fresh chat in the same project where applicable, with one ready-to-paste prompt. Do not start project work or promise continuous monitoring.
