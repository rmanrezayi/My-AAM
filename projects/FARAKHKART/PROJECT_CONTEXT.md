# FARAKHKART — Project Context

## Overview
FARAKHKART is an existing browser-based fantasy game. Current scope is **world geography and map generation only**.

## Geographic requirements
- Exactly four major continents:
  - one large northwestern continent
  - one large northeastern continent
  - one elongated north-south southwestern continent
  - one medium southeastern continent
- Global map aspect ratio: 2:1.
- Approximate land/ocean ratio: 30/70.
- Realistic asymmetric coasts; avoid rounded blobs.
- The equator crosses the two northern continents.
- Southern hemisphere contains only the two southern continents plus scattered islands.
- No lore labels, names, routes, ships, cities, UI, or gameplay markers unless explicitly requested.

## Technical constraints
- Preserve the current Canvas renderer initially.
- Preserve Canvas pan/zoom and Telegram WebApp integration.
- Do not migrate wholesale to PixiJS or Phaser without evidence and approval.
- Consider PixiJS only if justified by measured rendering needs.
- Rive may suit interactive UI animation; Spine skeletal 2D character/unit animation; Blender only if 3D assets are needed; Tiled for regional tile maps; Playwright for browser testing; TypeScript + Vite only when appropriate.
- Animation requirements (environment, UI, characters, units, buildings, cinematic) are not yet confirmed.
- Do not generate images for FARAKHKART unless the user explicitly changes this preference.

## Source-file caution
- A previously identified source was `FARAKHKART_WORLD_ONLY_v1.html`, described as a 3072×3072 square-canvas generator.
- The GitHub game repo is `rmanrezayi/FarakhKart`; root files previously observed included `README.md`, `assets/`, and `index.html` (~751 KB at that time).
- The old `world.html` was identified as obsolete and containing old lore/game UI; do not treat it as authoritative.
- Do not assume the world-only file and checked-in `index.html` are identical. Reconcile them and identify the active implementation before editing.
- A 4096×2048 (2:1) output/projection conversion must be planned carefully because the earlier source canvas was square; avoid accidental distortion.

## Workflow
- Read `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and `docs/ai/` in the game repository before making changes.
- Work on task branches; do not commit directly to `main`.
- Make minimal scoped changes, test, update project state and handoff, and open a PR.
- Do not merge without user approval.
