# codex-pets-2026-05-02

Custom Codex pets (spritesheet + manifest) plus the full hatch run artifacts for `MagicLamp`.

## Contents

- `pets/`
  - `magiclamp/` - `MagicLamp` (idle is lamp-only; active states show a classic blue genie connected to the lamp)
  - `blue-bro/` - `Blue Bro`
  - `moonman/` - `Moonman`
- `run-magiclamp/` - source prompts, decoded strips, extracted frames, QA output, and the finalized spritesheet used to package `MagicLamp`

## Install / Use

1. Pick a pet folder under `pets/` (for example `pets/magiclamp/`).
2. Copy that folder into your Codex pets directory:
   - Default location: `${CODEX_HOME:-$HOME/.codex}/pets/`
3. Restart Codex (or reload pets if your build supports it), then select the pet in the UI.

Each pet folder contains:
- `pet.json`
- `spritesheet.webp`

