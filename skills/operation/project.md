---
name: project
description: Owns the project brain and project log. Authors project-plan.html, adds feature plans, runs session-end file sync, archives completed work. Updates session-summary, links, project log, node-map at the end of every productive session.
license: MIT
user-invokable: true
---

# project — Project Brain & Session Sync

Two responsibilities:

1. **Author / maintain** the project brain (`project-plan.html`, `feature-plans/*.html`, `session-summary.md`, `links.md`, `credentials/`).
2. **Sync at session end** — write the conversation's outcomes back to project state.

Runs both on demand (when the user is editing project-level content) and at the end of every productive session.

---

## Project layout

```
~/dubleslash/<team>/projects/<project>/
├── brain/
│   ├── project-plan.html         ← exactly ONE; HTML, self-contained
│   ├── feature-plans/            ← 0..N HTML additions
│   ├── session-summary.md
│   ├── links.md                  ← refs to other projects, no duplication
│   └── credentials/              ← per-project MCP creds (figma.json, …)
└── log/
    ├── decisions.md              ← aggregated project log
    └── node-map.js               ← visualization (edited only via node-map-edit.md)
```

`decisions/<decision>/` and `tasks/<task>/` sit under the project too but are owned by `decision.md` and `task.md` respectively.

---

## When to run

- At session end (invoked by `dubleslash.md` or directly)
- When the user says "update everything", "sync state", "wrap up"
- When the user touches anything in `brain/` (project plan, feature plans, session summary, links, credentials)
- After any productive work where decisions were made or tasks completed

---

## Mode A — Creating a project

Hand off comes from `new-request.md` with team + slug confirmed.

1. Create the layout above. All directories empty unless noted.
2. Author `brain/project-plan.html` from the template below, seeded with real content from the conversation.
3. Create `brain/session-summary.md`:
   ```markdown
   # Session summary — <Project Title>

   ## YYYY-MM-DD
   - Project opened. <one-line context>.
   ```
4. Create `brain/links.md`:
   ```markdown
   # Links — <Project Title>
   <!-- One bullet per external/cross-project reference. Don't duplicate content. -->
   ```
5. Create `log/decisions.md`:
   ```markdown
   # Decisions — <Project Title>
   - YYYY-MM-DD — project: opened
   ```
6. Orient to the new project and name the first recommended next move.

---

## Mode B — Adding a feature plan

1. Author `brain/feature-plans/<feature-slug>.html` (template below). Real content from the conversation, not just headers.
2. Append to `brain/session-summary.md`:
   ```markdown
   - YYYY-MM-DD — feature added: <title> — feature-plans/<slug>.html
   ```
3. Append to `log/decisions.md`:
   ```markdown
   - YYYY-MM-DD — feature: <title> — <slug>
   ```
4. Suggest `~/dubleslash/skills/method/<domain>/define/requirements-definition/` if the feature needs formalizing.

---

## Mode C — Session sync (end of session)

### Step 1 — Collect session state

From conversation context, identify:
- Decisions made (anything that resolved an open question or chose between options)
- Tasks completed
- New tasks that emerged
- New open questions
- Artifacts produced (files written, specs created, research done)
- Phase changes (did we move between Double Diamond phases?)

### Step 2 — Update `brain/session-summary.md`

Append one dated block per session. Lean, not verbose:

```markdown
## YYYY-MM-DD
- <One-sentence summary of what happened and what it produced.>
- Decided: <decision title> → <chosen option>. (if any)
- Done: <task title>. (if any)
- New: <task or decision created>. (if any)
- Open: <question that surfaced>. (if any)
```

Archive entries older than 3 sessions ago into `brain/session-summary-archive/YYYY-MM-DD.md` to keep the live file lean.

### Step 3 — Update `log/decisions.md`

Append one-liners for everything new this session:

```markdown
- YYYY-MM-DD — decision: <title> opened — <slug>
- YYYY-MM-DD — decision: <title> closed → <chosen option> — <slug>
- YYYY-MM-DD — task: <title> created — <slug>
- YYYY-MM-DD — task: <title> done — <slug>
- YYYY-MM-DD — feature: <title> added — <slug>
```

This file is the **aggregated** project log. Each decision and task also has its own log file at its own level.

### Step 4 — Update `log/node-map.js`

Never edit directly. Hand off to `node-map-edit.md` with the list of changes (nodes added, status updates, edges).

### Step 5 — Update typed memories

