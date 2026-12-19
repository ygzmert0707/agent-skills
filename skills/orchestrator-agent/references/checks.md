# Domain checks

## Software

### Planning or review only

Inspect permitted inputs. Keep findings conditional when the target revision is unclear. Do not set up a repository, create a worktree, modify files, commit or run commands that produce files during a read-only review. Skip implementation steps.

### Authorised implementation

If the user or project requires the separate subagent-driven-development workflow, follow its serial implementation rules when available. Do not dispatch a second team for the same plan. If a required workflow is missing, flag it. Otherwise use the following process without additional skills.

1. Capture the starting state. In Git, distinguish HEAD, staged, unstaged and untracked work. Without Git, record the relevant starting files. For existing edits, capture enough detail to distinguish prior work from new changes.
2. Assign explicit write scopes. Check nested directories, aliases, case-insensitive paths, generated files, lockfiles, schemas, shared types, the index, build directories, caches, databases and ports. Separate functions in one file still share a writer.
3. Parallelise changes only with disjoint writes and stable inputs. If a worker reads another's output, use a fixed revision or wait. Agree on shared contracts first. For example, accept the API schema before assigning client and server code to separate workers.
4. Serialise conflicting tasks only. When using isolated copies, identify the shared baseline, pending local edits and integration owner. Workers must not edit the shared ledger or index concurrently. Delegation alone never authorises commits, pushes, resets, stashes or cleanup.
5. Each author self-reviews and runs scoped checks. For a bug, reproduce the original failure when feasible, then show the same check passing. Explain when a test is unsuitable and provide alternative evidence. Avoid concurrent tests that mutate shared state.
6. After each group, compare reported paths with actual changes against the baseline, including added, removed, renamed, committed and uncommitted files. Preserve pre-existing user edits. Pause affected integration for unexplained changes, overlaps or out-of-scope writes. Establish ownership before resolving differences.
7. Give an independent reviewer the brief, full relevant diff and test evidence. Assign one integration owner for necessary repairs. Recheck affected changes before releasing dependents.
8. Assign one owner for aggregate validation. Run applicable builds, tests and main user scenarios once on the integrated revision. Check command targets before execution. Reuse valid evidence for identical inputs and environments. Repeat affected checks after changes. Review the combined diff for compatibility and cross-component failures. Distinguish demonstrated baseline failures from unknown causes.

## Research and data

Trace material claims to direct sources. Check dates, definitions, source independence, missing rows, duplicates, units and denominators. Independently reproduce critical calculations. Separate observation, inference and recommendation.

## Documents, design and interfaces

Preserve audience, voice, language and format. Open the final artefact and check overflow, readability, missing content and links. For interactive work check relevant viewport sizes, the main flow and failure states. Label any screen you could not inspect.
