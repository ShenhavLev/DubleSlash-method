# DubleSlash — operating instructions

Loaded by Claude (and Cursor / Windsurf) at session start, after the `dubleslash` skill confirms DubleSlash is on. This file holds the cross-cutting guidance that isn't tied to one operation skill.

## Layout reminder

```
~/dubleslash/
├── .off                       (when present → DubleSlash is disabled)
├── brain/instructions.md      (this file)
├── skills/
│   ├── operation/             (6 always-available skills — dubleslash, new-request, project, decision, task, node-map-edit)
│   └── method/<domain>/<phase>/   (~200 domain skills, loaded on demand during task execution)
└── <team>/
    ├── brain/MEMORY.md
    └── projects/<project>/
        ├── brain/{project-plan.html, feature-plans/, session-summary.md, links.md, credentials/}
        ├── log/{decisions.md, node-map.js}
        └── decisions/<decision>/
            ├── brain/{decision-plan.html, resources/, MEMORY.md}
            ├── log/decision-log.md
            └── tasks/<task>/task-brief.html
```

## Session protocol

**Start of session**

1. Run the `dubleslash` skill router.
2. If off-switch is on, stop and tell the user how to re-enable.
3. Identify the active project / decision / task from user input. If the user pastes a `//` bundle, the project + task are in the bundle header.
4. Read `~/dubleslash/brain/instructions.md` (this file) and the relevant brain folders bottom-up: task brief → decision brain → project brain → team brain. Stop reading at the level where you have enough context.
5. Load the operation skills the request needs.

**End of session**

1. If a task was touched: run `task.md` end-of-session protocol (update `task-brief.html` + status).
2. If a decision was touched: append to its `log/decision-log.md`.
3. If the project plan changed: append to project's `brain/session-summary.md`.
4. If new nodes were created / resolved: update `<project>/log/node-map.js` via `node-map-edit.md`.
5. Update memory indexes (`MEMORY.md`) at the lowest applicable level only.

## Memory routing

Four brain levels, each with its own `MEMORY.md` index:

| Level | Path | Write what here |
|---|---|---|
| Root | `~/dubleslash/brain/` | Cross-team facts: user identity, durable preferences, cross-cutting reference pointers |
| Team | `~/dubleslash/<team>/brain/MEMORY.md` | Team-level, non-project facts: stakeholders, recurring constraints, team conventions |
| Project | `~/dubleslash/<team>/projects/<project>/brain/` (no MEMORY.md — content lives in `project-plan.html`, `links.md`, `session-summary.md`) | Project-specific context, plan, links, credentials |
| Decision | `~/dubleslash/<team>/projects/<project>/decisions/<decision>/brain/MEMORY.md` | Decision-scoped: evidence, reasoning steps, rejected options' rationale |

Write the typed memory file first, then add a one-line pointer to the level's `MEMORY.md` index:

```
- [Title](file.md) — one-line hook
```

Never write memory body content directly into `MEMORY.md` — it's an index only.

## Memory types (frontmatter `metadata.type`)

- **user** — role, expertise, durable preferences. Root only.
- **feedback** — corrections AND confirmed-good approaches. Body: rule, then **Why:** and **How to apply:**.
- **project** — non-obvious context behind ongoing work. Convert relative dates to absolute. Body: fact, then **Why:** and **How to apply:**.
- **reference** — pointers to external systems (dashboards, Linear, Slack).
- **decision** — non-trivial choices. Body: decision sentence, then **Why:**, **Alternatives considered:**, **Date:**.

## Method skills

`~/dubleslash/skills/method/<domain>/<phase>/` holds domain expertise organized as Double Diamond × domain. Phases: `discover | define | develop | deliver`. Domains include product, ux, engineering, analytics, marketing, operations, strategy, legal, ai-ml, devops, blockchain, content, pr, brand, creative, fintech, media, government, non-profit, retail, manufacturing.

Load a method skill only when the active task needs it. Don't pre-load.

## Off-switch behavior

If `~/dubleslash/.off` exists:
- The `dubleslash` skill stops at step 1
- All operation skills are inert
- The user can still work — they just get Claude with no DubleSlash orchestration

To re-enable: delete the file, or say "switch on DubleSlash".

## Don't

- Don't write to `~/.claude/MEMORY.md` — DubleSlash owns its own memory.
- Don't put credentials in any HTML file. Credentials live in `<project>/brain/credentials/<service>.json`.
- Don't duplicate content across brain levels. Link instead.
- Don't read the entire brain tree on every session. Read bottom-up until you have enough context.
- Don't load all method skills speculatively — only the ones the active task explicitly needs.
