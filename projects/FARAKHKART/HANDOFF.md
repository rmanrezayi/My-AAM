# FARAKHKART — Current Handoff

## Latest handoff — Grok
- **Task ID:** FK-MAP-001.2
- **Stage:** Restore Polygon Containment Validation
- **Agent:** Grok
- **Date:** 2026-12-04
- **Result:** Complete
- **Branch:** `prototype/fk-map-round1-grok`
- **Commit SHA:** `d182bf6c73cf698a415334998cd22159c6a0fd84`
- **Changed file:** `prototypes/map-round1-grok/world-geometry.js` only
- **Coordinates:** unchanged versus FK-MAP-001.1
- **main:** not modified. No merge. FK-MAP-002 not started.

### Tests (re-run on the fetched commit)
- `validateWorldGeometry().ok === true` for the real 4 continents and 8 islands
- Land ratio still 0.2957480549812317
- 18/18 fixtures matched: previous 16 plus containment in both argument orders
- `featuresOverlap` still flags edge crossings, vertex-edge contact, and collinear overlap, and now point-in-polygon both ways

### Not done
- Raster, renderer, routes, movement, save, FK-MAP-002, PR, merge

### Next
- Stop for review. Resume from `d182bf6c73cf698a415334998cd22159c6a0fd84`.

## Previous handoff

## Latest handoff — Grok
- **Task ID:** FK-MAP-001.1
- **Stage:** Validation Hardening
- **Agent:** Grok
- **Date:** 2026-12-04
- **Result:** Complete
- **Game repository:** `rmanrezayi/FarakhKart`
- **Branch:** `prototype/fk-map-round1-grok`
- **Commit SHA:** `35ebfcac592c13ba39c3a0fa2735ab70e3e95107`
- **Parent:** `0cf11ffbf84397407759d0d41103dc103d7c3862`
- **Changed file:** `prototypes/map-round1-grok/world-geometry.js` only
- **Coordinates:** unchanged. Rings compared equal to the FK-MAP-001 commit before push.
- **main:** not modified (`70b304c697ebf92f9432fa60c1889ada71c38869`). No merge.

### Canonical geometry (same 4 continents, 8 islands)
- Land ratio still 0.2957480549812317
- `continent_nw`: minY 232, maxY 1137, equator interior span 563.938574938575 WU (2 paired crossings)
- `continent_ne`: minY 231, maxY 1172, equator interior span 648.905172413793 WU (2 paired crossings)
- Both pass minY < 992, maxY > 1056, and summed interior span >= 100 WU
- `validateWorldGeometry().ok === true` after fetch of this commit

### Validator changes
- Rejects consecutive duplicate vertices, including a repeated closing vertex
- Rejects zero-length edges and zero-area rings
- Intersection uses orientation plus onSegment: proper crossings, vertex-on-edge contact, and collinear edge overlap
- Adjacent edges in one ring are not treated as intersections
- 180-degree reversals are rejected; an extra collinear vertex continuing forward is allowed
- No epsilon snapping and no geometry repair
- Equator crossings use half-open `yMin <= 1024 < yMax`; the 100 WU rule is the sum of interior spans

### Fixture tests executed (all matched expected accept/reject)
- Accept: plain polygon, forward collinear vertex, adjacent edges, disjoint polygons, equator through a vertex (exactly 2 crossings, span 100), summed spans (4 crossings, span 160)
- Reject: consecutive duplicate, repeated first vertex, zero-length edge, zero area, 180 reversal, bowtie, vertex-edge contact, collinear overlap, minY == 992, maxY == 1056

### Not done
- No coordinate edits, no raster, no FK-MAP-002
- No PR and no merge

### Next
- Stop. Wait for review. Do not start FK-MAP-002.
- Resume from commit `35ebfcac592c13ba39c3a0fa2735ab70e3e95107` on `prototype/fk-map-round1-grok`.

## Previous handoff

## Latest handoff — Grok
- **Task ID:** FK-MAP-001
- **Stage:** Create World Geometry
- **Agent:** Grok
- **Date:** 2026-12-04
- **Result:** Complete
- **Game repository:** `rmanrezayi/FarakhKart`
- **Branch:** `prototype/fk-map-round1-grok`
- **Commit SHA:** `0cf11ffbf84397407759d0d41103dc103d7c3862`
- **Parent:** `70b304c697ebf92f9432fa60c1889ada71c38869` (`main` was not modified; `main` still at that SHA)
- **Changed file:** `prototypes/map-round1-grok/world-geometry.js` only
- **Not changed:** `main`, `index.html`, production, raster, renderer, routes, movement, saves

### Geometry
- Plane: 4096×2048 world units, aspect exactly 2:1, equator Y=1024
- Continents (4): `continent_nw`, `continent_ne`, `continent_sw`, `continent_se`
- Islands (8, all southern): `island_s1` … `island_s8`
- Coordinates are `[x, y]` world units, not display pixels

### Tests executed (validator inside the same file, re-run on the fetched commit)
- `validateWorldGeometry().ok === true`
- Continent count 4; island count 8
- Unique ids; all points inside [0,4096]×[0,2048]
- Shoelace land area 2480914.5 WU²
- Land ratio **0.295748** (28–32% pass; target band)
- Equator interior span: NW 563.94 WU, NE 648.91 WU (both cross Y=1024)
- Southern continents and all islands have minimum Y > 1024
- No proper self-intersections; no edge/vertex/midpoint overlaps between polygons
- Areas (WU²): NW 642491, NE 775254.5, SW 383305.5, SE 452750.5; islands about 20.9k–36.3k each