For each non-trivial reasoning step that future sessions need:

- **Decision-level fact** (e.g. evidence supporting an option) → write to `<decision>/brain/<slug>.md` and add a pointer to `<decision>/brain/MEMORY.md`.
- **Project-level fact** (constraint that spans decisions; non-obvious context behind the project) → write to `<project>/brain/<slug>.md` and add a pointer in `<project>/brain/session-summary.md` (the project brain has no MEMORY.md index; session-summary doubles as the index for project-level memory).
- **Team-level fact** (cross-project: positioning shift, shared convention change, market signal) → write to `<team>/brain/<slug>.md` and add a pointer to `<team>/brain/MEMORY.md`.

Each typed file uses the frontmatter described in `~/dubleslash/brain/instructions.md` (types: `user | feedback | project | reference | decision`).

### Step 6 — Archive completed tasks

Tasks marked `done` in their `task-brief.html` stay in place — no deletion, no move. The status field is enough; the brief is the historical record.

If an entire decision is resolved AND all its tasks are done, the decision folder can be archived to `<project>/decisions/_archived/<slug>/`. Note the archive in `<project>/log/decisions.md`.

---

## HTML template — project-plan.html

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{Project Title} — Project Plan</title>
  <style>
    :root { --bg:#fafafa; --fg:#111; --muted:#666; --accent:#0066cc; --border:#e5e5e5; }
    body { font-family: -apple-system, BlinkMacSystemFont, sans-serif; max-width: 760px; margin: 2rem auto; padding: 0 1.5rem; color: var(--fg); background: var(--bg); line-height: 1.55; }
    h1 { font-size: 1.8rem; margin: 0 0 .25rem; }
    h2 { font-size: 1.1rem; margin: 2rem 0 .5rem; border-bottom: 1px solid var(--border); padding-bottom: .25rem; }
    .meta { color: var(--muted); font-size: .9rem; margin-bottom: 1.5rem; }
    .actions { position: sticky; top: 0; background: var(--bg); padding: .5rem 0; }
    button { background: var(--accent); color: white; border: 0; padding: .4rem .8rem; border-radius: 4px; cursor: pointer; margin-right: .5rem; }
    ul { padding-left: 1.2rem; }
    .status { display: inline-block; padding: .15rem .5rem; border-radius: 3px; font-size: .8rem; background: #e8f0ff; color: var(--accent); }
  </style>
</head>
<body>
  <div class="actions">
    <button onclick="window.location='dubleslash://project/{slug}/feature/new'">Add feature</button>
  </div>
  <h1>{Project Title}</h1>
  <div class="meta">
    Team: {team} · Phase: {discover|define|develop|deliver} · Created: {YYYY-MM-DD} · Status: <span class="status">{status}</span>
  </div>

  <h2>Goal</h2>
  <p>{One paragraph — the why and the outcome.}</p>

  <h2>Scope</h2>
  <ul><li>{In-scope item}</li></ul>

  <h2>Out of scope</h2>
  <ul><li>{Out-of-scope item}</li></ul>

  <h2>Key decisions ahead</h2>
  <ul><li>{Decision the project will need to resolve}</li></ul>

  <h2>Success criteria</h2>
  <ul><li>{Measurable outcome}</li></ul>

  <script>/* placeholder — wired in a future Rust pass */</script>
</body>
</html>
```

## HTML template — feature-plans/<feature>.html

Same shell as `project-plan.html`. Sections: **Why this addition** (1 paragraph user-problem + product-fit), **Scope** (in/out), **Dependencies**, **Open questions**. Add a header link back to `../project-plan.html`. Status badge: `proposed | accepted | shipped | dropped`.

---

## Output rules

- After syncing, confirm in **one line**: "Session synced — 2 tasks moved to done, 1 new decision logged."
- No verbose summary. The files speak for themselves.
- When the user is mid-session and asks to update something, edit the smallest file possible — don't trigger full session sync unless they say "wrap up" / "sync".

---

## Don't

- Don't create more than one `project-plan.html` per project. If the user wants a major rewrite, edit in place.
- Don't move content from `links.md` into the HTML files — keep references as links, not copies.
- Don't put credentials in any HTML or in `links.md`. Credentials go only in `brain/credentials/<service>.json`.
- Don't write team-level facts into the project brain. Use `<team>/brain/`.
- Don't hand-edit `node-map.js` — always go through `node-map-edit.md`.
