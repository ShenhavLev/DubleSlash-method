---
name: decision
description: Manages the lifecycle of a decision. Scaffolds decisions/<slug>/, writes the decision-plan.html (ADR), manages resources and typed memories, closes decisions into the project log.
license: MIT
user-invokable: true
---

# decision — Decision Lifecycle

Handles everything around a decision — from opening to closing. A decision is anything where two or more real options were considered and one was chosen, with consequences.

---

## When to use

- User is about to choose between real options
- Something needs to be written down before acting on it
- A previous open question has been answered
- A disagreement is being resolved
- The user touches anything in `<decision>/brain/` or `<decision>/log/`

---

## Decision layout

```
~/dubleslash/<team>/projects/<project>/decisions/<slug>/
├── brain/
│   ├── decision-plan.html        ← ADR-style, HTML, self-contained
│   ├── resources/                ← artifacts: figma exports, screenshots, github refs, PDFs
│   └── MEMORY.md                 ← index of typed memory files in this folder
└── log/
    └── decision-log.md           ← append-only log of moves within this decision
```

Tasks under this decision live at `tasks/<task>/` (owned by `task.md`).

---

## Step 1 — Open a decision

Hand-off comes from `new-request.md` with the parent project confirmed.

1. Generate a slug — kebab-case, short, meaningful (e.g. `os-intercept-strategy`, `pricing-model`).

2. Scaffold the layout above. All empty unless noted.

3. Write `brain/decision-plan.html` from the template below. Status: `open`. Seed `Options`, `Question`, and any known evidence from the conversation.

4. Write `brain/MEMORY.md`:
   ```markdown
   # Memory — <decision title>
   <!-- Index of typed memory files in this directory. Add one bullet per file. -->
   ```

5. Write `log/decision-log.md`:
   ```markdown
   # Decision log — <decision title>

   ## YYYY-MM-DD
   - Decision opened. Initial framing in decision-plan.html.
   ```

6. Append to `<project>/log/decisions.md`:
   ```markdown
   - YYYY-MM-DD — decision: <title> opened — <slug>
   ```

7. If `<project>/log/node-map.js` exists, hand off to `node-map-edit.md` to add the decision node (`status: "open"`).

8. Name the next move to close it.

---

## Step 2 — Work the decision

As research or conversation clarifies the decision:

| Move | What to update |
|---|---|
| Add or refine an option | Edit `decision-plan.html` Options section. Log a one-liner to `decision-log.md`. |
| Add an artifact (figma export, screenshot, github link) | Drop the file into `brain/resources/` and reference it from `decision-plan.html` "Evidence & resources". Log it. |
| Discover a stable constraint or fact | Write a typed memory file (`metadata.type: project`) into `brain/` and add a pointer to `brain/MEMORY.md`. |
| Defer a sub-question to later | Write a typed memory file (`metadata.type: decision`, body says "deferred until <X>") and pointer it in `MEMORY.md`. |

Typed memory files follow the format in `~/dubleslash/brain/instructions.md`. Stable facts and deferred questions both live as memory — no separate `closets.md` / `drawers.md` files.

Every move gets a one-line entry in `log/decision-log.md`:

```markdown
## YYYY-MM-DD
- Added option C: <name>. <one-line reason>.
- Evidence added: resources/<file>. <what it shows>.
- Deferred: <sub-question>. <until what>.
```

---

## Step 3 — Close a decision

When the decision is made:

1. Update `brain/decision-plan.html`:
   - Set status badge to `decided`
   - Fill in the "Decision" section (chosen option, in one paragraph)
   - Fill in "Rationale" (why, in 2–3 sentences)
   - Fill in "Consequences" (what this rules out, what it enables)
   - Mark rejected options with `class="rejected"` (strike-through, kept visible — the rejection rationale matters)

2. Append final entry to `log/decision-log.md`:
   ```markdown
   ## YYYY-MM-DD
   - Decided: <chosen option>. Reason: <one sentence>. Consequences: <one sentence>.
   ```

3. Update the parent project's `log/decisions.md`. Replace the "opened" line OR append a new "closed" line — be consistent across the project:
   ```markdown
   - YYYY-MM-DD — decision: <title> closed → <chosen option> — <slug>
   ```

4. If the decision needs follow-up execution, hand off to `task.md` to scaffold tasks under `decisions/<slug>/tasks/`.

5. Hand off to `node-map-edit.md` to flip the node `status: "decided"`.

6. Confirm in one line: "Decision closed — <title> → <what was chosen>. Consequences logged."

---

## Archive

