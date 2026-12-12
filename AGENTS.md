# AGENTS.md — sace-roadmap-game-development

Static Persian (RTL) roadmap site for game development with Godot. GitHub Pages, no build step.

## Structure

- `track.json` — **source of truth**; pages and docs are generated from it.
- `index.html`, `stages.html` — generated. Regenerate, never hand-edit.
- `assets/` — shared pathway chrome from `sace-roadmap-ai`; the workflow asserts
  `sace-pathway.css` and `sace-diag.js`. Never remove.

## Regenerate

```bash
python3 ../../.openclaw/tmp/build-track.py --spec track.json --out . \
  --assets-from ../ai-roadmap --force
```

## Rules

- `assets/fonts.css` before `assets/sace-pathway.css`.
- Every stage ends in a playable build; do not add a stage that ends in reading.
- Only CC0/CC-BY/permissive assets and fonts. Record the licence.
- No paid engine, no card requirement.
