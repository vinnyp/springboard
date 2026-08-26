---
canonical-id: 2cdc5231-98a4-4c21-9f39-f7702234f2d6
---

# springboard — adopt-vs-build landscape brief

Date: 2026-05-23 (research) · brief written 2026-05-26
Status: **Reference only. Not committed.** Detour output to inform the paused resume-semantics decision.
Pairs with: `2026-05-23-resume-semantics-decision.md` (the open create-vs-resume fork) and
`2026-05-23-springboard-launcher-design.md` (the design).

## Why this detour happened

Live testing revealed `sb`'s resume-by-default path is broken for Claude: it launches
`claude --session-id <stable-uuid>` on every cold start, but `--session-id` is **create-only**
and errors when the id already exists ("Session ID … is already in use"). Before fixing it, we
paused to evaluate whether an existing tool should replace `sb` outright (goal: **adopt vs.
build**), focused on AI-agent multiplexers, tmux session managers, and what's trending now.

## The need `sb` fills (the bar any "adopt" candidate must clear)

**One named project → one stable tmux session → one *resumed* agent conversation, in a plain
terminal, across multiple agent CLIs (claude default, agy, codex later).** Resume-by-default;
`--fresh` for a new session; lightweight; deterministic per-project session id (UUIDv5 of
`"sb:<name>"`); first-launch scaffolding of `.claude/settings.local.json`.

## Headline finding

**No existing tool fills this exact niche.** The entire 2025–2026 ecosystem is solving the
*inverse* problem: **running many agents in parallel on one repo** (worktree-per-task fan-out,
orchestration, kanban review). `sb` is "one durable session per project." Adopting an
orchestrator means changing what you want, not just your tooling.

## Ground truth on the resume bug (from `claude --help`, 2026-05-23)

| flag | behavior |
|---|---|
| `--session-id <uuid>` | **Create** a session with that id; errors if it already exists. (The bug.) |
| `-r, --resume <id>` | **Resume** an existing session by id (or interactive picker). |
| `-c, --continue` | Continue the most-recent conversation in the cwd. |
| `--fork-session` | When resuming, mint a new id instead of reusing (with `--resume`/`--continue`). |

