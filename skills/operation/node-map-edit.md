---
name: node-map-edit
description: Safely add, update, or remove nodes and edges in a project's node-map.js visualization file. Load whenever the user creates/resolves/archives a decision or task, or asks to edit the map directly.
---

# node-map-edit

Each project has `~/dubleslash/<team>/projects/<project>/log/node-map.js`. It's the data backing a future graph visualizer. This file is the **only** place node-map data lives — do not duplicate elsewhere.

## File shape

The file exports a plain JS data object. Do not introduce framework imports or build steps — it must stay readable and editable by hand.

```js
// node-map.js — visualization data for {project title}
// Edited only via the node-map-edit operation skill.

export const nodeMap = {
  project: { slug: "{project-slug}", title: "{Project Title}" },
  nodes: [
    {
      id: "d-{decision-slug}",
      type: "decision",
      title: "{Decision Title}",
      status: "open",          // open | decided | archived
      created: "YYYY-MM-DD",
      path: "decisions/{decision-slug}/brain/decision-plan.html",
    },
    {
      id: "t-{task-slug}",
      type: "task",
      title: "{Task Title}",
      status: "pending",       // pending | in-progress | done | blocked
      phase: "discover",       // discover | define | develop | deliver
      created: "YYYY-MM-DD",
      path: "decisions/{decision-slug}/tasks/{task-slug}/task-brief.html",
    },
  ],
  edges: [
    // parent → child
    { from: "d-{decision-slug}", to: "t-{task-slug}" },
  ],
};
```

## Operations

| Op | What it changes |
|---|---|
| **Add node** | Append to `nodes` |
| **Add edge** | Append to `edges` (always `from` = parent, `to` = child) |
| **Update status** | Mutate the node's `status` field in place |
| **Mark archived** | Set `status: "archived"`. Do NOT remove the node — kept for history. |
| **Rename** | Update `title`; do NOT change `id` (breaks edges) |
| **Remove** | Only allowed for accidentally created nodes that have no log entries. Otherwise archive. |

## When to load this skill

- A new decision was just created (`decision.md` hands off)
- A new task was just created (`task.md` hands off)
- A decision was resolved (status `decided`)
- A task was marked done / blocked
- A node was archived or merged
- The user directly asks to edit the map

## How to edit safely

1. Read the file. Parse the literal — if it doesn't match the shape above, stop and ask the user before editing.
2. Apply the change as a minimal in-place edit. Preserve the header comment, key order, and trailing comma style.
3. Do not reformat existing nodes — only touch what you're changing.
4. Save and confirm by reading back the modified region.

If `node-map.js` doesn't exist yet, create it with the structure above and a single header comment, no nodes/edges. Subsequent operations append.

## Don't

- Don't add fields not listed above without asking — the visualizer (future work) depends on this shape.
- Don't remove archived nodes. The history matters.
- Don't manage two node-maps in one project. There's exactly one per project.
