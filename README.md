# DubleSlash Method

Source of truth for the Duble//Slash operation + method skills installed under `~/dubleslash/skills/`.

This repo is fetched by the DubleSlash desktop app on launch. When the head commit SHA on `main` differs from the SHA cached locally at `~/dubleslash/.method-version`, the app downloads the tarball and merges it into the user's local skills tree (preserving user edits via mtime).

## Layout

```
skills/
  brain/instructions.md       Top-level operating instructions
  operation/                  Operation skills (dubleslash, new-request, project, decision, task, node-map-edit, skill-builder)
  method/<domain>/<phase>/    Domain method skills (21 domains × 4 DD phases)
```

## Updating the method

Push to `main`. The DubleSlash desktop app will pick up the change on the next launch (or via the in-app "Sync method now" action).

The app bundles a snapshot of this repo at build time (so it works offline on first launch). On every launch it then compares the bundled/cached commit SHA against `main` and merges in any newer files.
