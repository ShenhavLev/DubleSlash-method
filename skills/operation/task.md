---
name: task
description: Creates and manages task briefs under a decision. Writes self-contained task-brief.html that both humans and hooks/agents can act on. Updates the brief and its status at the end of every session.
license: MIT
user-invokable: true
---

# task

Creates and maintains task briefs. Every task lives under a parent decision. The brief is the source of truth — hooks read it, humans read it, the parent decision log references it.

---

## When to use

- Work flows from a decision and needs to be tracked
- A concrete action needs a brief (assigned to human, AI, or both)
- A task changes status (started, done, blocked)
- End-of-session sync touches an active task

---

## Task layout

```
~/dubleslash/<team>/projects/<project>/decisions/<decision>/tasks/<task-slug>/
└── task-brief.html        ← self-contained HTML, machine-readable + human-readable
```

That's it. One file per task. Resources live in the parent decision's `brain/resources/`. Memory lives in the parent decision's `brain/MEMORY.md`.

---

## Step 1 — Identify parent

Every task belongs to a decision. If no decision folder exists yet for this work, run `decision.md` first to open one.

Parent: `~/dubleslash/<team>/projects/<project>/decisions/<decision-slug>/`

---

## Step 2 — Scaffold the task

1. Generate a slug: `<short-descriptor>` kebab-case.

2. Identify which method skills will be used. Browse `~/dubleslash/skills/method/<domain>/<phase>/` and list the relevant ones in the brief. Phase = the Double Diamond phase this task sits in (`discover | define | develop | deliver`).

3. Author `task-brief.html` from the template below with status `pending`. Real content from the conversation — not just headers.

4. Append to `<decision>/log/decision-log.md`:
   ```markdown
   ## YYYY-MM-DD
   - Task created: <title> — tasks/<slug>/.
   ```

5. If `<project>/log/node-map.js` exists, hand off to `node-map-edit.md` to add the task node.

6. If `Assigned to: AI` or `Assigned to: Both`, say so and offer to start now.

---

## Step 3 — Brief format rules (machine-readable)

The HTML must be parseable. These fields are required and live in the meta strip and `<section>` tags:

| Field | Where in HTML | Values |
|---|---|---|
| Status | `<span class="status {status}">` text + class | `pending | in-progress | done | blocked` |
| Phase | `<span class="phase">` | `discover | define | develop | deliver` |
| Assigned to | `<span class="assigned">` | `Human | AI | Both` |
| Goal | `<section id="goal">` | one paragraph |
| Inputs | `<section id="inputs">` `<ul>` | one bullet per input |
| Skills to use | `<section id="skills">` `<ul>` | absolute path + reason |
| Steps | `<section id="steps">` `<ol>` | numbered concrete steps |
| Done when | `<section id="done-when">` | verifiable definition |
| Notes | `<section class="notes">` | dated `<p>` per session |

When `Assigned to: AI` or `Both`, the brief is **executable**. An agent reading it should be able to start immediately with no clarifying questions. "What to do" must be actionable without external context.

---

## Step 4 — Executing a task (start of session)

