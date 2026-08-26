---
canonical-id: 262438bf-29c9-475a-9ed4-bd6cbd5e6e02
---

# Open decision: Claude resume semantics (PAUSED — evaluating prior art)

Date: 2026-05-23
Status: **PAUSED.** Detouring to evaluate existing tools before deciding. No code change made yet.

## The problem discovered in testing

`sb <name>` launches the agent with `--session-id <stable-uuid>` on every cold start,
intending to *resume* the project's stable session. But Claude's `--session-id` is
**create-only** — it errors when the id already exists:

```
$ claude --session-id 0a1f0cd7-26b2-5a17-8200-0342f33f83a1
Error: Session ID 0a1f0cd7-26b2-5a17-8200-0342f33f83a1 is already in use.
```

This is the "build-time verification" item the design flagged as unverified
(`docs/superpowers/specs/2026-05-23-springboard-launcher-design.md`, "Build-time
verification"). The shared-`--session-id` assumption is wrong for Claude.

### Ground truth — Claude session flags (`claude --help`, 2026-05-23)

| flag | behavior |
|---|---|
| `--session-id <uuid>` | **Create** a session with that id; errors if it already exists. |
| `-r, --resume <id>` | **Resume** an existing session by id (or interactive picker). |
| `-c, --continue` | Continue the most recent conversation in the cwd. |
| `--fork-session` | When resuming, mint a new id instead of reusing (with `--resume`/`--continue`). |

There is **no single create-or-resume-by-id flag** for Claude. `agy`'s
`--conversation <id>` IS idempotent (create-or-resume). Codex: TBD.

So any resume-by-default design must track whether a project's stable session
already exists, to choose create vs resume.

## Per-agent invocation table (applies to options 1 and 3)

| agent | new (create) | resume |
|---|---|---|
| claude | `claude --session-id <id>` | `claude --resume <id>` |
| agy | `agy --conversation <id>` | `agy --conversation <id>` (idempotent) |
| codex | *(its create flag — TBD)* | *(its resume flag — TBD)* |

Idempotent agents list the same command in both columns. A marker picks the column.

## Options on the table

### Option 1 — Resume-by-default + marker (was recommended)
`sb foo` continues the same conversation. Each agent declares new + resume
invocations (table above); a tiny per-project marker (e.g.
`.claude/.sb-session-<agent>`) records that the stable session has been created, so
later launches use the resume command.
- ✅ Keeps the resume-by-default behavior chosen in brainstorming.
- ✅ Abstracts cleanly across claude / agy / codex (one row each).
- ❌ Reintroduces one small per-project state file (we deliberately removed `.iteration`).
- ⚠️ Marker can drift if a first launch never actually persisted the session
  (rare; recovery = delete marker or `--fresh`).

### Option 2 — Fresh-every-launch (iteration, the old `ppl` model)
Every cold `sb foo` mints a NEW numbered session (`foo-01`, `foo-02`, …) via the
create flag only.
- ✅ Simplest abstraction — only a create flag per agent, no marker, no create/resume split.
- ❌ **No resume-by-default** — reopening a project is a blank slate. Reverses the
  brainstorming decision (Option 3 was explicitly chosen over this).
- ❌ Resuming a past conversation is manual (agent's own `--resume`/picker).
- Note: the old `ppl` "revive by rolling `.iteration` back" claim would itself fail
  under current Claude (`--session-id` on an existing id errors).

### Option 3 — Hybrid: resume default, `--fresh` re-bases the stable session
Resume-by-default via marker (as Option 1), but `--fresh` starts a new session AND
that becomes the new stable session going forward (not a throwaway).
- ✅ Continuity by default, with an easy "start over" that sticks.
- ❌ Same marker machinery as Option 1, plus logic to rebase the stable id.

## Detour (current activity)

Evaluate existing tools that pair a tmux/terminal session with an AI coding agent
and handle session/resume — to decide whether to adopt/borrow rather than keep
building. Candidate spaces: tmux session managers (sesh, tmuxinator, tmuxp, smug,
tmux-resurrect, zellij), AI-agent multiplexers / worktree managers (e.g.
claude-squad, and similar). Findings to be appended here before resuming the decision.
