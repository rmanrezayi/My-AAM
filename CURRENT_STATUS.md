# Current Status

Initialized: 2026-12-03

## Shared AI memory repository
- Repository: `rmanrezayi/My-AAM`
- Repository URL: https://github.com/rmanrezayi/My-AAM
- Visibility: Private (the user reports that the repository was renamed; confirm visibility in GitHub settings if needed)
- Default branch: `main` (previously verified; recheck if repository settings change)
- Purpose: shared, manually maintained continuity context for ChatGPT, Claude, Gemini, and other AI assistants or agents
- Automatic chat syncing: Not configured. Do not imply conversations are automatically copied here.

## Active project
See `projects/FARAKHKART/PROJECT_CONTEXT.md` and `projects/FARAKHKART/HANDOFF.md`.

## General
- The user wants continuity across AI assistants and potentially different accounts.
- Prefer durable summaries and handoffs over full raw transcripts.

## FARAKHKART — 2026-12-04 update (FK-MAP-BUILD-SPEC-004)
- Final MVP map build specification drafted at `projects/FARAKHKART/MAP_BUILD_SPEC.md` on My-AAM branch `handoff/fk-map-build-spec-004`.
- Specification covers canonical vector geometry, deterministic 2:1 raster output, HTML/SVG/CSS renderer preservation, world-unit movement/routing, corridors, safe save migration, MVP, acceptance tests, and independent Claude/Grok prototype workflow.
- This new user-approved specification explicitly supersedes older Canvas-renderer guidance for the primary world-map prototype; it does not authorize production changes.
- No game source files changed and no game/browser tests were run in this stage.
- My-AAM update is pending PR review/merge; do not report it as merged or present on `main` yet.
- Immediate next step: review/merge the My-AAM PR, then launch Claude and Grok on separate isolated prototype branches using the same spec.