No single create-or-resume-by-id flag for Claude. `agy --conversation <id>` **is** idempotent
(create-or-resume). Codex: still TBD. Community corroboration: Claude Code issue
[#43696](https://github.com/anthropics/claude-code/issues/43696) ("--continue and --resume do
not restore prior conversation context"); docs warn that **non-interactive `--continue` can
silently create a new session** — a direct hazard for a launcher. Best-practice consensus:
"`--continue` for speed, `--resume` for control; prefer `--resume` with an explicit id for
automation." (Claude Code sessions docs.)

## Landscape (verified repos, 2026-05-23)

### AI-agent multiplexers / managers
| Tool | Stars (oom) | Agents | Model | Resume-the-same-conversation? | Fit vs sb |
|---|---|---|---|---|---|
| **agent-of-empires** (njbrake) | ~2.4K, very active, MIT, Rust | claude, codex, gemini, **antigravity (agy)**, opencode, copilot, droid, pi | tmux + worktrees + Docker, TUI/Web | **Yes** — persists & resumes across reboots; the only tool that does the hard part | Closest adopt candidate, but a heavyweight fleet TUI, task/worktree-oriented |
| **claude-squad** (smtg-ai) | ~7.6K, active, AGPL-3.0, Go | claude, codex, opencode, amp, aider, gemini | tmux + worktree per task, TUI | Pause/resume a *workspace*, not "continue a named project chat" | Parallel-on-one-repo. Different problem |
| **workmux** (raine) | ~1.5K, active, MIT, Rust | claude, codex, opencode, copilot, gemini, + | tmux windows + worktree per task | Passes `--continue`/`--fork` on worktree reopen (side effect) | Parallel-first; resume plumbing closest in spirit |
| **uzi** (devflowinc) | active, Go | claude, codex, cursor, aider | tmux + worktree per agent, port mgmt | No — mass fan-out (`--agents claude:3,codex:2`) | Opposite of sb |
| Conductor / Crystal(→Nimbalyst) / Sculptor / vibe-kanban / container-use / sketch | varies | varies | GUI apps / containers / kanban | In-app history; parallel-first | GUI/orchestration, out of scope |

New/trending this month (mostly same fan-out shape): **teamctl** ("docker-compose for agent
teams"), **witshe** ("each task gets its own worktree+tmux, switch like tabs"), **muxtree**,
**claude-tmux** (nielsgroen), **claude-session-manager** (danilotorrisi), **forestui**, plus X
hype around **agtx** (orchestrator) and **abtop** (btop-style multi-agent TUI). The loudest
community complaint: r/ClaudeAI ["Context loss between sessions, still the biggest unsolved
problem"](https://www.reddit.com/r/ClaudeAI/comments/1tg9bmz/context_loss_between_sessions_still_the_biggest/)
(46 comments).

### Claude-native primitive
`claude --worktree` / `--tmux` exist, but launch and resume aren't unified, resume is
per-directory, and it's Claude-only. Confirms the hard problem; doesn't replace sb.

### tmux session managers (the "manager + agent's own resume" path)
**sesh** (joshmedeski, v2.26.x) is the best off-the-shelf piece — its create-or-attach +
zoxide model maps 1:1 onto sb's *tmux half*. tmuxinator/tmuxp/smug are declarative-config
equivalents; tmux-resurrect/continuum and zellij add reboot-survival. **All are agent-agnostic.**

What a session manager **cannot** give you (i.e., what sb's glue actually does):
1. **Auto create-vs-resume** against non-idempotent agents — a static `startup_command` can't
   branch on "does this project's session exist yet?" (Claude is the hard case).
2. **Cross-agent abstraction** over claude/agy/codex whose resume flags differ and disagree on
   idempotency.
3. **Deterministic per-project session id** decoupled from cwd (sb's UUIDv5). `-c` is a
   cwd-heuristic, not a stable handle.
4. **First-launch scaffolding** of `.claude/settings.local.json`.

## Verdict

- **Keep building `sb`** — it occupies a real, unfilled niche and is ~95% done.
- **One due-diligence step before committing:** spend ~1 hour with **agent-of-empires** — the
  only credible "adopt" candidate, already does cross-reboot multi-agent resume and already
  supports `agy`. If its model trims down to sb's workflow, adopt; if it's a cockpit when you
  wanted an ignition key, keep sb.
- **Optionally adopt `sesh`** to own sb's tmux layer, shrinking sb to: resolve name → compute
  stable id → decide create-vs-resume → emit per-agent command → hand off to sesh. Pure-tmux
  sb is already so close to the minimal idiom that this mostly buys ergonomics.
- **The resume fix is unavoidable regardless of adopt-vs-build** — see the decision doc. Claude
  needs create-vs-resume tracking; agy doesn't (idempotent `--conversation`).

## Open decision still parked (full detail in `2026-05-23-resume-semantics-decision.md`)

How `sb` knows create vs. resume for Claude:
1. **Marker file we own** (e.g. `.claude/.sb-session-<agent>`) — robust, agent-agnostic, one
   small state file. (Was recommended.)
2. **Probe Claude's session store** — no new state, but couples to Claude's on-disk layout.
3. **Use `--continue`** — simplest, but cwd-heuristic, drops the deterministic id, and a
   `--fresh` run becomes the new "most recent."

Per-agent invocation table the fix will encode (extends current `agent_cmd`):

| agent | new (create) | resume |
|---|---|---|
| claude | `claude --session-id <id>` | `claude --resume <id>` |
| agy | `agy --conversation <id>` | `agy --conversation <id>` (idempotent) |
| codex | TBD | TBD |

## Research provenance

- Two web-research subagents (AI-agent multiplexers; tmux session managers), 2026-05-23.
- `last30days` engine run: 110 items / 7 sources; raw saved at
  `~/Documents/Last30Days/ai-coding-agent-session-launchers-and-resume-workflows-raw-v3.md`
  (with WebSearch supplements appended).
- `claude --help` inspected locally for the flag table.
