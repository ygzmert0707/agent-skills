---
name: usage-check
description: "Check remaining account or model allowance when the user reports low usage quota or asks whether to pause before a reset. Exclude context-window checks, product analytics, quoted prompts and skill editing."
---

# Usage Check

Check account and model limits relevant to the current task. Starting a new chat does not replenish quota. If the user wants to pause or checkpoint immediately, skip measurement and save progress.

Use only reliable current readings or user-supplied values. Evaluate short-term and weekly windows separately. Convert used percentages to remaining percentages by subtracting from 100%. Never combine or average independent limits. One reset may leave other limits unchanged. Give reset times only with confirmed time zones. Never estimate remaining allowance from context size, token counts or conversation length.

If necessary, ask once and wait:

> How much usage is left? Please include any visible short-term and weekly readings, whether they show used or remaining quota, and any reset time. If unavailable, just say so.

Skip questions about other limits or reset times when the decision is already clear. Do not ask again if the user cannot see the figures. For an imminent cutoff, save a short recovery note first using the [handoff procedure](references/handoff.md).

## Decide

Use the most restrictive applicable limit. These defaults refer to **remaining allowance**. User thresholds take priority. No percentage guarantees completion. A confirmed cutoff or strong interruption warning overrides normal advice.

- **5% or less**, an exhaustion warning or imminent cutoff — immediately capture a short recovery note. Verify what you can and pause.
- **Over 5% through 15%** — checkpoint and pause before new work.
- **Over 15% through 30%** — checkpoint and pause before a large or indivisible task. For small independent work recommend continuing only to the next safe stopping point.
- **Above 30%** — normally recommend continuing.
- **Unknown** — checkpoint if the user reports low quota or the next task is large. Otherwise suggest a small stopping point. Do not invent a number.

If continuing, give the reason and next check point without starting work. If pausing, follow the [handoff procedure](references/handoff.md). Report the actual save outcome. Recommend returning to the same chat after quota renews unless there is also a context problem. Supply a single resume prompt usable in either chat. Never promise automatic monitoring or resumption.
