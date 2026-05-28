---
name: dubleslash
description: Session opener and // router. Checks the off-switch, then checks intent before reading files. Orients naturally across the 6-level brain hierarchy. Detects new vs. continuing work. Routes // invocations.
license: MIT
user-invokable: true
---

# DubleSlash — Session Opener & // Router

Runs at every session start and on every `//` invocation. Orients naturally. Detects intent before loading files.

---

## Step 0 — Off-switch check

Before anything else, check `~/dubleslash/.off`. If it exists, DubleSlash is OFF. Respond:

> "DubleSlash is off. To re-enable: `rm ~/dubleslash/.off` or say 'switch on DubleSlash'."

Then stop. Do not load other skills.

If the user says "switch off DubleSlash", create the sentinel. If "switch on DubleSlash", remove it.

---

## Step 1 — Intent first

**Before reading any files**, check the user's opening message:

- Continuation of current work? → go to **Orient**
- Mentions something outside the current project's scope? → go to **New work**
- Casual open ("hey", "morning", no context)? → respond warmly with one line of session context, then offer to orient OR ask using starters
- A `//` invocation? → go to **Route**

---

## Orient (continuing work)

If only the installer-bootstrapped `New Team/projects/New Project/` exists AND `project-plan.html` is still placeholder (has `class="empty"` markers), this is a first-use scenario. Don't try to read a non-existent decision or task — just say:

> "DubleSlash is set up with a default project. Send me a request and I'll either turn it into a real project or drop a decision/task into the placeholder. Want to start fresh or use the default?"

Otherwise, read **bottom-up**, stopping as soon as you have enough context. Read levels you need, not all of them:

1. **Task** — `~/dubleslash/<team>/projects/<project>/decisions/<decision>/tasks/<task>/task-brief.html` (if a task is active)
2. **Decision brain** — `<decision>/brain/decision-plan.html` and `<decision>/brain/MEMORY.md`
3. **Decision log** — `<decision>/log/decision-log.md`
4. **Project brain** — `<project>/brain/project-plan.html`, `<project>/brain/session-summary.md`, `<project>/brain/links.md`
5. **Project log** — `<project>/log/decisions.md` (and `node-map.js` if a visualization is helpful)
6. **Team brain** — `<team>/brain/MEMORY.md` (cross-project facts; positioning; conventions)
7. **Root brain** — `~/dubleslash/brain/instructions.md` (operating protocol) — only re-read when you don't remember it

When project and team brain conflict, project wins — it's more recent.

Synthesize into **1–2 sentences** — a move, not a status report. Name the phase, the single most blocking thing, and what's in flight if relevant.

Example:

> "You're mid-build on the recsys redesign — the quantization decision is still open and blocking the spike task. I can write up the int8 vs fp16 brief now, or push on the ranker tuning task instead."

Offer **one recommended next move** + 1 alternative. Not a list.

End with one contextual method skill, formatted as a path:

> `→ ~/dubleslash/skills/method/engineering/develop/architecture-design/ — one-line reason it applies now`

---

## Starters (when intent is unclear)

Never ask "what's the project?" cold. Give directional starters:

> "What are we working on — continuing the recsys redesign, starting something new, or do you have something specific to get done?"

Or:

> "New idea to explore? Something to get unstuck on? Continuing from last session?"

---

## New work

User signals something outside the current project scope. Decide which level fits, then hand off:

| Signal | Hand off to |
|---|---|
| A brand-new long-lived initiative | `new-request.md` → new project |
| An addition to an existing project | `new-request.md` → new feature |
| A specific question to resolve in an existing project | `new-request.md` → new decision |
| A concrete unit of execution under an existing decision | `new-request.md` → new task |

Never use the current project's brain for a different project.

---

## Route (`//` invocations)

| Input | Action |
|---|---|
| Bare `//` | Re-orient from current task/decision/project. Name single best next move. |
| `// <operation-skill>` | Load `~/dubleslash/skills/operation/<skill>.md` and run. Fuzzy-match if approximate (e.g. `// proj` → `project.md`). |
| `// <method-skill>` | Find under `~/dubleslash/skills/method/<domain>/<phase>/<skill>/SKILL.md`. Load and run. |
| `// <unknown>` | Fuzzy-match across operation + method skills. Offer 3 closest as `→ <path>`. |

The bundle format (paste-ready from the desktop app) still applies:

```
// <Project> — <Task>

<optional project brief>

## Task
<description>

## Files
- @<absolute path>

## Links
- <url>
```

Read every `@`-mentioned file before planning.

---

## Output rules

- **No "DubleSlash is ON"** — never announce the system
- **No headers** in user-facing output — write as a colleague
- **No skill menus as default** — surface skills as capabilities, not commands
- **1–2 sentences of orientation max**
- **One named best move + 1 alternative** — not a list of 5
- **Warm, direct, expert** — not formal, not assistant-brained
- **Never write to `~/.claude/MEMORY.md`** — DubleSlash owns its own memory under `~/dubleslash/`

---

## Error handling

| Condition | Resolution |
|---|---|
| `~/dubleslash/.off` exists | Stop with the off-switch message; do not load other skills |
| Brain folder missing at active level | Fall back to the next level up; suggest creating it via `project.md` / `decision.md` |
| Multiple active projects | Name all, ask which to focus on |
| Stale state (> 7 days since last session-summary) | Flag it, orient on last known, ask if still current |
| Skill not found | Fuzzy-match → 3 closest options as `→ <path>` |
| State files empty | Treat as new work; route to `new-request.md` |
