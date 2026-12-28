# Agent Workflow

How agents work in this repo. This is the harness — the patterns that make
agent-led development reliable.

## Operating model

**Mode 2 default**: agents implement, user reviews.

Agents may commit, push task branches, and open PRs for authorized work without
separate sign-off after the required checks and review pass. Agents never merge
or approve PRs, enable auto-merge, or push to `main`. Christian merges.

This inverts MoneyFlow's "user writes, AI mentors" model. Same code-quality bar,
but the human is reviewer rather than author.

## The subagents

Two named subagents live in `.claude/agents/`:

### `implementer`

**When to invoke**: when a slice is "next up" with a complete Plan block and
the user wants to ship it.

**What it does**:

1. Reads the active slice from `docs/roadmap/README.md`
2. Reads the slice's Plan block (Scope in/out, design decisions, tasks)
3. Implements the scope on a `feat/` branch
4. Writes tests
5. Runs lint + typecheck + tests
6. Performs slice-lifecycle cleanup (marks tasks, copies Plan → PR desc, deletes Plan block)
7. Commits and reports back

**Invocation example**:

> "Run the implementer on slice 3.1."

### `reviewer`

**When to invoke**:

- After `implementer` finishes a slice, before opening the PR
- Before merging any PR (even hand-coded ones)
- Spot-check on suspicious changes

**What it does**:

1. Reads the slice's intended scope
2. Reads the verified diff (`git diff origin/main...HEAD`) and any relevant
   staged, unstaged or untracked task files; distinguishes unrelated edits
3. Re-reads affected files in full (not just the diff)
4. Cross-references against conventions
5. Produces a structured report: Critical / Important (Warning) / Nits
6. Returns Clean or Changes required with reasons for its assigned perspective

**The reviewer is adversarial.** It looks for bugs, convention violations,
security issues, silent failures, scope creep, and test gaps. It does NOT
edit code — only reports.

**Invocation example**:

> "Run the reviewer on the current branch before I open the PR."

## When to use built-in subagents

In addition to the project-defined subagents, Claude Code ships several useful
built-ins. Use these too:

| Built-in          | Use when                                                                             |
| ----------------- | ------------------------------------------------------------------------------------ |
| `Explore`         | Need to map an unfamiliar area of the codebase before implementing. Read-only, fast. |
| `Plan`            | Need an architecture-level plan before implementing a multi-file change.             |
| `general-purpose` | Open-ended research that doesn't fit a more specific agent.                          |

The two project subagents (`implementer`, `reviewer`) wrap _slice-level_
workflow. The built-ins wrap _task-level_ exploration and planning.

## Slice handoff format

When the user (or main thread) hands a slice to the `implementer`, the handoff
includes:

1. **The slice ID** (e.g., "3.1")
2. **A pointer to the phase file** containing the Plan block
3. **Any clarifications** that came from design discussion but didn't make it into the Plan block

The implementer reads the rest from the repo.

## Review handoff format

When handing to the `reviewer`:

1. **The branch name** or PR URL, current base and head commit, and worktree path
2. **The slice ID** or approved scope and acceptance criteria
3. **Risk level and assigned perspective**, QA scenario matrix and relevant
   contracts or designs

Use fresh reviewer contexts that receive the same scope and change boundary.
Do not pass prior review verdicts or the implementer's conclusions as evidence.

The reviewer returns a structured report (see its definition for format).

### Review depth by impact

Classify during planning and confirm against the final diff. Risk follows the
worst credible consequence of a defect, not the number of changed lines. When
uncertain, use the higher level. Explain the choice in the PR.

| Risk     | Examples                                                                                                                                                                             | Minimum independent review                                                                                                                                                                    |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Routine  | Copy, styling, isolated behavior using an existing contract; non-executable docs                                                                                                     | One reviewer checking code/scope and QA                                                                                                                                                       |
| Elevated | Multi-layer feature, new UI workflow, public API change, shared abstraction, harness or CI change without a security boundary                                                        | Code reviewer plus a separate reviewer for the applicable specialist perspective(s)                                                                                                           |
| Critical | Authentication or authorization, session/token lifecycle, sensitive data, financial calculation or ownership, destructive/persistent data migration, deployment or security boundary | Separate reviewers for code, QA, and each applicable specialist perspective, including security for security-sensitive changes and architecture/operations for migrations or protocol changes |

A narrow auth fix is critical. A large mechanical copy update may be routine.
A change that widens access to user data or changes financial records is never
routine. Multiple risk triggers accumulate; record why a specialist is not needed
when the risk suggests one. No specialist review can replace the general code
review or QA pass.

Select perspectives based on what could break:

| Perspective        | What to inspect                                                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Code / correctness | Implementation, error handling, contracts, conventions, regression risk                                                                                            |
| QA                 | Independently derive missing scenarios from acceptance criteria and changed behavior; challenge test assertions, fixtures, boundaries, negative and recovery paths |
| Security / privacy | Trust boundaries, user identity and resource ownership, input validation, token/session/replay handling, secrets, logs and leakage                                 |
| Architecture       | Boundaries, dependencies, compatibility, transaction and concurrency behavior, migrations and shared contracts                                                     |
| Product / UX       | Acceptance criteria, end-to-end tasks, labels and states, accessibility, responsiveness and localization; identify decisions that need the owner                   |
| Operations / data  | Migration preservation, configuration, rollback, observability, deploy ordering and smoke checks                                                                   |

Use the `reviewer` agent in separate contexts for required perspectives; named
specialists are not required. At elevated risk, include product/UX when user
journeys change and architecture when contracts or layering change. At critical
risk, schedule every relevant specialist as a separate reviewer, including a
separate QA reviewer. For example, an OAuth provider change needs all six
perspectives: code, QA, security, architecture, product/UX and operations/data.
A reviewer must be independent of the implementer.

The coordinator owns the combined verdict. Independent perspectives may overlap
and may disagree; consolidate duplicate findings, resolve disagreements from
evidence, and keep every unresolved Critical or Important (Warning) open. This
is read-only review fan-out, not parallel implementation. Run checks that share
mutable resources serially (or with isolated databases, ports and worktrees).

### The review loop is mandatory before a PR

