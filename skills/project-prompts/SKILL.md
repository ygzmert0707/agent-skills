---
name: project-prompts
description: Create project-specific kickoff and resume prompts as Markdown files from an idea, conversation or existing project. Use when asked to prepare reusable agent instructions. Exclude executing the project, resuming work directly, checking quotas and ordinary implementation requests.
---

# Project Prompts

Prepare instructions for another agent. Stop after delivering the prompts. Do not run the generated instructions, activate skills mentioned inside examples, launch an interview, start workers or publish anything.

## Establish scope

- Default to two Markdown files. If asked for only one, produce only that one. When revising an existing prompt, preserve valid details. Ask a short question only if the goal or a material constraint is genuinely missing.
- Use the latest instructions, relevant conversation and authorised project sources. Distinguish confirmed decisions, observed facts, suggestions and unanswered questions. Never carry sample identities, paths, permissions or technical choices into another project.
- Identify the working root, read-only references and output location. Check project instructions and any existing handoff conventions. Read START_HERE.md and STATE.md if present, then relevant task, decision and research records. Flag conflicting evidence. Leave project memory unchanged unless asked to update it.
- Track requirements, exact values, exceptions, deferred choices, acceptance checks and prohibitions. Use the latest approved decision. Leave non-blocking uncertainty as a question for the recipient.
- Write for the receiving host. Use only requested or verified skills and include a plain-language equivalent for optional tooling. In Codex use the dollar prefix for named skills. In Claude Code and Antigravity use slash invocation where supported. If the host is unknown, describe the action directly. Do not assume a model, subscription, installed tool or permission.

## Kickoff prompt

Start by telling the recipient to apply the instructions now, within their stated limits. Write in the user's language and address the receiving agent directly. Include only relevant sections.

1. Define the goal, audience, problem, success criteria and exclusions. Separate the current state from the intended result.
2. Specify working and reference locations, allowed writes, protected content and permission boundaries. Stop writes in the wrong workspace. Keep secrets and private records out of public repositories.
3. Identify who decides, how to communicate and which skills apply. When delegation is requested, define dependencies, safe parallelism, ownership, minimal context, cost controls and independent review. Avoid requiring workers for solo projects.
4. Order phases by prerequisites. Give each phase an output, verification method, transition condition and stopping point. Preserve explicit approval gates. Planning or review authority alone cannot authorise implementation.
5. For interviews, group only ready decisions into numbered rounds, make reasoned recommendations, wait for answers and record outcomes. Avoid repeating answered questions. Challenge risky assumptions with concrete examples. Specify when to verify changing facts, which sources to prefer and how to report uncertainty.
6. Retain relevant domain details. For example, a subscription product might need API costs, usage scenarios, payment flows, platform constraints, privacy and legal prerequisites. Do not impose this checklist on unrelated projects.
7. For multi-session work include the continuity rules below. End with a concrete first action and the first stopping point. If work has started, direct the recipient to existing state before doing anything twice.

## Continuity rules for the recipient

Reuse existing project records. If none exist and writing is permitted, use a private location. START_HERE.md holds stable rules and a file map. STATE.md describes the present situation. DECISIONS.md tracks reasons and approval status. TASKS.md holds dependencies and checks. Record research sources and dates as needed. For a small project one state file may suffice. When writes are prohibited, hand off in chat.

Update only affected sections after a meaningful decision, interview round, task, research finding, blocker or change of direction, and before a critical action or pause. Keep unfinished work open. Write state last and read it back. Link to primary records instead of duplicating them. Exclude sensitive data and raw transcripts.

When requested and available, use context-check for conversation capacity and usage-check for account allowance. A new chat does not replenish quota. Prefer a more recent verified handoff over a generic resume prompt. Never promise automatic monitoring or resumption.

## Resume prompt

Start with an instruction to verify state and continue. Make this prompt usable independently of the original conversation and kickoff file.

- **Active project** — record the last verified phase, task IDs, key decisions, unanswered questions and options, partial work, prior checks, current permissions and next action. Include the snapshot date or revision when known. New user instructions and newer verified records take precedence.
- **Future project** — point to the planned record location. Do not invent progress. If records are missing, inspect available sources and ask for missing state before proceeding.
- **No durable records** — embed a sufficient verified summary. Exclude credentials, private personal details and unrelated history. Never imply missing records exist.

List relevant records in reading order. Ask the recipient to reconcile files and running work, prevent duplicate actions, reuse valid checks and give a short status before the next permitted step. If a decision or approval is pending, ask and wait. Do not invoke this generator recursively.

## Deliver

Use a project-specific folder in the permitted output location. Default to `01-START.md` and `02-RESUME.md`. Preserve unrelated files. Do not publish, commit or install. If writing is unavailable, return separate copyable blocks.

Read the outputs back. Match every requirement to a prompt or accessible record. Resolve conflicting paths, missing boundaries, unsupported status claims and blank placeholders. Check that the resume prompt alone tells the recipient where to begin, what to protect and when to stop.

Return one link and one brief usage sentence per file. Add at most one short note for a material limitation or newer handoff. Do not repeat file contents in chat.