When a decision is fully resolved AND all its tasks are done, the project session-sync (`project.md` Step 6) may move it to `<project>/decisions/_archived/<slug>/`. The log and resources stay accessible — never delete.

If a decision was opened in error or becomes irrelevant before closing, hand off to `node-map-edit.md` to mark it `archived`, then move to `_archived/`. Note the archive in `<project>/log/decisions.md` and a final entry in `decision-log.md` explaining why.

---

## Merging two decisions

When two open decisions collapse into one (same question, different framings):

1. Pick a survivor slug.
2. Move all `resources/` files from the loser into the survivor's `brain/resources/`.
3. Concatenate the loser's `log/decision-log.md` chronologically into the survivor's log, with a header `## Merged from <loser-slug>`.
4. Move typed memory files from loser's `brain/` to survivor's `brain/` and rewrite the pointers in `MEMORY.md`.
5. Update `<project>/log/decisions.md`: mark the loser as "merged into <survivor>".
6. Hand off to `node-map-edit.md` to remove the loser node and add a `merged-into` edge.
7. Delete the loser folder. Yes, delete — it's been preserved inside the survivor.

---

## HTML template — decision-plan.html

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{Decision Title}</title>
  <style>
    :root { --bg:#fafafa; --fg:#111; --muted:#666; --accent:#0066cc; --border:#e5e5e5; --decided:#0a7d2e; }
    body { font-family: -apple-system, BlinkMacSystemFont, sans-serif; max-width: 760px; margin: 2rem auto; padding: 0 1.5rem; color: var(--fg); background: var(--bg); line-height: 1.55; }
    h1 { font-size: 1.6rem; margin: 0 0 .25rem; }
    h2 { font-size: 1.05rem; margin: 1.8rem 0 .4rem; border-bottom: 1px solid var(--border); padding-bottom: .2rem; }
    .meta { color: var(--muted); font-size: .9rem; margin-bottom: 1.5rem; }
    .breadcrumb a { color: var(--muted); text-decoration: none; }
    .option { border: 1px solid var(--border); border-radius: 6px; padding: .8rem 1rem; margin: .5rem 0; }
    .option.decided { border-color: var(--decided); background: #f0faf3; }
    .option.rejected { text-decoration: line-through; opacity: .55; }
    .status { display:inline-block; padding:.15rem .5rem; border-radius:3px; font-size:.8rem; background:#e8f0ff; color:var(--accent); }
    .status.decided { background:#dcf0e3; color:var(--decided); }
    button { background: var(--accent); color: white; border:0; padding:.4rem .8rem; border-radius:4px; cursor:pointer; margin-right:.5rem; }
  </style>
</head>
<body>
  <div class="breadcrumb"><a href="../../../brain/project-plan.html">← {Project}</a></div>
  <h1>{Decision Title}</h1>
  <div class="meta">
    Opened: {YYYY-MM-DD} · Phase: {discover|define|develop|deliver} · Status: <span class="status">{open|decided}</span>
  </div>

  <h2>Question</h2>
  <p>{What we're deciding, in one paragraph.}</p>

  <h2>Options</h2>
  <div class="option">
    <strong>{Option A name}</strong>
    <p>{Description.}</p>
    <p><em>Pros:</em> {…}</p>
    <p><em>Cons:</em> {…}</p>
  </div>

  <h2>Evidence & resources</h2>
  <ul><li><a href="resources/{file}">{file}</a> — {what it shows}</li></ul>

  <h2>Deferred / open sub-questions</h2>
  <ul><li>{Unresolved sub-question}</li></ul>

  <h2>Decision</h2>
  <p><em>Pending.</em></p>

  <h2>Rationale</h2>
  <p><em>Pending.</em></p>

  <h2>Consequences</h2>
  <p><em>Pending — what this rules out, what it enables.</em></p>

  <div>
    <button onclick="window.location='dubleslash://decision/{slug}/resolve'">Resolve</button>
    <button onclick="window.location='dubleslash://decision/{slug}/archive'">Archive</button>
  </div>
  <script>/* placeholder */</script>
</body>
</html>
```

---

## Output rules

- State the status change in one line: "Decision opened — <title>." or "Decision closed — <title> → <chosen>."
- Don't summarize what the user just said — act on it.
- Voice: direct, expert, friend/mentor.

---

## Don't

- Don't write the final decision into the log only — also update `decision-plan.html` so the HTML always reflects current state.
- Don't delete rejected options. Mark them `class="rejected"` — reading the rejections later is useful.
- Don't put credentials or secrets in `resources/`. They go in `<project>/brain/credentials/`.
- Don't keep separate `closets.md` / `drawers.md` — that pattern is retired. Use typed memory files indexed by `MEMORY.md`.
