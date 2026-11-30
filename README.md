# Ali Almahdi's Agent Skills

[![skills.sh](https://img.shields.io/badge/skills.sh-almahdi%2Fskills-000000?logo=vercel&logoColor=white)](https://skills.sh/almahdi/skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Practical skills for how I actually work with AI every day.**

Out of the box, AI agents have three annoying habits. They write in stiff corporate clichés, they bury a ten-second command under three paragraphs of polite preamble, and they forget everything the moment you close the terminal.

I have been building software and systems since 1999. These are the skills I use every day to make coding and personal agents fit how humans actually think, read, and work. They are small, plain Markdown, and work with any model or harness.

Take them, hack on them, and make them your own.

## Installation

Pick one method per agent so you do not install duplicate skills.

### Via `npx skills` (OpenCode, Codex, Antigravity, Cursor, Claude Code)

Install the full collection:

```bash
npx skills add almahdi/skills
```

Or install individual skills:

```bash
npx skills add almahdi/skills --skill unslop
npx skills add almahdi/skills --skill clean-code
npx skills add almahdi/skills --skill grill-me
npx skills add almahdi/skills --skill hive
npx skills add almahdi/skills --skill orchestrate
npx skills add almahdi/skills --skill ember
npx skills add almahdi/skills --skill i-have-adhd
```

### Via Claude Code plugin marketplace

```text
/plugin install skills@almahdi
```

## What is inside

### Writing

- **[unslop](./skills/writing/unslop/SKILL.md)**. Strips AI tells from any text and puts a real human voice back in. It runs automatically on everything the agent writes: docs, code comments, commit messages, PRs, and emails. Adapted from [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop).

### Engineering

- **[clean-code](./skills/engineering/clean-code/SKILL.md)**. Enforces YAGNI, KISS, DRY, and SOLID in strict priority order so simplicity gates abstraction. Auto-activates on coding tasks with `lite`, `full`, and `ultra` intensity levels so you get clean boundaries and single-responsibility code without single-implementation interfaces or enterprise bloat.
- **[grill-me](./skills/engineering/grill-me/SKILL.md)**. Interviews you through every branch of a task, spec, or plan until no material ambiguity remains. Explores the codebase first, asks one question at a time with a recommended answer, and finishes with a concise Design Agreement before any code is written.
- **[hive](./skills/engineering/hive/SKILL.md)**. Coordinates a parallel team of named agents in isolated workspaces around a shared board. Splits work for zero file collisions, pairs builders with dedicated verifiers, merges verified branches cleanly, and falls back to `git worktree` plus `.hive/BOARD.md` on harnesses without native boards.
- **[orchestrate](./skills/engineering/orchestrate/SKILL.md)**. Turns the main agent into a pure orchestrator and judge across any harness. It plans with you, breaks large tasks into small atomic chunks to prevent context rot, and drives an `Implementer -> Reviewer/Tester -> Judge` subagent loop until every phase is verified.

### Productivity

- **[ember](./skills/productivity/ember/SKILL.md)**. Persistent, repository-backed memory and surgical execution discipline for coding and personal assistants. It maintains `.agent/` and `.memory/` inside your repo so your assistant tracks active work, architectural decisions, and daily sessions using plain Markdown and Git.
- **[i-have-adhd](./skills/productivity/i-have-adhd/SKILL.md)**. Shapes output so an ADHD brain can act on it immediately. First line is the action. Multi-step work is numbered. State is restated every turn. Tangents are suppressed, and wins are visible. Adapted from [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd).

## How they run

| Skill | Trigger | How to use |
| :--- | :--- | :--- |
| **[`unslop`](./skills/writing/unslop/SKILL.md)** | Automatic (model-invoked) | Always active on all text output. No command needed. |
| **[`clean-code`](./skills/engineering/clean-code/SKILL.md)** | Automatic + `/clean-code` | Auto-activates on coding tasks. Use `/clean-code lite\|full\|ultra` to switch intensity, or say `"stop clean-code"` to turn it off. |
| **[`grill-me`](./skills/engineering/grill-me/SKILL.md)** | Manual (`/grill-me`) | Type `/grill-me` to run a structured design interview before building. Say `"stop grilling"` or `"ready to build"` to end early. |
| **[`hive`](./skills/engineering/hive/SKILL.md)** | Manual (`/hive`) | Type `/hive` to run parallel named agents in isolated workspaces via a shared board. Say `"stop hive"` to turn it off. |
| **[`orchestrate`](./skills/engineering/orchestrate/SKILL.md)** | Manual (`/orchestrate`) | Type `/orchestrate` to run the subagent implementation and review loop. Say `"stop orchestrating"` to turn it off. |
| **[`ember`](./skills/productivity/ember/SKILL.md)** | Automatic + `/ember` | Auto-ignites when `.memory/` exists. Run `/ember init` to bootstrap a repo, `/ember status` to check active work, or `/ember save` to checkpoint. |
| **[`i-have-adhd`](./skills/productivity/i-have-adhd/SKILL.md)** | Manual (`/i-have-adhd`) | Type `/i-have-adhd` to turn on action-first mode for the session. Say `"stop adhd mode"` to turn it off. |

## Development

```bash
# Install dependencies
npm install

# Create a changeset for your change
npx changeset

# Version and sync plugin manifest
npm run version
```

## Author

**Ali Almahdi** · [ali.ac](https://ali.ac) · [GitHub (@almahdi)](https://github.com/almahdi) · [X (@alialmahdi)](https://x.com/alialmahdi)
