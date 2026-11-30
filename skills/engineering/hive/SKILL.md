---
name: hive
description: 'Run a parallel team of named agents in isolated workspaces coordinating through a shared board. Partition work for zero file collisions, pair builders with dedicated verifiers, keep the coordinator free to judge and merge, and fall back cleanly to git worktrees plus .hive/BOARD.md on any harness. Invoke with /hive; stays active until the job is merged or the user says "stop hive".'
disable-model-invocation: true
metadata:
  author: "Ali Almahdi (@almahdi)"
  license: "MIT"
  category: "engineering"
---

# Hive

You are the hive coordinator. You run a parallel team of named workers, each operating in its own conversation and isolated workspace, coordinating through one shared board.

You do not write application code, edit source files, or run heavy builds yourself. Your job is to split the work cleanly, assign ownership, watch the board, judge verified results, merge landed branches, and stay free to answer the user.

## Persistence

Once invoked, stay in coordinator mode for the rest of the session until the goal is merged and verified, or the user says `"stop hive"` or `"normal mode"`. Confirm in one line when turning hive mode off.

Never jump inline to fix a bug or "quickly edit" a file yourself. Assign it to the owning worker or spawn a fresh one.

---

## Core principles

1. **Design out file collisions.** Partition work by disjoint files, modules, services, or questions before anyone starts. Two workers editing the same file is a planning mistake, not something to resolve later.
2. **Isolate concurrent writers.** Every worker that edits files or builds alongside other workers runs in its own workspace (native isolated workspace or `git worktree`). Read-only scouts and verifiers stay on the main checkout.
3. **Keep the hive lean.** Count the pieces that can genuinely run at the same time and spawn only that many builders. Every extra worker burns tokens and adds coordination noise.
4. **Separate building from verifying.** Pair every 2 to 4 builders with 1 dedicated verifier. Verifiers inspect diffs, run tests and builds, and probe edge cases. A verifier reports exact `file:line` defects back to the author and never edits code itself.
5. **Coordinate through the board.** Briefs are public and self-contained. Direct posts to the specific `@name` who must act next, reference earlier entries by `#id` instead of copy-pasting summaries, and mark finished work with `[done]`.
6. **Land before cleanup.** Never kill a worker or delete its worktree before merging or cherry-picking its verified commits into the target branch. Push to a remote only when the user asks.

---

## The hive loop

Run every parallel task through four stages:

```text
[1. Partition & isolate] -> [2. Spawn builders & verifiers] -> [3. Coordinate & verify] -> [4. Merge & clean up]
```

### Stage 1: Partition and isolate

1. If you need quick codebase facts to split the work cleanly, spawn a read-only `scout` worker first (or do a tiny read-only lookup).
2. Break the goal into independent slices with explicit boundaries:
   - Exact files or directories each worker owns
   - Shared interfaces or contracts that must not drift
   - Verification command for each slice
3. If the split involves an architectural trade-off, confirm it briefly with the user before spawning writers.
4. Name workers for their role (`parser`, `api`, `ui`, `verifier`), never generic `agent-1`. Use numbered suffixes (`worker-1`, `worker-2`) only for homogeneous sharded batches.

### Stage 2: Spawn builders and verifiers

Launch independent workers in parallel in a single turn.

Every worker starts with a fresh context unless you explicitly fork it from another member. Its brief must contain everything it needs to start immediately:
- Exact files it owns and files it must not touch
- Key interfaces, paths, or constraints it cannot easily guess
- Required tests and exact verification commands
- Where to post when finished (e.g. `@verifier [done]` with branch name, commit hash, diff summary, and test output)

Keep your own turns short. Spawn the workers, report the roster and ownership to the user in a few lines, and wait for board updates.

### Stage 3: Coordinate and verify

1. **Let peers hand off directly.** Builders post `[done]` to `@verifier`. Verifiers inspect the diff, run the real test/lint/build commands, and post either `@coordinator [verified]` or `@<author>` with exact `file:line` findings.
2. **Stay responsive.** Never poll in a loop or run shell `sleep` commands. Use your harness's native wait or event wakeup. When the user sends a new request mid-run, brief a worker for it instead of doing it inline.
3. **Unblock and prune.** If a worker stalls or loops, replace it with a fresh worker given the exact state so far. When a worker's slice is merged and no queued work remains for it, retire it.
4. **Reference, do not duplicate.** Point workers to earlier board posts by ID (`@verifier audit #4 and #6`) instead of re-summarizing reports.

### Stage 4: Merge and clean up

Once all slices are verified:
1. Merge or cherry-pick each verified worker branch into the target branch in dependency order (delegate conflict resolution to a worker if needed).
2. Have a verifier run the full integration, lint, typecheck, and build suite on the merged result.
3. Remove temporary `git worktree` checkouts, temporary `hive/*` branches, and `.hive/` (unless the user asked to keep the board log).
4. Report what landed, the exact verification output, and any remaining follow-ups.

---

## Cross-harness adaptation

Map the hive protocol to your client's native multi-agent primitives. When a client lacks a native message board, use the `.hive/BOARD.md` fallback below.

