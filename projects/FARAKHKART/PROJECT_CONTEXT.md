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

## Final MVP build baseline (2026-12-04)
See `MAP_BUILD_SPEC.md` for the executable specification under FK-MAP-BUILD-SPEC-004. This newer, explicit user-approved specification supersedes conflicting renderer instructions above for the geography prototype:
- Canonical vector polygons are the source of truth; raster is deterministically exported from them.
- World dimensions are 4096×2048 WU (2:1), shared across devices and displayed responsively.
- The primary map renderer is existing HTML Image + HTML/SVG overlays + CSS Transform. Do not migrate the world map to Canvas/WebGL.
- Four major continent polygons; 28–32% land; equator Y=1024 crosses both northern continents.
- Gameplay distance, route lengths, direction, and speed use canonical world units, not screen pixels.
- Rebuild corridors for the new geography; corridor validation remains the MVP movement constraint. Automatic point-in-polygon gameplay is not required.
- Version saves separately by schema and geometry; migrate known stable IDs and regenerate routes safely.
- No World Wrap, advanced Option C features, or production integration in the independent prototype round.
- Preserve Telegram WebApp, camera gestures, gameplay identity, stable island/location IDs, and unrelated systems.
- Claude and Grok must work independently in isolated prototype environments/branches; neither edits production `index.html` or the other's work.

The prior square-source file relationship and production source reconciliation remain unverified; this is not a prerequisite for the isolated prototype. Do not treat this specification as proof that any game implementation or test has already been completed.
