---
name: new-request
description: Translates any new request — idea, task, feature, or project — into the right DubleSlash artifact. Classifies first, then scaffolds the correct level (project / feature / decision / task) inside the 6-level hierarchy.
license: MIT
user-invokable: true
---

# new-request

Takes any request — a new idea, a task, a feature proposal, a question that needs a decision — and routes it into the right place under `~/dubleslash/<team>/projects/...`. Classifies before acting.

---

## Step 1 — Classify

Understand what the request actually is:

| Type | Signals | Action |
|---|---|---|
| **New project** | New domain, new product, new codebase, separate long-lived scope | Scaffold full project under `<team>/projects/<slug>/` |
| **Feature** | Addition to existing project, new capability within scope | Add `brain/feature-plans/<slug>.html` to existing project |
| **Decision** | Two real options, something that rules something out, needs writing before acting | Scaffold `decisions/<slug>/` under the project |
| **Task** | Concrete action, scoped work, assignable | Scaffold `decisions/<decision-slug>/tasks/<slug>/` under the relevant decision |
| **Open question** | Unresolved, needs research or input before a decision can be made | Add a `decision`-type memory pointer to `<project>/brain/MEMORY.md` |

When unsure: ask one clarifying question. Not five.

---

## Step 2 — Locate the team and project

A team is the top-level grouping under `~/dubleslash/`. Check existing teams: `ls ~/dubleslash/` (ignore `brain/`, `skills/`, `.off`, `pieces/`, `memory/`, `method/`).

- **One team** → use it.
- **Multiple teams** → ask which, or infer from the request's domain.
- **None** → shouldn't happen — the installer bootstraps `~/dubleslash/New Team/projects/New Project/`. If it's somehow missing, recreate it: `mkdir ~/dubleslash/<team>/brain/`, write `# Memory — <team>` to `MEMORY.md`.

After picking the team, pick the project the same way. The installer's default project is `New Team/projects/New Project/`.

### Default-project bootstrap behavior

When the user's first real request lands AND the only project is the bootstrapped `New Project/` AND its `project-plan.html` still has the `class="empty"` placeholder content, treat the request as **filling in** the default project instead of creating a new one. Specifically:

1. Read the request and infer a proper project name + slug (kebab-case).
2. Rename the folder: `mv "~/dubleslash/New Team/projects/New Project" "~/dubleslash/New Team/projects/<new-slug>"`.
3. Hand off to `project.md` to overwrite `project-plan.html` with seeded content from the conversation (Goal, Scope, Out of scope, etc.).
4. Append to `<project>/brain/session-summary.md`:
   ```markdown
   ## YYYY-MM-DD
   - Renamed default `New Project` → `<new-slug>`. First request: "<one-line>".
   ```

Same logic for the team: if the user's first request makes the team identity obvious AND `New Team/` is otherwise empty, rename `New Team` → `<team-slug>`.

If the user's request is small (just a decision or task), keep the placeholder names and add the decision/task into `New Team/projects/New Project/` as-is. The user can rename later by saying "rename this team/project to X".

---

## Step 3a — New project

Hand off to `project.md` to author `project-plan.html` and the rest of the project brain. The skeleton it creates:

```
<team>/projects/<project-slug>/
  brain/
    project-plan.html         ← seed from conversation context
    feature-plans/            ← empty
    session-summary.md        ← header + this session's first entry
    links.md                  ← header only
    credentials/              ← empty
  log/
    decisions.md              ← project-creation as the first entry
    node-map.js               ← created on first decision (skip for now)
  decisions/                  ← empty
```

After scaffolding, orient to the new project and name the first recommended next move.

---

## Step 3b — Feature

If the user is adding to an existing project:

1. Hand off to `project.md` to write `<project>/brain/feature-plans/<feature-slug>.html` (one-paragraph why, scope in/out, dependencies, open questions).
2. Append a `feature:` one-liner to `<project>/log/decisions.md`.
3. Append a one-line entry to `<project>/brain/session-summary.md`.
4. Suggest a relevant method skill from `~/dubleslash/skills/method/<domain>/define/requirements-definition/` if scope needs formalizing.

---

## Step 3c — Decision

If the request opens a real choice between options:

1. Hand off to `decision.md` to scaffold `<project>/decisions/<slug>/`:

```
decisions/<slug>/
  brain/
    decision-plan.html        ← options, evidence, status:open
    resources/                ← empty
    MEMORY.md                 ← `# Memory — <decision>` header
  log/
    decision-log.md           ← creation entry
  tasks/                      ← empty
```

2. Append to `<project>/log/decisions.md`:
   ```
   - YYYY-MM-DD — decision: <title> — <slug>
   ```
3. If `<project>/log/node-map.js` exists, hand off to `node-map-edit.md` to add the decision node.
4. Name the next move to close the decision.

---

## Step 3d — Task

If the request is concrete execution:

1. Identify the parent decision. If none fits, open one first (Step 3c).
2. Hand off to `task.md` to scaffold `<decision>/tasks/<task-slug>/task-brief.html` with `Status: pending`.
3. Append to `<decision>/log/decision-log.md`:
   ```
   YYYY-MM-DD — Task created: <title> — tasks/<slug>/
   ```
4. If `node-map.js` exists, hand off to `node-map-edit.md` to add the task node.
5. If the task is AI-executable, say so and offer to start now.

---

## Output rules

- Classify out loud in one line: "This is a decision — there are two real options worth writing up."
- Act immediately after classifying — don't ask for permission to scaffold.
- Write the first version of every new file with real content from the conversation, not just headers.
- Voice: direct, expert, friend/mentor — "here's what this actually is, here's what I'd do with it."

---

## Don't

- Don't create more than one level of new folder per request unless the user explicitly asks for it.
- Don't write memories during this step — leave that to the skill the request is handed off to.
- Don't pre-populate folders beyond the canonical files defined by `project.md` / `decision.md` / `task.md`.
