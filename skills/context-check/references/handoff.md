# Checkpoint and handoff

## Choose a safe destination

Confirm the active project, current instructions and write permissions. Reuse the project's existing handoff system. Read START_HERE.md and STATE.md if present, then only the relevant tasks, decisions and research. Keep projects separate. Ask one focused question if the target is ambiguous.

Update only project memory within existing permissions. When no convention exists, prefer a private workspace outside the published tree. Use `.project-memory/STATE.md` in a private, writable project area. For a local Git checkout without a separate private workspace, resolve `git rev-parse --git-path project-memory/STATE.md` from the verified worktree and use that local path only if permitted. Do not modify Git's own files. Explain that the checkpoint stays with this local checkout.

Never add new private notes to a shared or published directory. For read-only sessions, chats without a project, or an unsafe destination, put the recovery summary directly in the resume prompt.

## Capture state

1. Pause new work and delegation. Check relevant workers and processes. Request a safe stopping point where possible. Record anything still running, how to check it and what must not be repeated. Leave unrelated work alone. Do not interrupt or start irreversible operations without authorisation.
2. Reconcile visible conversation, current instructions, actual files, Git state where applicable and existing verification evidence. Do not guess missing history. Preserve user edits. Skip application changes, installs, commits, pushes, publishing and extensive tests.
3. Update only changed portions of existing task and decision records. Distinguish approved decisions from proposals. Keep rationale, research sources and dates. Avoid duplicate records. Exclude raw transcripts, credentials, cookies, secrets and sensitive personal data.
4. Update the state summary last. Include the goal, current phase, last verified result, unfinished work, relevant files, checks run and missing, blockers, latest instructions, permission boundaries and one concrete next action. Preserve open question numbers, wording and recommendations. Keep answered questions closed. Include the date and revision if known. Make the first checkpoint understandable without chat history.
5. Read back the changed sections. Verify references, task IDs, decisions and pending work. Correct discrepancies. If writing fails, say so and include the necessary missing details in the resume prompt. Under imminent interruption, save a short recovery summary first and verify as time permits. Identify anything unverified.

## Give the user one prompt

State the decision and checkpoint outcome briefly. Then provide one copyable code block in the user's language, filled with actual values. Include:

- Project name, working location, objective and current phase.
- Actual checkpoint paths in reading order. Supply a self-contained summary when files are absent or inaccessible on the destination device.
- Relevant project skills, recent decisions, authorisation boundaries, open questions and the next action. Do not invoke the check skill again.
- Instructions to verify actual state and unfinished operations, avoid assuming old workers still exist, skip completed work, prioritise new instructions and continue only within scope. If a decision is pending, ask the relevant question and wait.

Stop there. Do not claim to open a chat, monitor a reset or resume automatically.