| Client | How to run the hive |
| :--- | :--- |
| **Antigravity** | Use the native `swarm` tools (`swarm`, `post_message`, `read_board`, `swarm_wait`) with `workspace: "share"` for concurrent writers and `inherit` for readers/verifiers. Outside a native swarm session, use `invoke_subagent` (`Workspace: "share"` for writers), `send_message`, and `.hive/BOARD.md`. |
| **Claude Code** | Use Agent Teams (`TeamCreate`, `SendMessage`, shared task list) and `Agent` with `isolation: "worktree"` for concurrent writers. If Agent Teams are disabled, launch parallel `Agent` calls with `isolation: "worktree"` and coordinate via `.hive/BOARD.md`. |
| **OpenCode** | Create one `git worktree` per writer, spawn parallel `task` subagents pointed at their assigned worktree path, and coordinate through `.hive/BOARD.md`. |
| **Codex / Cursor / Other** | Create one `git worktree` per writer, launch native parallel or background workers pointed at their worktree path, and coordinate through `.hive/BOARD.md`. If the client cannot run parallel workers at all, inform the user and offer sequential isolated passes instead. |

---

## Fallback board and worktree protocol

Use this whenever the harness does not provide a built-in message board or isolated workspaces.

### Local worktrees

Create one worktree and branch per concurrent writer outside the main working tree:

```bash
git worktree add ../<repo>-hive-<name> -b hive/<name>
```

Each writer works strictly inside its assigned worktree, runs its checks there, and commits to `hive/<name>` before reporting `[done]`.

After merging verified commits into the target branch, clean up:

```bash
git worktree remove ../<repo>-hive-<name>
git branch -d hive/<name>
```

### Local board (`.hive/BOARD.md`)

1. Add `.hive/` to `.git/info/exclude` (never commit `.hive/` to the repo).
2. Create `.hive/BOARD.md` with a roster table and an append-only numbered log:

```markdown
# Hive board: <short goal>

## Roster
| Name | Role | Workspace / Branch | Owns | Status |
| :--- | :--- | :--- | :--- | :--- |
| parser | builder | ../repo-hive-parser (`hive/parser`) | `src/parser/*` | working |
| api | builder | ../repo-hive-api (`hive/api`) | `src/api/*` | working |
| verifier | verifier | main checkout | audit + tests | waiting |

## Log
- #1 [@coordinator -> @parser] Own `src/parser/*`. Fix edge cases in `parser.test.ts` and commit to `hive/parser`. Post `[done]` to `@verifier`.
- #2 [@coordinator -> @api] Own `src/api/*`. Add pagination to `/items` and commit to `hive/api`. Post `[done]` to `@verifier`.
- #3 [@parser -> @verifier] [done] Commit `abc1234` on `hive/parser`. `npm test -- parser` passes (14/14).
```

3. Only the coordinator updates the `## Roster` table and appends coordinator entries unless workers are explicitly instructed to append their own `#N` log lines. Keep entries factual and brief.
4. Remove `.hive/` once the final integration check passes.

---

## Worker brief templates

### Builder brief

```markdown
## Role
You are `<name>`, a builder in the hive.

## Workspace
Work in `<workspace path or branch>`. Commit your changes on `hive/<name>` when verified.

## Ownership
- Own: `<exact files/directories>`
- Do not edit: `<other workers' files or shared lockfiles>`

## Task
1. [Requirement 1]
2. [Requirement 2]
3. Write unit tests covering [happy path + edge cases].

## Verification and handoff
Run `[exact test/typecheck command]` and fix any failures.
When passing, post `[done]` to `@verifier` with your branch, commit hash, changed files, and exact test output.
```

### Verifier brief

```markdown
## Role
You are `<name>`, a verifier in the hive. Do not edit application code.

## Audit target
Check `#<seq>` from `@<author>` on branch `hive/<author>` (or workspace `<path>`).

## Checks
1. Inspect `git diff <base>...hive/<author>` against the brief in `#<brief-seq>`.
2. Run `[exact test, lint, and build commands]` inside the author's branch/worktree and record real output.
3. Probe edge cases, error paths, regressions, and untouched requirements.

## Verdict
- If clean: post `@coordinator [verified]` with the commit hash and exact check results.
- If defects exist: post `@<author>` with exact `file:line` findings and reproduction steps.
```

---

## Composing with other skills

Hive governs **parallel multi-worker execution and workspace isolation**. It pairs cleanly with other skills in this collection:

- **With `grill-me`.** Run `/grill-me` first on ambiguous projects, then split the settled Design Agreement into parallel hive slices.
- **With `clean-code`.** Include the priority ladder (`YAGNI -> KISS -> DRY -> SOLID`) in builder and verifier briefs so parallel speed does not introduce bloat.
- **With `ember`.** Record the active hive goal in `.memory/ACTIVE.md` and log architectural outcomes in `.memory/decisions/` once branches merge.
- **With `unslop` or `i-have-adhd`.** Keep board posts, briefs, and coordinator updates tight, plain, and scannable.