1. Plan and implement using the [QA matrix](./testing.md#qa-scenario-matrix).
   Reclassify if the actual diff changes risk.
2. Run required independent reviewers with their assigned perspectives on the
   exact diff. The general code reviewer still applies all standard lenses.
   Complete the real-browser check for any FE change.
3. Fix **every Critical and Important (Warning)**. Update tests and evidence.
4. Re-run affected checks and re-review fixes plus any affected perspective.
   Repeat until all required perspectives are clean on the final change
   boundary. Escalate unresolved decisions or blocked verification to Christian.
5. Run the full required checks in [testing.md](./testing.md#before-opening-a-pr)
   and `pnpm test:coverage` for code changes. Keep existing coverage targets
   (100% logic core, 90% components where measured reliably) and the advisory
   reporting policy in ADR-0011; no mocked DB tests to increase the number.
6. Record risk, review results, QA outcomes, screenshots and deployment gates
   in the PR body. Only after required pre-PR gates pass and the combined review
   is clean may the coordinator open the PR. Follow [AGENTS.md](../../AGENTS.md)
   again before calling it merge-ready, including live PR and current main checks.

A failed or unrun required gate is unresolved. Report its blocker and next action;
never record it as a pass or call the PR merge-ready. The review verdict is an
internal recommendation; agents never approve or merge a GitHub PR.

#### FE real-browser check — mechanics

- **The agent owns the dev-server lifecycle.** Start/restart `pnpm dev` yourself before any browser check — don't depend on a server the user left running. Tailwind v4 doesn't reliably recompile the theme layer on `globals.css`/`@theme` edits, and a long-running server can outlive a `main` merge → it serves **stale CSS** and you'll chase phantom bugs (see [`../lessons.md`](../lessons.md), 2026-06-24). When live styles contradict correct source, suspect a stale build first (`getComputedStyle(:root)` showing an `(unset)` token is the tell).
- **Use the dev machine's real screen size, not a generic 1920×1080.** An oversized viewport clamps/scales the headed browser window and misleads the check. Detect the actual logical resolution (macOS: `osascript -e 'tell application "Finder" to get bounds of window of desktop'`) and test desktop at that width; mobile ≈ 390×844.

## When NOT to use a subagent

- **Trivial implementation** (one-file edits, doc tweaks). The main thread may implement routine work; an independent reviewer still checks it before the PR.
- **Open-ended exploration** ("how should we structure X?"). Use main thread with `Plan` or just talk it through.
- **Already in flight** in main thread. Don't fork mid-task.

## Fanning out: when several agents on one job pays

Parallel **slices** need separate worktrees (below). Fanning several agents at
one job inside a **single** branch is different, and it pays only when the work
partitions cleanly. The test is what the unit of work is.

**Fan out when the unit is a file and the files do not interact.** A comment
cleanup, a rename across call sites, adding a field to many fixtures, applying a
per-file worklist. Agents edit disjoint files, never touch the git index, and
nothing they do depends on another's result.

**Do not split a single judgement among editing agents.** One coordinator owns
design decisions, debugging and repair scope. Independent read-only review
perspectives under the risk policy above are an intentional exception; the
coordinator reconciles their findings.

**The rules that make it safe**

1. **Partition by file, never by block.** Two agents in one worktree editing
   different files is fine: they hold no shared state. Two editing the same file
   clobber each other, because neither sees the other's write.
2. **Gates run once, at the end, alone.** Integration tests share one Postgres
   database and truncate between tests, so two suites at once corrupt each other
   and report failures that are not real. One agent — or the orchestrator — runs
   `test`, `test:integration`, `typecheck` and `lint` after every worker lands.
3. **Decide first, apply in parallel.** Have one reviewer produce the verdicts
   **with the exact replacement text**, then let the workers paste. Judgement
   made once, applied N ways, cannot drift.
4. **A half-applied fan-out is worse than none** — the next reader cannot tell
   which files were done. Track what each worker owned, and confirm each landed.

**The cost is tokens, not correctness.** Each worker reads its own slice of
context, so you pay the setup N times. Below roughly 50 files it is rarely worth
it; the two-PR comment cleanup (464 and 111 blocks) ran fine as one agent each,
while CHORE-17's 108 files is the case that wants four.

## Filesystem isolation: single-slice vs parallel-slice flows

How a subagent's filesystem changes reach the repo depends on **how the orchestrator invokes it**, not on what the subagent does. The orchestrator (main thread, you, or whatever is launching the subagent) picks the isolation mode; the subagent always creates its own feature branch as step 1 regardless.

### Single-slice flow (default)

When **only one slice is in flight**, no worktree is needed:

1. Orchestrator invokes `implementer` **without** an isolation flag.
2. Subagent creates a feature branch off `main` in the current working directory: `git checkout -b feat/N.M-name`.
3. Subagent edits files in-place; changes are visible to the user in the canonical repo path.
4. Subagent commits on the feature branch; reports back.
5. Agent pushes the task branch and opens the PR after the required checks and review pass.

This is the default for sequential slices (Foundation and Integration types in `parallel-slicing.md`).

**Known caveat**: in some Claude Code runtimes, a subagent invoked without explicit isolation may run in an ephemeral working copy whose changes don't persist back to the parent. If you invoke an `implementer` and it reports success but `git status` / `git branch` on the parent shows nothing landed, that's the symptom. Two remediations:

- Re-invoke with `isolation: "worktree"` (see parallel-slice flow below) so a real on-disk worktree captures the work.
- Implement in main thread instead. Slower for the orchestrator but always persists.

Surface either remediation immediately; don't keep re-invoking blind.

### Parallel-slice flow (trigger: a second slice is invoked while a first is in flight)

The moment the user (or main thread) starts a **second slice while the first hasn't merged**, both slices need worktrees. Two subagents working in the same directory will collide on files, lockfiles, `node_modules/`, dev-server ports, and `.next/` build artifacts.

The trigger is concrete: **second slice invocation = move to worktrees for both**. Not a heuristic, a mechanical rule.

1. Orchestrator invokes each `implementer` with `isolation: "worktree"`.
2. Each subagent gets its own on-disk worktree (sibling directory; same `.git`, different branch).
3. Each subagent creates `feat/N.M-name` inside its worktree; works there; commits.
4. User inspects each worktree by `cd`-ing into it.
5. After PR merges, the worktree is removed (`git worktree remove <path>`).

Concrete worktree commands and path conventions live in [`parallel-slicing.md`](./parallel-slicing.md#worktree-mechanics).

### Decision table

| Situation                                                | Isolation                              | Where work lives           |
| -------------------------------------------------------- | -------------------------------------- | -------------------------- |
| One slice in flight; sequential                          | None (default)                         | Canonical repo path        |
| One slice in flight; previous subagent failed to persist | `isolation: "worktree"` OR main thread | Worktree path OR repo path |
| Two slices in flight (parallel fan-out)                  | `isolation: "worktree"` for both       | Two sibling worktree paths |
| Trivial one-file edit                                    | None — main thread, no subagent        | Repo path                  |

### What the subagent assumes

Subagents do not pick their isolation mode. They assume:

- They are already in the working directory their work should land in.
- Their **first action** is `git checkout -b feat/N.M-name` (per `implementer.md` step 1).
- They never `git worktree add` themselves — that's the orchestrator's job, done before invocation.

## Orchestrator owns the roadmap index

Worker slice PRs update **only their own slice** (its status, tasks, Plan block,
its ADR/lesson). The shared `docs/roadmap/README.md` "Currently active" pointer
and the staging of next slices' Plan blocks are the **orchestrator's** job, done
serially: at spawn, mark the in-flight _set_ active and stage their Plan blocks;
after merges, reconcile the pointer to the next set. One serial writer for shared
state = no drift or merge-conflict between concurrent slices. The goal is a
**cold-resumable** `main` after every merge — full rules in
[`session-handoff.md`](./session-handoff.md).

## What the harness gives you

1. **Reviewable PRs.** Small slices, defined scope.
2. **Adversarial second-look.** Reviewer subagent catches what implementer misses.
3. **Convention enforcement at multiple checkpoints.** Pre-commit + CI + reviewer.
4. **Audit trail.** Every slice's Plan block lives in its PR description forever.

## Anti-patterns

- **Agent-pile-on**: invoking multiple implementation agents without a defined file boundary or without checking their output. Required independent review perspectives follow the risk policy, with one consolidated verdict.
- **Reviewer rubber-stamp**: if reviewer keeps saying "approved with no notes," it's not actually adversarial. Sharpen the reviewer prompt.
- **Skipping reviewer for "small" changes**: small changes are where bugs hide. Especially anything touching auth, env, or migrations.
- **Bundling slices**: "while we're here, let me also..." → STOP. Open another slice.