1. Read `task-brief.html` fully.
2. Read every file/link in `Inputs`.
3. Load each method skill listed under "Skills to use".
4. Flip status to `in-progress` (update the brief's `<span class="status">` text and class) if not already.

---

## Step 5 — End of session (REQUIRED)

This skill must run at the end of every session that touched a task. Updating the brief is non-optional.

1. Append a dated `<p>` to `<section class="notes">` covering: what was done, what's blocked, what's next.

2. Update status:
   - `done` if the "Done when" condition is met
   - `blocked` if waiting on something external
   - `in-progress` otherwise

3. If status flipped to `done`, append to `<decision>/log/decision-log.md`:
   ```markdown
   - YYYY-MM-DD — Task done: <title>.
   ```

4. If status flipped to `done`, hand off to `node-map-edit.md` to flip the task node.

5. If `done` AND all tasks under this decision are also `done` AND the decision itself is closed, the next session-sync (`project.md`) is free to archive the decision folder.

---

## HTML template — task-brief.html

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{Task Title}</title>
  <style>
    :root { --bg:#fafafa; --fg:#111; --muted:#666; --accent:#0066cc; --border:#e5e5e5; --done:#0a7d2e; --blocked:#b34700; }
    body { font-family: -apple-system, BlinkMacSystemFont, sans-serif; max-width: 760px; margin: 2rem auto; padding: 0 1.5rem; color: var(--fg); background: var(--bg); line-height: 1.55; }
    h1 { font-size: 1.5rem; margin: 0 0 .25rem; }
    h2 { font-size: 1rem; margin: 1.6rem 0 .4rem; border-bottom: 1px solid var(--border); padding-bottom: .2rem; }
    .meta { color: var(--muted); font-size: .9rem; margin-bottom: 1.4rem; }
    .breadcrumb a { color: var(--muted); text-decoration: none; }
    .status, .phase, .assigned { display:inline-block; padding:.15rem .5rem; border-radius:3px; font-size:.8rem; margin-right: .35rem; }
    .status.pending     { background:#eee; color: var(--muted); }
    .status.in-progress { background:#e8f0ff; color: var(--accent); }
    .status.done        { background:#dcf0e3; color: var(--done); }
    .status.blocked     { background:#ffe9d6; color: var(--blocked); }
    .phase, .assigned   { background:#f4f4f4; color: var(--muted); }
    ul, ol { padding-left: 1.2rem; }
    .notes p { border-left: 2px solid var(--border); padding-left: .8rem; margin: .4rem 0; }
    .notes .date { color: var(--muted); font-size: .8rem; }
    button { background: var(--accent); color: white; border:0; padding:.4rem .8rem; border-radius:4px; cursor:pointer; margin-right:.5rem; }
    code { background:#f0f0f0; padding:.1rem .3rem; border-radius:3px; font-size:.85em; }
  </style>
</head>
<body>
  <div class="breadcrumb"><a href="../../brain/decision-plan.html">← {Decision}</a></div>
  <h1>{Task Title}</h1>
  <div class="meta">
    <span class="phase">{discover|define|develop|deliver}</span>
    <span class="status pending">pending</span>
    <span class="assigned">{Human|AI|Both}</span>
    · Created: {YYYY-MM-DD}
  </div>

  <section id="goal">
    <h2>Goal</h2>
    <p>{One paragraph. The why.}</p>
  </section>

  <section id="inputs">
    <h2>Inputs</h2>
    <ul><li>{file or link with brief description}</li></ul>
  </section>

  <section id="skills">
    <h2>Skills to use</h2>
    <ul>
      <li><code>~/dubleslash/skills/method/{domain}/{phase}/{skill}/SKILL.md</code> — {why}</li>
    </ul>
  </section>

  <section id="steps">
    <h2>Steps</h2>
    <ol><li>{Concrete, actionable step}</li></ol>
  </section>

  <section id="done-when">
    <h2>Done when</h2>
    <p>{Verifiable definition. An agent must be able to check this.}</p>
  </section>

  <section class="notes">
    <h2>Notes</h2>
    <p><span class="date">{YYYY-MM-DD}</span> — {one short paragraph of progress}</p>
  </section>

  <div>
    <button onclick="window.location='dubleslash://task/{slug}/done'">Mark done</button>
    <button onclick="window.location='dubleslash://task/{slug}/blocked'">Block</button>
  </div>
  <script>/* placeholder */</script>
</body>
</html>
```

---

## Output rules

- After scaffolding, state the result in one line: "Task created — <title> under <decision>."
- If AI-executable: add "Ready to start now — want me to?"
- After end-of-session sync, one line: "Task <slug> → <new status>. Notes appended."
- Voice: direct, expert, gets things done.

---

## Don't

- Don't skip the end-of-session update — even if nothing happened, append a one-line note saying so.
- Don't move execution logs into `MEMORY.md`. The brief is the canonical task record.
- Don't list method skills that aren't actually used in the task — keep "Skills to use" honest so future readers know what's relevant.
- Don't put resources in the task folder. Resources live in the parent decision's `brain/resources/`.
- Don't write a separate `brief.md` — the canonical task file is `task-brief.html` (the older `brief.md` pattern is retired).