### Not done
- Raster export, HTML/SVG renderer, corridors, movement, save/migration
- No PR opened and no merge

### Next
- FK-MAP-002 (suggested): deterministic 4096×2048 raster export from this polygon file, still only on `prototype/fk-map-round1-grok`
- Resume from commit `0cf11ffbf84397407759d0d41103dc103d7c3862`

## Previous handoff

## Latest handoff
- **Task ID:** FK-MAP-BUILD-SPEC-004
- **Stage:** Final MVP Map Build Specification
- **Preparing assistant:** ChatGPT
- **Next agents:** Claude and Grok, each implementing an independent playable prototype
- **Date:** 2026-12-04
- **Status:** Specification prepared and committed to the My-AAM feature branch; PR is pending.
- **Specification:** [MAP_BUILD_SPEC.md](MAP_BUILD_SPEC.md)

## Current confirmed baseline
- Project remains an existing browser-based fantasy game; approved focus is world geography/map generation.
- User-approved architecture is Option B: canonical vector polygons, deterministic raster export, existing HTML Image + HTML/SVG overlays + CSS Transform renderer.
- This explicit 2026-12-04 decision supersedes older Canvas-renderer wording in the game repository docs for the map prototype only. It does not imply a renderer migration in production.
- Canonical world is 4096×2048 WU, 2:1; exactly four major continent polygons; 28–32% land; equator Y=1024 crosses both northern continents.
- Gameplay geometry, distances, movement and routes use world units, independent of screen size.
- Corridor validation is sufficient for MVP; no automatic polygon land/water engine or World Wrap.
- Saves use schema and geometry versions with safe ID mapping and route regeneration.
- No polygon geography implementation or game code change is confirmed by this task.

## Last verified game source baseline
- Repository: `rmanrezayi/FarakhKart`, branch `main`.
- Previously audited commit: `70b304c697ebf92f9432fa60c1889ada71c38869`.
- Previously audited `index.html` blob: `7e2b93fbf9fcc18991ed6236917c8097ad23b198`.
- Prior audit found the main map renderer to be HTML image + HTML/SVG overlays + CSS transform; Canvas was not the main world renderer in the inspected source.
- Relationship between local `FARAKHKART_WORLD_ONLY_v1.html` and checked-in `index.html` remains unverified. Do not modify production source as part of prototype work.

## Completed in FK-MAP-BUILD-SPEC-004
- Consolidated architecture and coordinate contracts.
- Specified polygon data model, stable IDs, old-to-new coordinate mapping, ports/docks, WU-based movement and route rules.
- Specified corridor behavior, save versioning/migration, MVP scope, exclusions, measurable acceptance criteria and viewport matrix.
- Prepared independent start instructions for Claude and Grok.

## Tests and verification
- My-AAM and game-repository context documents were read from GitHub before preparing the spec.
- No game code was changed.
- No browser/runtime/game tests were run; this was a specification and documentation task.
- Acceptance criteria in the spec are requirements for the prototype, not tests already passed.

## Next exact actions
1. Review and merge the pending My-AAM PR only after coordinator approval.
2. Give Claude and Grok the same `MAP_BUILD_SPEC.md` and separate isolated prototype environments/branches.
3. Require each agent to return branch/commit, changed files, measured land ratio, geometry/raster alignment evidence, viewport results, route/movement tests, v2→v3 save migration results, known gaps, and next action.
4. Compare both prototypes against the same acceptance criteria; do not integrate into production until separately approved.

## Restrictions carried forward
- No direct commits to game `main`; no production `index.html` changes during prototype work.
- No shared branch or workspace between Claude and Grok; neither agent may modify the other's branch.
- No merge, destructive rewrite, deletion, or production integration without explicit user approval.
- Preserve existing gameplay, UI/assets, Telegram WebApp, camera/pan/zoom/clamp, and stable IDs.
- No Canvas/WebGL world-map migration, World Wrap, automatic land/water engine, advanced spatial index/LOD, full gameplay/save rewrite, or unapproved Option C expansion.
- Do not generate replacement images/art.

## My-AAM update status
The specification and this handoff are being proposed on branch `handoff/fk-map-build-spec-004`. They are not on `main` unless and until the PR is reviewed and merged.


## Historical handoff context retained
- The shared AI instruction/context system was added to `rmanrezayi/FarakhKart` in PR #1 and was confirmed merged into the game repository's `main`. That PR changed documentation/workflow context only; it did not change game code.
- Earlier handoff requested identifying the authoritative map source, comparing checked-in `index.html` with `FARAKHKART_WORLD_ONLY_v1.html`, and understanding the old coordinate/projection pipeline before any production edits.
- The relationship between those files remains unverified. The current task avoids that blocker by defining a standalone prototype contract; it does not claim the source reconciliation is complete.
- The previous instruction to preserve Canvas renderer is superseded for the primary world-map prototype by the explicit 2026-12-04 HTML/SVG/CSS decision recorded in this handoff and `DECISIONS.md`. Telegram integration and camera interactions remain preservation requirements.
