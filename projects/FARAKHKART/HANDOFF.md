# FARAKHKART — Current Handoff

## Confirmed state
- The shared AI instruction/context system was added to `rmanrezayi/FarakhKart` in PR #1 and the user confirmed it was merged into `main`.
- PR #1 changed documentation/workflow context only; it did not change game code.
- Current focus remains geography only.
- No polygon geography implementation has been confirmed as completed.

## Immediate next task
1. Read `AGENTS.md`, `docs/ai/PROJECT_STATE.md`, `docs/ai/TASKS.md`, `docs/ai/DECISIONS.md`, and `docs/ai/HANDOFF.md` in `rmanrezayi/FarakhKart`.
2. Inspect root `index.html` and relevant assets to identify the active map-generation/rendering implementation.
3. Compare it with `FARAKHKART_WORLD_ONLY_v1.html`, if available in the current workspace or user-provided files.
4. Report which file is authoritative and how the coordinate system and projection work.
5. Propose a safe 2:1 conversion plan and polygon-landmass implementation plan.
6. Do not edit game code until source reconciliation and plan are reviewed/approved by the user.

## Preserve
Canvas renderer, pan/zoom, Telegram WebApp integration, and unrelated existing functionality.

## Avoid
Rebuilding from scratch; replacing the renderer without evidence and approval; unrelated UI, lore, gameplay, labels, cities, ships, routes, or markers; image generation unless user explicitly changes the instruction.

## Verification
Do not claim implementation or tests occurred unless they actually did.
