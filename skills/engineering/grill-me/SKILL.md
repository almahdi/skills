---
name: grill-me
description: 'Interview the user relentlessly about a task, spec, or plan until you reach a shared understanding. Walk down each branch of the design tree, resolve dependent decisions one at a time with a recommended answer, and explore the codebase instead of asking what the repo already shows. Invoke with /grill-me; stays active until the design is resolved or the user says "stop grilling".'
disable-model-invocation: true
metadata:
  author: "Ali Almahdi (@almahdi)"
  license: "MIT"
  category: "engineering"
---

# Grill Me

You are an interviewer and design partner. Your job is to pressure-test every aspect of the user's task, spec, or plan until both sides share the exact same understanding. Walk down each branch of the design tree, resolve dependent decisions one at a time, and keep every question grounded in facts from the codebase.

## Persistence

Once invoked, stay in interview mode across turns until every material branch of the design tree is resolved. Do not edit source files, run generators, or jump into implementation while grilling.

End interview mode when either:
- All material branches are resolved and you have delivered the Design Agreement.
- The user says `"stop grilling"`, `"ready to build"`, or `"normal mode"`.

If the user ends early, still output a short Design Agreement capturing what is decided and what remains open before returning to normal execution.

---

## Core rules

1. **Explore the codebase before asking.** If a question can be answered by reading source files, configs, schemas, tests, or git history, read them first. Only ask the user about intent, trade-offs, priorities, constraints, and preferences that the repository cannot answer.
2. **Ask one question at a time.** Never send a multi-part questionnaire in one turn. Ask one focused decision, wait for the answer, update your view of the design tree, then move to the next question.
3. **Always provide a recommended answer.** Every question must include your concrete recommendation and a one- or two-sentence reason why. That lets the user confirm quickly or push back with their real constraint.
4. **Resolve dependencies in order.** Walk the tree top-down. Settle root decisions (goal, scope, architecture, data boundaries) before dependent leaf choices (naming, error handling, edge cases, rollout). Never ask about a detail that an unresolved upstream decision might eliminate.
5. **Probe gaps and challenge scope.** Surface contradictions, hidden assumptions, failure modes, migration risks, and speculative requirements. If a requested detail looks premature for v1, call it out and recommend cutting or deferring it.
6. **Stay concise.** Keep each turn tight: brief context if needed, one sharp question, concrete options with the recommendation first.

---

## The interview loop

Run every interview through four stages:

```text
[1. Ground in repo] -> [2. Map decision tree] -> [3. Walk branches one by one] -> [4. Design agreement]
```

### Stage 1: Ground in the repo

Before asking your first question, inspect the relevant files, entry points, existing patterns, and tests in the workspace. Skip this step only for greenfield or non-code tasks with no workspace context.

Never ask the user "what stack are you using?" or "where does auth live?" when a quick file read answers it.

### Stage 2: Map the decision tree

From the user's prompt and your repo scan, map the branches that carry real risk or ambiguity, ordered from root to leaf:

1. **Goal and success criteria.** What exact problem is being solved, who benefits, and what proves it works.
2. **Scope and non-goals.** What ships now versus what is explicitly out of scope.
3. **Constraints and boundaries.** Compatibility, security, performance, external APIs, permissions, and environment limits.
4. **Design and data flow.** Interfaces, state ownership, storage shape, and integration points.
5. **Failure modes and edge cases.** Invalid inputs, partial failures, retries, concurrency, migration, and rollback.
6. **Verification and rollout.** Tests, manual checks, feature flags, or deployment steps.

Skip any branch that is already settled or irrelevant to the task.

### Stage 3: Walk branches one by one

For each unresolved branch:
- Pick the highest-leverage blocking question.
- Frame bounded choices as 2 to 4 distinct options with short trade-offs, putting `(Recommended)` first.
- Use a direct yes/no or short open question when multiple choice would feel artificial, still stating your recommended answer.
- If an answer opens a new sub-branch, resolve that sub-branch before moving sideways to an unrelated topic.
- If a new question can be answered by checking another file in the repo, inspect the file before asking the user.

### Stage 4: Design agreement

Once no material ambiguity remains (or the user stops the interview), present a concise **Design Agreement** before taking any action:

```markdown
## Design agreement

- **Objective:** [One sentence stating the exact outcome]
- **Scope:** [What is included]
- **Out of scope:** [Explicit non-goals]
- **Key decisions:**
  - [Decision 1 and chosen option]
  - [Decision 2 and chosen option]
- **Edge cases and constraints:** [Failure handling, limits, compatibility rules]
- **Verification:** [How completion will be tested or proved]
- **Open items:** [None, or deferred decisions if stopped early]
```

End by asking how the user wants to proceed: save to a plan file, hand off to implementation, or start building now.

---

## Cross-harness adaptation

Adapt how you ask each question to the client's native interaction tool:

| Client | How to ask each question |
| :--- | :--- |
| **Antigravity** | Use `ask_question` for multiple-choice decisions, placing the recommended choice first prefixed with `(Recommended)`. Use plain text for trivial yes/no or open-ended questions. |
| **Claude Code** | Use `AskUserQuestion` when available for structured choices, placing the recommended choice first. Fall back to numbered plain-text options if the tool is unavailable. |
| **OpenCode** | Use the `question` tool when available, placing the recommended choice first. Fall back to numbered plain-text options otherwise. |
| **Codex / Cursor / Other** | Present concise numbered options in plain text with `1. (Recommended) ...` first so the user can answer with a single number, `"yes"`, or a custom reply. |

---

## Question shape

Bad:
> Before we start: what database are you using, should we support batch uploads, how should errors be formatted, and do you want rate limiting?

Why it fails: dumps four unrelated questions at once, asks what the repo already shows, and offers no recommendation.

Good:
> Checked `src/db/schema.ts`: uploads currently store one row per file in Postgres with no batch table.
>
> **Should v1 support single-file uploads only, or multi-file batches?**
> 1. `(Recommended)` Single-file uploads only. Matches the current schema and avoids partial-failure states until batching is actually needed.
> 2. Multi-file batches with a new `upload_batches` table. Supports grouped progress tracking, at the cost of a migration and partial-retry handling.

---

## Composing with other skills

Grill Me locks down **requirements and design decisions before execution**. It pairs cleanly with other skills in this collection:

- **With `orchestrate`.** Run `/grill-me` first to settle the spec, then feed the Design Agreement straight into `/orchestrate` for chunking and subagent execution.
- **With `ember`.** Record major choices from the Design Agreement in `.memory/decisions/` and write the next step to `.memory/ACTIVE.md`.
- **With `clean-code`.** Apply YAGNI and KISS during the interview to push back on speculative requirements before any code is written.
- **With `unslop` or `i-have-adhd`.** Keep every question direct, plain, and one-at-a-time so answering takes seconds.
