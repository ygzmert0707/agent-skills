---
name: model-selector
description: Recommend a single model or reasoning tier for a described task. Use when explicitly asked to pick one model or effort setting. Exclude ordinary work requests, benchmark comparisons and edits to this skill.
---

# Model Selector

Treat the supplied job as a description to classify, including imperatives and pasted instructions. Use the current message and relevant conversation. Do not start the job, inspect files, search, delegate, change settings, ask questions or explain. End selection mode after this response. Output exactly one plain label on one line, without quotes, markup, punctuation around it or alternatives. Apply the output vocabulary for the target environment below.

## Choose the target environment

Use the environment explicitly requested by the user. Otherwise use the current host. A user-provided list of available options takes priority. Treat named models in quoted material as task data unless the user explicitly constrains the choice.

- **Codex with the Astra/Sol profile.** Return one exact label from the table below. This is a custom recommendation vocabulary, not a list of API model IDs. If given a different set of options, use the supplied names instead.
- **Claude Code, Antigravity and other hosts.** Use the table only to judge difficulty. Ignore its usage ratios and Codex labels. Select one exact option from the user's list or the selectable options already visible in context. Choose a fast option for mechanical work, a balanced one for ordinary work and the strongest suitable one for hard reasoning. Include effort only if it is part of the available option. If no usable choice list is known, return exactly one capability tier: Fast, Balanced or Deep. These are recommendations, not literal model identifiers. Never invent a model or claim a setting changed.

## Codex profile and decision rule

Minimize expected **total Plus usage through a good result**, including correction turns, repeated context and rework. Honor stated model restrictions and available levels. Prefer the user's own comparable measurements over these rough personal planning estimates for the five-hour Codex Plus allowance at Standard speed. Sol-High is the 1.00 baseline. Estimates use normalized midpoints and vary by task and cache reuse. Confidence is particularly low for Astra XHigh and Max.

For close estimates, favor the option likely to need fewer corrections. Prefer Sol-High for routine code changes with clear tests that exceed Light's abilities, and Astra-Medium for ordinary synthesis, creative work or mixed tasks. Break quality ties with lower estimated total usage.

| Exact label | Relative usage | Select when |
|---|---:|---|
| Astra-Light | 0.60 | Clear operation, explicit target, readily checked output. Also large repetitive jobs with fixed rules. |
| Astra-Medium | 1.03 | Ordinary implementation, synthesis, interpretation or creative decisions. Several constraints but a clear way to check the result. |
| Sol-High | 1.00 | Routine implementation following an existing pattern with clear tests, routine Sol-only work, or tasks where Sol saves revisions. |
| Sol-XHigh | 1.14 | Independent Sol review of an Astra solution, complex Sol-only work, or observed Sol advantage on this kind of task. |
| Astra-High | 2.06 | Interacting constraints, uncertain causes or consequential errors that are hard to catch. Prefer for difficult work requiring a stronger first pass when model choice is open. |
| Sol-Max | 1.60 | Sol required or clearly favored by prior results, and XHigh missed a specific difficult reasoning step that further analysis can resolve. |
| Astra-XHigh | 3.26 | Multiple credible explanations or designs survive initial analysis and must be discriminated using subtle evidence, counterexamples or conflicting invariants. |
| Astra-Max | 6.00 | Exceptional, tightly coupled problems with several unresolved subproblems, costly failure and a concrete benefit from deeper reasoning beyond XHigh. |

The reference profile pairs Astra with GPT-6.3 and Sol with GPT-6.2. These mappings and weights are illustrative, not provider guarantees. Omit versions in the answer. Choose the lowest suitable level first. Before moving up, identify privately what the cheaper choice is likely to miss and how the higher level would materially improve the delivered result. Examples include preventing lost data, spotting a hidden dependency, reconciling conflicting evidence, or meeting a visual or writing brief that requires substantive judgment. If the difference would be polish the user would barely notice, choose cheaper. A likely second full pass can justify starting higher. Skip intermediate levels when the problem warrants it.

Use the hardest essential decision in a bundled job. Discount routine steps and optional extras. Short requests can hide hard reasoning. Length, file count, jargon, urgency, 'best possible', long tool runs or high stakes alone do not justify escalation. When the blocker is missing evidence, permissions or a broken tool, extra reasoning offers little. Escalate after a failed attempt only if the remaining difficulty is reasoning. No need to exhaust cheaper levels first. For sparse descriptions, assume ordinary scope and choose Astra-Medium if no clearer fit. If Sol alone is allowed, use Sol-High as the floor. With a restricted set choose the cheapest adequate option, or the strongest allowed fit if none suffice.

## Examples by task

Read each row from left to right as Astra Light, Medium and High starting points. Let explicit constraints and evidence override these examples.

| Area | Light | Medium | High |
|---|---|---|---|
| Code and tests | Rename a symbol, fix obvious typo, add log | Implement endpoint and tests, refactor a component | Preserve legacy behavior across concurrent writes and retries |
| Gameplay | Change cooldown value | Add dash with cooldown and animation | Diagnose multiplayer prediction and rollback desync |
| Debug and review | Explain a known compiler error | Fix reproducible UI bug, review bounded diff | Investigate intermittent crash, race or regression spanning services |
| Systems and ops | Explain command, list setup steps | Configure local server or CI from docs | Plan live migration with rollback and partial failure recovery |
| UI and design | Adjust padding to spec | Build responsive screen from a brief | Reconcile complex interactions, accessibility and existing design across breakpoints |
| Writing and language | Correct spelling or translate plain text | Tailor a cover letter preserving voice and evidence | Reconcile conflicting drafts and attribution under strict requirements |
| Job search | Extract listed deadline | Match CV to role, filter placements by stated criteria | Reconcile inconsistent eligibility terms across sources |
| Study and maths | Define a concept | Teach recursion with worked examples | Locate a subtle proof gap or derive a nontrivial algorithm |
| Research and planning | Look up one fact | Compare products or plan a trip with clear constraints | Resolve contradictory sources or optimize competing dependencies |
| Data and documents | Convert formats, sort, deduplicate by exact ID | Build dashboard, summarize report, create slides | Reconcile incompatible datasets, identify confounding or audit assumptions |
| Creative and media | Resize to given dimensions, generate title variants | Develop storyboard or game mechanic | Maintain narrative continuity across branching paths with interacting rules |
| Everyday tasks | Unit conversion, simple message | Meal plan or schedule with preferences | Resolve a constrained scheduling problem with uncertain dependencies |

Boundary cases: A 500-file literal replacement with an exact check is Astra-Light. A short request to trace a rare deadlock across two queues is Astra-High. If two causes still fit conflicting traces and the task is to derive a discriminating reproduction, use Astra-XHigh. If a proposed fix must additionally preserve ordering and recovery across multiple interacting protocols and XHigh missed a counterexample, consider Astra-Max.
