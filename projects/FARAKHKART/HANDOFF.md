# FARAKHKART — WU adapter and save-migration checkpoint (2026-12-05)

- **Task:** versioned canonical World Unit (WU) adapter and explicit legacy snapshot migration.
- **Game repo:** `rmanrezayi/FarakhKart`.
- **Draft PR #7:** https://github.com/rmanrezayi/FarakhKart/pull/7
- **Branch:** `feature/versioned-world-coordinate-adapter-gpt`.
- **Latest head commit:** `e1f7f2458a6db5d52527141af558149109fbaea3`; based on the open PR #6 dependency branch at `c14a6d0f378e1c8a92fd9ec2c1bbc60070c00d38`.
- **Changed files in PR #7:** `.github/workflows/ai-context-check.yml`, inherited `index.html` / gameplay-regression changes from PR #6, plus new `scripts/world-coordinates.mjs`, `scripts/world-coordinates.test.mjs`, and `docs/ai/WORLD_COORDINATE_MIGRATION_AUDIT.md`. No new edits to production `index.html` were made in this task.
- **Adapter:** canonical plane 4096×2048 WU; normalized↔WU and percentage↔WU helpers; coordinate version 1; save schema version 3.
- **Critical source finding:** current `farakhkart_world_v2` snapshot stores `voyages[].routePct`, `voyages[].islandXPct/islandYPct`, and `infantry[].routePct`. Restore currently reads the voyage route and target percentages. The live game has different portrait/landscape island and dock layouts, and land-side island anchors are distinct from ship docks. Therefore a blanket 0–100% → WU conversion would be unsafe and would not preserve geography.
- **Migration boundary:** `migrateWorldSnapshotV2ToV3()` requires caller-supplied, reviewed point and stable-destination mapping functions. It preserves IDs, progress, unrelated percentage-valued fields and unknown fields; rejects unmapped/out-of-bounds data; does not mutate the source. It is not connected to localStorage or live restore yet.
- **Additional blockers confirmed:** the v2 snapshot does not record `currentMode`, so portrait/landscape source coordinates are ambiguous; PR #7 migration now requires separately verified `sourceMode` and rejects missing provenance. FK-MAP-021 has eight `island_arch_*` feature IDs but no `locations[]` or docks, while the live game has seven stable destination IDs (`golden_port`, `crystal_mine`, `emerald_city`, `jade_tower`, `volcano`, `turquoise_temple`, `east_isle`). Detailed inventory: `docs/ai/WORLD_COORDINATE_MIGRATION_AUDIT.md` on the game PR branch.
- **CI:** latest run https://github.com/rmanrezayi/FarakhKart/actions/runs/47480362258 passed. Existing gameplay suite: **6/6**. New WU/migration suite: **7/7**, including rejection of missing legacy source-mode provenance. Shared AI context validation passed.
- **PR status:** open, draft, currently reported mergeable by GitHub. Not merged. No main changes or production integration.
- **Not tested:** browser, Telegram WebView, physical devices, or actual user save migration. The tests validate pure conversion/migration logic with fixtures only.
- **Next exact action:** inspect the full set of stable gameplay location IDs and port/dock definitions against frozen FK-MAP-021, then build a reviewed ID-based migration table and real v2 fixture coverage. Do not activate v3 saves or switch live movement until canonical raster, geography alignment, and every critical port/dock mapping are verified.
- **Project guardrails:** FK-MAP-021 remains frozen; no aesthetic map edits. Preserve existing HTML image + HTML/SVG overlays + CSS Transform renderer. No direct commits to game `main`, no merge, and no production integration without explicit user approval.

---

# FARAKHKART — FK-MAP-018 Checkpoint (technical repair; visual review pending)

- **Task ID:** FK-MAP-018
- **Executor:** ChatGPT GPT-6
- **Status:** Geometry repair committed and independently checked; awaiting Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-018-gpt`, based on `prototype/fk-map-017-gpt`.
- Latest JS commit: `b64b5975702742b8992be1b12c601c94c525ad2b`.
- Latest SVG commit: `7b57d2ba6c8cbef2ff41a96b70dd6ced15ac1af0`.
- Changed files only: `prototypes/map-round1-grok/world-geometry-v2.js`, `prototypes/map-round1-grok/world-geometry-v2-preview.svg`.
- Only `continent_se` changed relative to FK-MAP-017; other three continents and all eight islands are coordinate-preserved.
- No changes to game `main`, production files, `index.html`, renderer, or gameplay integration. No PR or merge.

## Repair intent
- Fixed the lower western cape contour that had a thin neck and bulbous tip.
- Shifted the cape tip eastward, broadened the cape attachment, and routed the shoreline to avoid the previous crossing.
- Preserved the upper shoulder and broad northwest-facing bay mouth.

## Independent geometry checks
- 12 features: 4 continents + 8 islands.
- Land ratio: **28.0833%**, within the 28–32% requirement.
- No self-intersections, feature overlaps, or out-of-bounds vertices detected across all 12 features.
- SVG/JS polygon coordinate parity: all 12 features match exactly.
- All other features except `continent_se` match FK-MAP-017 exactly.
- Compare against FK-MAP-017: ahead 6, behind 0; only the JS geometry and SVG preview files changed.
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have NOT been run.

## Next
- Gemini should compare FK-MAP-018 directly against FK-MAP-017 and review the lower western cape for a short, broad, blunt shape without a pinched neck or bulbous knob; confirm the west tip shifted east/northeast and the lower edge broadened; confirm the upper shoulder and broad NW bay mouth remain intact; confirm medium scale and preservation of the other three continents and eight islands.
- Verdict requested: APPROVED / NEEDS REVISION. Do not freeze the southeast coast or proceed to island-arc refinement until visual approval.

Preview: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-018-gpt/prototypes/map-round1-grok/world-geometry-v2-preview.svg

Geometry source: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-018-gpt/prototypes/map-round1-grok/world-geometry-v2.js

---

# FARAKHKART — FK-MAP-017 Checkpoint

- **Task ID:** FK-MAP-017
- **Executor:** ChatGPT GPT-6
- **Status:** Southeast northwest-coast revision committed; awaiting Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-017-gpt`, based on `prototype/fk-map-016-gpt`.
- Geometry JS commit: `fabe0fb740cf8782457a1835fee286da6a6764f4`.
- SVG preview commit: `f3e412ed80d37cf2bc55208ea4aba3a94b37fc55`.
- Changed files only: `prototypes/map-round1-grok/world-geometry-v2.js`, `prototypes/map-round1-grok/world-geometry-v2-preview.svg`.
- Only `continent_se` changed relative to FK-MAP-016; the other three continents and all eight islands are coordinate-preserved.
- No game `main`, production, `index.html`, or gameplay integration changes. No PR or merge.

## Revision intent
- Removed the former narrow upper hook/spur and replaced it with a short, east-shifted upper shoulder.
- Reshaped the northwest-facing bay into a wider, continuous concave arc that penetrates east/southeast into the southeast continent.
- Retained a broad, blunt lower western cape.
- Eastern and southern outer coastline preserved; overall scale remains medium.

## Independent geometry checks
- 12 features total: 4 continents + 8 islands.
- Land ratio: **28.0906%**, within the 28–32% requirement.
- No self-intersections or feature overlaps detected across all 12 features.
- All coordinates within 4096×2048 bounds.
- Only changed feature relative to FK-MAP-016: `continent_se`.
- SVG/JS polygon coordinate parity: all 12 match exactly.
- Branch compare against FK-MAP-016: ahead 2, behind 0; exactly the JS geometry and SVG preview files changed.
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have NOT been run.

## Next
- Gemini to review whether the upper hook is truly eliminated, the upper shoulder reads broad/blunt, the bay is deep and broad with a northwest-facing opening, the lower cape remains blunt, and scale/other features are preserved.
- If approved, freeze the continent silhouettes and move to the separate island-arc refinement. If rejected, revise only the SE northwest coast.

---

# FARAKHKART — FK-MAP-016 Checkpoint

- **Task ID:** FK-MAP-016
- **Executor:** ChatGPT GPT-6
- **Status:** Southeast northwest-coast redesign committed; awaiting Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-016-gpt`, based on `prototype/fk-map-015-gpt`.
- Geometry JS latest commit: `cc5c290d549f478a7549830e6226fca8eb8425d7`.
- SVG preview latest commit: `dd4a5a0eb3de64890cd48b148d0773397854e98b`.
- Changed files only: `prototypes/map-round1-grok/world-geometry-v2.js`, `prototypes/map-round1-grok/world-geometry-v2-preview.svg`.
- Only `continent_se` changed relative to FK-MAP-013; other three continents and all eight islands are coordinate-preserved.
- No game `main`, production, `index.html`, or gameplay integration changes. No PR or merge.

## Revision intent
- Removed the former upper hook/spur and replaced it with a short, broad shoulder.
- Retained a broad lower western cape.
- Replaced the narrow notch with a much deeper, broad concave shoreline arc extending east/southeast into the continent, with a diagonal northwest-facing mouth.
- Eastern and southern outer coast and overall continent scale remain unchanged.

## Independent checks
- 4 continents / 8 islands.
- Land ratio: **28.0000%** (28.0000389%), narrowly within the 28–32% requirement.
- No self-intersections or feature overlaps detected across all 12 features.
- All coordinates within 4096×2048 bounds.
- Only changed continent relative to FK-MAP-013: `continent_se`.
- SVG/JS polygon coordinate parity: all 12 match exactly.
- Compare against FK-MAP-013: ahead 7, behind 0; changed files: prototypes/map-round1-grok/world-geometry-v2-preview.svg, prototypes/map-round1-grok/world-geometry-v2.js.
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have NOT been run.

## Next
- Gemini to review the upper hook removal, broad upper shoulder, deep inward bay, diagonal NW-facing mouth, scale, and preservation of other features.
- Only if approved freeze southern continent silhouettes and proceed to island-arc refinement. Otherwise revise only the requested SE NW coast.

---

# FARAKHKART — FK-MAP-016 Checkpoint

- **Task ID:** FK-MAP-016
- **Executor:** ChatGPT GPT-6
- **Status:** Southeast northwest-coast redesign committed; awaiting Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-016-gpt`, based on `prototype/fk-map-015-gpt`.
- Geometry JS commit: `9dbc456d989c7caee8df60186aa3ff3edeb277f9`.
- SVG preview commit: `8322f61337b74a8598cadc500338fdc2fc41b448`.
- Changed files only: `prototypes/map-round1-grok/world-geometry-v2.js`, `prototypes/map-round1-grok/world-geometry-v2-preview.svg`.
- Only `continent_se` changed relative to FK-MAP-013; other three continents and all eight islands are coordinate-preserved.
- No game `main`, production, `index.html`, or gameplay integration changes. No PR or merge.

## Revision intent
- Remove the upper hook/spur entirely and replace it with a short, broad shoulder.
- Retain the already broad lower western cape.
- Carve a substantially deeper and wider concave shoreline arc east/southeast into the continent, producing a diagonal northwest-facing bay mouth rather than a narrow west/southwest slit.
- Keep eastern and southern outer coast and overall continent scale unchanged.

## Independent checks
- 4 continents / 8 islands.
- Land ratio: **28.0872%**, within 28–32%.
- No self-intersections or feature overlaps detected across all 12 features.
- All coordinates within 4096×2048 bounds.
- Only changed continent relative to FK-MAP-013: `continent_se`.
- SVG/JS polygon coordinate parity: all 12 match exactly.
- Compare against FK-MAP-015: ahead 2, behind 0; changed files: .
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have NOT been run.

## Next
- Gemini to review the upper hook removal, broad upper shoulder, deep inward bay, diagonal NW-facing mouth, scale, and preservation of other features.
- Only if approved freeze southern continent silhouettes and proceed to island-arc refinement. Otherwise revise only the requested SE NW coast.

---

# FARAKHKART — FK-MAP-015 Checkpoint

- **Task ID:** FK-MAP-015
- **Executor:** ChatGPT GPT-6
- **Status:** Southeast northwest-coast bay revision committed; awaiting Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-015-gpt`, based on `prototype/fk-map-013-gpt`.
- Latest geometry JS commit: `06c72fc064775932644a923fc2dab827667652fc`.
- SVG preview commit: `623f802e7b74cc9b0a79bb66b6b8bca8f741cecf`.
- Changed files only: `prototypes/map-round1-grok/world-geometry-v2.js`, `prototypes/map-round1-grok/world-geometry-v2-preview.svg`.
- Only `continent_se` changed relative to FK-MAP-013; both northern continents, southwest continent, and all eight islands are coordinate-preserved.
- No changes to game `main`, production files, `index.html`, or gameplay integration. No PR or merge created.

## Changes
- Removed the tiny needle-like northwest spur.
- Retained a short, broad lower western cape and a blunter upper shoulder.
- Replaced the nearly straight west coast with a pronounced concave arc that pushes east into the southeast landmass; the bay mouth runs diagonally northwest rather than horizontally west.
- Kept the southeast continent's eastern and southern coasts unchanged.

## Independent geometry checks
- 4 continents / 8 islands (12 total features).
- Land ratio: **28.0872%**, within 28–32%.
- No self-intersections or feature overlaps detected across all 12 features.
- All coordinates within 4096×2048 bounds.
- Only changed feature: `continent_se`.
- SVG/JS parity: all 12 polygon point lists match exactly.
- Branch compare against FK-MAP-013: ahead 3, behind 0; changed files: prototypes/map-round1-grok/world-geometry-v2-preview.svg, prototypes/map-round1-grok/world-geometry-v2.js.
- These are independent coordinate checks, not built-in fixtures, browser rendering, raster export, viewport, or gameplay tests.

## Pending / next
1. Gemini visually reviews FK-MAP-015 against FK-MAP-013, focusing on removal of the small upper spur, a real deep inward bay, broad blunt endpoints, and a northwest-facing diagonal mouth.
2. Confirm all other continents and eight islands remain visually unchanged.
3. If approved, freeze southern continent silhouettes and move to the separate island-arc refinement stage. If rejected, make only the specifically requested northwest-coast correction.

## Tests not run
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have not been run or verified.

---

# FK-MAP-014 — Restore the southeast northwest-facing bay

- Status: geometry revision committed; awaiting Gemini visual review.
- Game branch: `prototype/fk-map-014-gpt`, based on `prototype/fk-map-013-gpt`.
- Scope: only the west/northwest coastline of `continent_se` changed relative to FK-MAP-013. The other three continents and all eight islands are coordinate-preserved.
- Geometry version remains 2; JS taskId is `FK-MAP-014`.
- Review-driven intent: remove the residual needle-like upper spur, preserve the short/blunt lower cape, create a genuine broad crescent indentation that pushes east/southeast into the continent, and retain an asymmetric northwest-facing mouth. Both bay lips are deliberately broad rather than pointed.
- Commits:
  - JS: `54c8cc4e04dfa1a7ad378ff4c1fa1abc434d8690`
  - SVG: `11978547b3edd536ba57202308b50d22e1216854`
- Independent coordinate checks:
  - 12 features total: 4 continents + 8 islands.
  - Land ratio: **28.00084%**, within the 28–32% target, but extremely close to the lower bound. Any further bay deepening must account for this constraint.
  - No self-intersections or feature overlaps detected.
  - All coordinates within 4096×2048 bounds.
  - JS/SVG coordinate parity confirmed for all 12 features.
  - Changed-feature comparison against FK-MAP-013: only `continent_se`.
  - Game branch compare should be checked against FK-MAP-013 before review handoff; no main/production changes.
- Not run: built-in fixture suite, browser rendering, raster export, viewport checks, gameplay integration.
- Review gate: send the actual SVG to Gemini. Do not freeze the southeast coast or proceed to island-arc refinement until approved.
- No PR, merge, production integration, or main-branch changes.

Preview: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-014-gpt/prototypes/map-round1-grok/world-geometry-v2-preview.svg

Geometry source: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-014-gpt/prototypes/map-round1-grok/world-geometry-v2.js

---

# FK-MAP-013 — Southeast northwest bay rework

- Status: geometry revision committed; awaiting Gemini visual review.
- Game branch: `prototype/fk-map-013-gpt`, based on `prototype/fk-map-012-gpt`.
- Scope: only the west/northwest coastline of `continent_se` is redesigned; no other feature geometry was changed relative to FK-MAP-011.
- Geometry version remains 2; JS taskId is `FK-MAP-013`.
- Review-driven intent: eliminate both long needle-like westward prongs, use short/blunt broad cape transitions, and shift the upper shoulder east of the lower cape so the bay mouth faces northwest diagonally rather than horizontally west. Keep the southeast continent medium-sized.
- The canonical JS was reconstructed from the known-good FK-MAP-011 source before applying the new southeast ring; this also avoids carrying forward a malformed continent-segment representation returned in the FK-MAP-012 JS fetch.
- Commits:
  - JS: `22fb9969290d50781694478b7923ad1b10561e61`
  - SVG: `3499191eac8d170c538f3cd1a491baaddd5e819f`
- Independent coordinate checks:
  - 12 features total: 4 continents + 8 islands.
  - Land ratio: **28.1366%**, within the 28–32% target.
  - No self-intersections or feature overlaps detected.
  - All coordinates within 4096×2048 bounds.
  - JS/SVG coordinate parity confirmed for all 12 features.
  - Changed-feature comparison against FK-MAP-011: only `continent_se`.
  - Game branch compare against FK-MAP-012: ahead 2, behind 0; exactly the JS geometry and SVG preview files changed.
- Not run: built-in fixture suite, browser rendering, raster export, viewport checks, gameplay integration.
- Review gate: send the actual SVG to Gemini. Do not freeze the southeast coast or proceed to island-arc refinement until approved.
- No PR, merge, production integration, or main-branch changes.

Preview: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-013-gpt/prototypes/map-round1-grok/world-geometry-v2-preview.svg

Geometry source: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-013-gpt/prototypes/map-round1-grok/world-geometry-v2.js

---

# FK-MAP-012 — Open northwest bay revision

- Status: geometry prototype checkpoint; awaiting Gemini visual review.
- Game branch: `prototype/fk-map-012-gpt`, based on `prototype/fk-map-011-gpt`.
- Scope: only the `continent_se` ring changed in the JS geometry and SVG preview.
- Geometry version remains 2; JS taskId is `FK-MAP-012`.
- Revision intent: remove the thin hooked upper prong, replace the two bay lips with broad short capes, and open a wider northwest-facing crescent bay with a smoother inward curve. The southeast continent remains medium in overall scale.
- Coordinate preservation: northwest continent, northeast continent, southwest continent, and all 8 southern islands are unchanged from FK-MAP-011.
- Commits:
  - JS: `bb567fdd907605403d70e04fba6108ec62efc2f8`
  - SVG: `711d1aeb526a51986295aa023782567356bc9327`
- Independent checks:
  - 12 features total: 4 continents + 8 islands.
  - Land ratio: **28.0092%**, within the 28–32% target but close to the lower bound.
  - No self-intersections or feature overlaps detected.
  - All coordinates within 4096×2048 bounds.
  - JS/SVG coordinate parity confirmed.
  - Only `continent_se` differs from FK-MAP-011.
- Not run: built-in fixtures, browser rendering, raster export, viewport checks, gameplay integration.
- Review gate: send the actual SVG to Gemini. Do not start island-arc refinement until approved.
- No PR, merge, production integration, or main-branch changes.

Preview: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-012-gpt/prototypes/map-round1-grok/world-geometry-v2-preview.svg

---

# FK-MAP-011 — Southeast northwest bay revision

- Status: geometry prototype checkpoint; awaiting independent Gemini visual review.
- Game branch: `prototype/fk-map-011-gpt`, based on `prototype/fk-map-010-gpt`.
- Scope: only `continent_se` ring changed in:
  - `prototypes/map-round1-grok/world-geometry-v2.js`
  - `prototypes/map-round1-grok/world-geometry-v2-preview.svg`
- Geometry version remains 2; JS taskId is `FK-MAP-011`.
- Revision intent: widen the northwest bay mouth, replace needle-like upper/lower tips with shorter rounded capes, and push the inner crescent farther east/southeast to interrupt the convex western coastline. The southeast continent's overall scale remains medium.
- Coordinate preservation: northwest continent, northeast continent, southwest continent, and all 8 southern islands are unchanged from FK-MAP-010.
- Commits:
  - JS: `5d7f3c1767b6e844ddb0c02eb0a0ed940e7daaee`
  - SVG: `e77dfb112af321ff7b4437b4d90281a2625e1bc8`
- Independent checks performed after constructing the candidate:
  - 12 features total: 4 continents + 8 islands.
  - Land ratio: **28.0601%**, within the 28–32% target.
  - No self-intersections or feature overlaps detected.
  - All coordinates within 4096×2048 bounds.
  - JS/SVG coordinate parity confirmed.
  - Only `continent_se` differs from FK-MAP-010.
- Not run: built-in fixture suite, browser rendering, raster export, viewport checks, gameplay integration.
- Review gate: send the actual SVG preview to Gemini and wait for APPROVED / NEEDS REVISION. Do not start southern island-arc refinement until this bay is approved.
- No PR, merge, production integration, or main-branch changes.

Preview: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-011-gpt/prototypes/map-round1-grok/world-geometry-v2-preview.svg

---

# FARAKHKART — FK-MAP-010 Checkpoint

- **Task ID:** FK-MAP-010
- **Executor:** ChatGPT GPT-6
- **Status:** Focused southeast northwest-bay correction committed; awaiting Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-010-gpt`
- Base: `prototype/fk-map-009-gpt`.
- Latest JS commit: `902f4bd16dc1d767ba01ae94b55f9bd9b1993f3d`.
- Latest SVG commit: `18bf673fccea3ce634c11b11b9ccc3dcea704666`.
- Changed files only:
  - `prototypes/map-round1-grok/world-geometry-v2.js`
  - `prototypes/map-round1-grok/world-geometry-v2-preview.svg`
- JS taskId is FK-MAP-010; geometryVersion remains 2.
- Only `continent_se` ring changed relative to FK-MAP-009. Both northern continents, southwest continent, and all eight islands are coordinate-preserved.
- Game `main`, v1 geometry, `index.html`, and production files untouched. No PR or merge created.

## Gemini feedback on FK-MAP-009
- Gemini confirmed the southeast continent's scale was preserved and all other continent/island geometry remained unchanged.
- The bay had become deeper, but its mouth remained narrow and fork-like, with sharp beak-like projections and a V-shaped inner end. Gemini did not approve freezing the four continent silhouettes.

## Changes in FK-MAP-010
- Reworked only the northwest-facing coast of the southeast continent.
- Removed the narrow fork/claw contour and replaced it with a continuous, broad asymmetric crescent-shaped indentation.
- Shortened and softened the former pointed returns; the bay now opens across a wider northwest-facing mouth.
- SVG preview synchronized with the canonical JS ring.

## Independent geometry checks
- 4 continents / 8 islands retained (12 total features).
- Land ratio: **28.02695%**, within the required 28–32% range, with a narrow margin above the lower bound.
- No self-intersections or feature overlaps detected across all 12 features.
- SVG/JS parity verified for all 12 polygon point lists.
- Changed-feature comparison against FK-MAP-009: only `continent_se`.
- Game branch compare against FK-MAP-009: ahead 6, behind 0; exactly the two v2 geometry/preview files changed (multiple sequential commits were used to keep file updates isolated).
- These are independent coordinate calculations, not a run of the built-in fixture suite or browser/runtime.

## Pending / next
1. Gemini visually reviews FK-MAP-010, focusing on whether the bay now reads as a broad, open crescent with no claw-like prongs or sharp V-shaped termination.
2. Confirm both northern continents, the southwest continent, and all eight islands remain visually unchanged.
3. If approved, freeze the four continent silhouettes for this stage and proceed to a separately scoped southern island-arc refinement. If not, make only the specific remaining southeast-coast correction.

## Tests not run
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have not been run or verified.

---

# FARAKHKART — FK-MAP-009 Checkpoint

- **Task ID:** FK-MAP-009
- **Executor:** ChatGPT GPT-6
- **Status:** Focused southeast northwest-bay correction committed; awaiting Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-009-gpt`
- Base: `prototype/fk-map-008-gpt`.
- JS commit: `786711cb4b9366680d5431c45197be0d72aa209a`.
- SVG commit: `3be817ecb58a3e6dfd6393b957e8eab55641a550`.
- Changed files only:
  - `prototypes/map-round1-grok/world-geometry-v2.js`
  - `prototypes/map-round1-grok/world-geometry-v2-preview.svg`
- JS taskId is FK-MAP-009; geometryVersion remains 2.
- Only `continent_se` ring changed relative to FK-MAP-008. Both northern continents, southwest continent, and all eight islands are byte-for-byte coordinate-preserved.
- Game `main`, v1 geometry, `index.html`, and production files untouched. No PR or merge created.

## Changes
- Replaced the narrow V-shaped northwest notch and west-pointing beak-like return with a broader, deeper, asymmetric crescent-shaped bay.
- Bay now pushes farther east into the southeast continent, interrupting its formerly convex western silhouette.
- SVG preview synchronized with the canonical JS ring.

## Independent geometry checks
- 4 continents / 8 islands retained (12 total features).
- Land ratio: **28.0539%**, within the required 28–32% range.
- No self-intersections or feature overlaps detected across all 12 features.
- SVG/JS parity verified for all 12 polygon point lists.
- Branch compare against FK-MAP-008: ahead 2, behind 0; exactly the two v2 geometry/preview files changed.
- These are independent coordinate calculations, not a run of the built-in fixture suite or browser/runtime.

## Pending / next
1. Gemini visually reviews FK-MAP-009, focusing on whether the southeast northwest bay reads as broad, deep and crescent-shaped, with no sharp V notch or beak.
2. Confirm both northern continents, the southwest continent and all eight islands remain visually unchanged.
3. If approved, freeze southern continent silhouettes and proceed to the next separately scoped stage.

## Tests not run
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have not been run or verified.

---

# FARAKHKART — FK-MAP-008 Checkpoint

- **Task ID:** FK-MAP-008
- **Executor:** ChatGPT GPT-6
- **Status:** Southern geometry correction committed; awaiting Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-008-gpt`
- Base: FK-MAP-007 branch head `bff76b7fe65ba67799bcb08651994079742bf52e`.
- Latest JS commit: `6b9e0cdc249edff022416cd9100dd64d17be2401`.
- Latest SVG commit: `6f7a56b2ebcf5e99b53e41925162468a301d7973`.
- Changed files only:
  - `prototypes/map-round1-grok/world-geometry-v2.js`
  - `prototypes/map-round1-grok/world-geometry-v2-preview.svg`
- JS taskId is FK-MAP-008; geometryVersion remains 2.
- North continent rings and all eight island rings were preserved from FK-MAP-007.
- Game `main`, v1 geometry, `index.html`, and production files untouched. No PR or merge created.

## Changes
- Southwest continent: applied a progressive eastward shear from north to south (about 175 WU of relative shift across its north-south extent) and mild asymmetric widening through the former waist. The intended effect is a genuinely diagonal, less hourglass-like landmass; visual acceptance is pending.
- Southeast continent: removed the small beak-like return contour and replaced it with a wider, deeper concave crescent-shaped northwest-facing bay.
- SVG preview synchronized with canonical JS rings.

## Independent geometry checks
- 4 continents / 8 islands retained.
- Land ratio: **28.2019%**, within the required 28–32% range.
- No self-intersections or feature overlaps detected across all 12 features.
- SVG/JS parity verified for all 12 polygon point lists.
- Southwest bounding box: 520 × 760 WU; north-south extent remains longer, with a clear progressive eastward shear.
- Branch compare against FK-MAP-007: ahead 6, behind 0; exactly the two v2 geometry/preview files changed.
- These are independent coordinate calculations, not a run of the built-in fixture suite or browser/runtime.

## Pending / next
1. Gemini visually reviews FK-MAP-008, focusing on whether the southwest is now truly diagonal rather than a vertical peanut/hourglass, and whether the southeast northwest bay reads as a broad, deep crescent without a beak.
2. Confirm north silhouettes and islands remain unchanged.
3. If approved, proceed to a separate southern island-arc refinement stage. If not, make only the specific contour correction required by review.

## Tests not run
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have not been run or verified.

---

# FARAKHKART — FK-MAP-007 Checkpoint

- **Task ID:** FK-MAP-007
- **Executor:** ChatGPT GPT-6
- **Status:** Southern silhouette pass committed; awaiting independent Gemini visual review.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-007-gpt`
- Base: FK-MAP-006 branch head `dab3749cab6e1445d5bd6a3ffabc44bc2f07da42`.
- Latest JS commit: `fc9ae7034c60d4a4083b12bdf23eaa7b99e653f1`
- Latest SVG commit: `bff76b7fe65ba67799bcb08651994079742bf52e`
- Changed files only:
  - `prototypes/map-round1-grok/world-geometry-v2.js`
  - `prototypes/map-round1-grok/world-geometry-v2-preview.svg`
- JS taskId is FK-MAP-007; geometryVersion remains 2.
- North silhouettes and all eight islands were preserved from FK-MAP-006.
- Gemini's FK-MAP-006 review approved the northern silhouettes for this stage; the remaining NW upper dome convexity was deemed non-blocking.
- Game `main`, v1 geometry, `index.html`, and production files untouched. No PR or merge created.

## Changes
- Southwest continent: introduced a diagonal lean and narrowed its middle into a distinct strategic isthmus while retaining its north-south elongated form.
- Southeast continent: reshaped the northwest-facing coast into a concave inlet/bay.
- SVG preview synchronized with the canonical JS rings.

## Independent geometry checks
- 4 continents / 8 islands retained.
- Land ratio: **28.0868%**, within the required 28–32% range.
- No self-intersections or feature overlaps detected across all 12 features.
- SVG/JS parity verified for all 12 polygon point lists.
- Southwest bounding box: 437 × 760 WU; north-south elongation ratio 1.739 (passes the existing >1.4 design check).
- Southeast remains smaller than both northern continent bounding boxes (passes existing medium-continent design check).
- Branch compare against FK-MAP-006: ahead 12, behind 0; exactly the two v2 geometry/preview files changed.
- These are independent coordinate calculations, not a run of the built-in fixture suite or browser/runtime.

## Pending / next
1. Gemini visually reviews FK-MAP-007, focusing only on the southwest diagonal/isthmus and southeast northwest-facing bay; also confirm north remains visually unchanged.
2. If approved, proceed to a separate island-arc refinement stage. If review finds a clear geometry defect, make a narrowly scoped correction.
3. Do not modify production files, v1, `index.html`, northern silhouettes, or islands during this checkpoint.

## Tests not run
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration have not been run or verified.

---

# FARAKHKART — FK-MAP-006 Checkpoint

- **Task ID:** FK-MAP-006
- **Executor:** ChatGPT GPT-6
- **Status:** Northern geometry refinement visually approved by Gemini; superseded by FK-MAP-007.
- **Date:** 2026-12-04

## Game repository
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-006-gpt`
- Base: `prototype/fk-map-005-gpt` at `c8e0abc72628c2ed375d82cd2e1895ee054bddcc`
- Geometry JS commit: `75d3ebd1f50848dab0d794b52fc48519f996c89e`
- SVG preview commit: `dab3749cab6e1445d5bd6a3ffabc44bc2f07da42`
- Only changed files: `prototypes/map-round1-grok/world-geometry-v2.js`, `prototypes/map-round1-grok/world-geometry-v2-preview.svg`
- JS taskId updated to FK-MAP-006; geometryVersion remains 2.
- Verified all 12 SVG polygon point lists exactly match their corresponding JS rings.
- Game `main` untouched; no PR or merge created.

## Changes
- NW eastern peninsula: irregularized both edges while retaining a broad, usable form and the central sea passage.
- NW western coast: replaced the sharp shallow notch with a broader, deeper, curved bay, also interrupting the upper-left convex arc.
- NE northern coast: deepened and rounded the bay, removing the narrow upward spike.
- Southern continents and all eight islands unchanged.

## Independent geometry checks
- 4 continents / 8 islands retained.
- Land ratio: 28.3178%, within the required 28–32% range.
- No self-intersections detected in either edited northern polygon.
- No overlaps among all 12 features detected.
- SVG/JS parity: all 12 features match.
- No browser rendering, built-in fixture suite, raster export, or gameplay integration test has been run. Visual acceptance remains pending Gemini.

## Next
1. Send the FK-MAP-006 SVG preview to Gemini for northern-only review.
2. If approved, freeze northern silhouettes and proceed to southern geography; if not, do one narrowly scoped correction.
3. Do not modify production files, v1, index.html, southern continents, or islands.

---

# FARAKHKART — FK-MAP-005 Checkpoint

- **Task ID:** FK-MAP-005
- **Active account:** ChatGPT GPT-6
- **Next account:** Gemini for independent visual review
- **Status:** Northern geometry refinement committed on a new isolated prototype branch; awaiting visual review.
- **Date:** 2026-12-04

## Game repository evidence
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-005-gpt`
- Base commit: `8ac900ce891095c02229b8433da271eaaf63d137` (FK-MAP-004 checkpoint)
- Latest file commits (after a formatting-preservation follow-up):
  - Geometry JS: `c8e0abc72628c2ed375d82cd2e1895ee054bddcc`
  - SVG preview: `310a993bb4fdcbf4be7e1cce04090d19a01f415c`
- Changed files only:
  - `prototypes/map-round1-grok/world-geometry-v2.js`
  - `prototypes/map-round1-grok/world-geometry-v2-preview.svg`
- The JS metadata taskId is FK-MAP-005; geometryVersion remains 2.
- Verified that every polygon's SVG points exactly match its corresponding JS ring.
- Game `main` and production files remain untouched; no PR or merge was created.

## FK-MAP-005 changes
- Northwest: widened and blunted the eastern peninsula instead of retaining a narrow needle-like cape.
- Northwest: introduced a deep west-facing bay into the body of the continent.
- Northeast: introduced a broad, asymmetric northern bay.
- Northeast: replaced the repeated southern scallops with a less regular sequence of headlands and inlets.
- Southern continents and all eight islands were not changed.

## Independent geometry checks
- 4 continents and 8 islands retained.
- Land ratio: 28.8191% (within 28–32%).
- No self-intersections or feature overlaps detected by the independent coordinate-check helper.
- SVG/JS polygon coordinate parity verified for all 12 features.
- Equator geometry was not modified; previous FK-MAP-004 bounds/crossings are expected to remain unchanged, but no new browser/runtime test was run.
- Built-in fixture suite, browser rendering, raster export, gameplay integration, and visual naturalness are not verified.

## Next actions
1. Gemini reviews the FK-MAP-005 SVG visually, focusing only on northern silhouettes, bay depth, peninsula width, and strategic passage.
2. If visual review identifies clear issues, make a small northern-only correction; otherwise freeze north and move to southern geography.
3. Do not begin southern edits before this review unless the user explicitly changes direction.

## Restrictions
- Keep v1, production files, `index.html`, and game `main` untouched.
- Do not modify southern continents or islands in FK-MAP-005.
- No merge, PR merge, production integration, or irreversible action without explicit approval.
- Geometry checks are not browser/runtime tests; do not claim visual acceptance before Gemini review.

---

# FARAKHKART — FK-MAP-004 Checkpoint

- **Task ID:** FK-MAP-004
- **Active account:** ChatGPT GPT-6
- **Next account:** Gemini for independent visual review
- **Status:** First northern-continent silhouette refinement committed to the game prototype branch; awaiting visual review.
- **Date:** 2026-12-04

## Game repository evidence
- Repository: `rmanrezayi/FarakhKart`
- Branch: `prototype/fk-map-round1-grok`
- Latest commit: `8ac900ce891095c02229b8433da271eaaf63d137`
- Base checkpoint: `7d9fb2e60008c1e4e9efc7d5ac3766d29fc63d02`
- Changed files only:
  - `prototypes/map-round1-grok/world-geometry-v2.js`
  - `prototypes/map-round1-grok/world-geometry-v2-preview.svg`
- v1 geometry, `index.html`, production files, and game `main` were not modified. No PR or merge was created.

## FK-MAP-004 changes
- Reworked the northwest continent's eastern coast into a deeper concavity with a projecting cape/peninsula system.
- Added a west-pointing headland to the northeast continent to create a more articulated central-northern maritime passage.
- Updated the SVG preview from the v2 geometry.
- Southern continents and all eight islands remain unchanged.

## Independent geometry checks
- 4 continents and 8 islands retained.
- Land area: 2,425,197.5 WU².
- Land ratio: 28.9106% (within 28–32%).
- Northwest equator: 2 crossings, interior span 658.66 WU; minY 274, maxY 1204.
- Northeast equator: 4 crossings, interior span 1211.26 WU; minY 356, maxY 1168.
- No self-intersections or feature overlaps detected in the independent geometry check.
- Northern bounding-box gap: 203 WU.
- Built-in fixture suite, browser rendering, raster output, and gameplay integration were not run/verified.

## Pending
1. Gemini reviews the updated SVG visually; confirm whether the northern silhouettes and central passage are successful.
2. Only after review, decide whether to refine further or proceed to southern continents.
3. Keep v1, production files, and `main` untouched.

## Restrictions
- No merge, PR merge, production integration, or main-branch change without explicit user approval.
- Do not change southern continents/islands in this task.
- No image generation or replacement artwork.
- Treat measured checks above as independent geometry checks, not as browser/runtime test results.

---

# FARAKHKART — Current Handoff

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


## FK-MAP-019 — SE lower western cape revision (2026-12-04)
- Game branch: `prototype/fk-map-019-gpt`, based on `prototype/fk-map-018-gpt`; production `main` and `index.html` untouched.
- Only `prototypes/map-round1-grok/world-geometry-v2.js` and `world-geometry-v2-preview.svg` changed. All features except `continent_se` preserved; upper NW bay shoulder and inner bay arc retained.
- Lower western cape shortened: west tip moved east from x=2375 to x=2495; lower attachment widened and filled to eliminate the narrow handle/neck silhouette.
- Latest JS commit: `67d2a80336b969a05ea0e44d60b956ac35a73a46`; SVG commit: `b9f9860a740edcc9915cdb1ea4c76d09f3670d34`.
- Independent checks: 12 features (4 continents, 8 islands); land ratio 28.0015% (within 28–32%); no self-intersections; JS/SVG coordinate parity true. (The overlap check was performed on the prior intermediate contour; final change only adjusts the same SE cape contour and still needs a fresh full overlap validation.)
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration not run. Awaiting Gemini visual review of FK-MAP-019.
- Preview: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-019-gpt/prototypes/map-round1-grok/world-geometry-v2-preview.svg
- Source: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-019-gpt/prototypes/map-round1-grok/world-geometry-v2.js


## FK-MAP-020 — SE lower western cape rebuild (2026-12-04)
- Game branch: `prototype/fk-map-020-gpt`, based on `prototype/fk-map-019-gpt`; production `main` and `index.html` untouched.
- Only `prototypes/map-round1-grok/world-geometry-v2.js` and `world-geometry-v2-preview.svg` changed. Compared with FK-MAP-019, only `continent_se` coordinates changed; the NW bay shoulder, bay mouth and upper inner curve were retained, as were both northern continents, the southwest continent and all eight islands.
- Lower western cape redesigned as a short, broad southwesterly projection: westmost lower-cape point retracted east from x=2495 to x=2540; lower attachment expanded south/southwest to remove the narrow angular throat. The contour now reaches y=1930 in this local cape region.
- JS commit: `fe4894e88ca20999fcf97946e8bda27da1f6a65f`; SVG commit: `194505e89bec27fc0d53b78d3dc1cc0f9da41ca9`.
- Independent geometry checks: 12 features (4 continents, 8 islands); land ratio **28.0256%** (within 28–32%); no self-intersections, inter-feature overlaps, or out-of-bounds vertices detected; SVG/JS coordinate parity true. Only `continent_se` differs from FK-MAP-019. Southeast contour area delta vs FK-MAP-019: +2,022.5 WU².
- Built-in fixture suite, browser rendering, raster export, viewport checks, and gameplay integration **not run**. Geometry/preview checks are not a visual approval; Gemini review is still required.
- Preview: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-020-gpt/prototypes/map-round1-grok/world-geometry-v2-preview.svg
- Source: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-020-gpt/prototypes/map-round1-grok/world-geometry-v2.js



## FK-MAP-021 — Approved continent baseline and strategic island redesign (2026-12-04)
- User supplied Gemini's independent review of FK-MAP-020: **approved to proceed**; no blocking silhouette/geography issue. The four-continent silhouettes are now treated as frozen baseline for further development. Reopen continent geometry only for a demonstrated technical or gameplay blocker, not aesthetic coastline preference.
- Game branch: `prototype/fk-map-021-gpt`, created from `prototype/fk-map-020-gpt`.
- Scope: only the eight southern island rings were redesigned; four continent rings and all their coordinates remain unchanged. Stable island IDs and the two existing region groups were retained.
- Island design: 3 larger logistics-capable islands (`island_arch_w2`, `island_arch_w4`, `island_arch_e1`) and 5 smaller islands. The central-south group was redistributed into a diagonal chain; the southeast group was retained as a distinct eastern archipelago. This is a first strategic layout pass, pending visual review.
- JS commit: `8c53adab071716f55b1c597d731beaf74a046d8e`; SVG commit: `464b7b44a056273e3593b0d51f9210adbdbaf6e9`.
- Independent checks on the latest JS/SVG: 12 total features (4 continents, 8 islands); land ratio **28.0097%**; no self-intersections, inter-feature overlaps, or out-of-bounds vertices detected; SVG/JS coordinate parity true. The two island groups retain a 412 WU bounding-box gap.
- Important limitation: the module's built-in `runValidationFixtures()` and `validateDesign()` were not executed in a JavaScript runtime. These are independent coordinate/geometry checks, not a claim that the built-in fixtures passed.
- Browser rendering, raster export, viewport checks, and gameplay integration not run.
- Preview: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-021-gpt/prototypes/map-round1-grok/world-geometry-v2-preview.svg
- Source: https://github.com/rmanrezayi/FarakhKart/blob/prototype/fk-map-021-gpt/prototypes/map-round1-grok/world-geometry-v2.js
- Next action: obtain Gemini visual review of FK-MAP-021's island size variation and strategic arrangement. After that, move to geographic gameplay layers (sea corridors, ports/docks, and land corridors) rather than reopening continent silhouettes.
- Safeguards: game `main`, production `index.html`, and all four continent rings were not modified; no PR or merge was created.



## Project direction decision — No aesthetic map edits; prioritize game quality (2026-12-04)
- User explicitly set a firm project rule: **no more perfectionist/aesthetic map edits**. Project effort must shift toward improving the game itself and meaningful map/gameplay functionality.
- Gemini approved FK-MAP-021: all eight islands' size variation and strategic arrangement are sufficient; no blocking issue remains. Four continents remain unchanged from approved FK-MAP-020.
- Treat FK-MAP-021 as the frozen world-geometry baseline for subsequent work. Do not reopen continent or island silhouette edits for visual preference, coastline polish, or minor shape refinements.
- Geometry changes are permitted only when a demonstrated technical defect or a real gameplay blocker prevents implementation (e.g. invalid geometry, impossible passage, actual route/port collision). Document the evidence and scope narrowly before any such change.
- Gemini's two non-blocking observations are implementation constraints, not reasons to edit the map now: (1) route the southeast-bay entrance north/northwest of the nearby large island unless a genuine navigation test proves otherwise; (2) keep eastern route lines and UI labels clear of the lower-right map edge.
- Priority now moves to the existing game: validate and integrate the map through the current HTML image + HTML/SVG overlays + CSS Transform architecture; implement/test strategic sea corridors, ports/docks, land corridors and WU-based movement; produce the 4096×2048 raster; then verify camera, pan/zoom, mobile/desktop viewports, and actual gameplay loops.
- Preserve the existing game's systems and avoid rebuilding it. No direct main edits, production integration, PR merge, or destructive changes without explicit user approval.
- This decision supersedes any previous suggestion to continue aesthetic coastline/island iteration. The next work should improve playable systems and measurable game quality, not map appearance.


## Game quality task — responsive map orientation fix (2026-12-04)
- User confirmed the project should now prioritize improving the existing game rather than aesthetic map refinement. FK-MAP-021 remains the frozen geometry baseline.
- Game repo branch: `feature/responsive-map-orientation-gpt`, based on `main`.
- Draft PR: https://github.com/rmanrezayi/FarakhKart/pull/2
- Commit: `15c36233ff6e1d18d5fbbbb6518c0f98dc833c9f`.
- Only `index.html` changed (4 additions, 2 deletions): landscape viewport now selects `./assets/farakhkart_landscape.jpg`; portrait/square selects `./assets/farakhkart_portrait.png`. `getOrientationMode()` now uses actual viewport width/height, consistent with `fitToViewport()`.
- Rationale: main's current implementation hard-coded `getOrientationMode()` to return portrait and pointed both asset modes to the portrait image, so landscape mode could never select the landscape asset despite existing landscape-specific CSS and a checked-in landscape asset.
- Verification: fetched and re-read updated source; GitHub compare confirms one commit and one changed file. No browser/device rotation, overlay alignment, or gameplay runtime test has been run. PR is draft and unmerged.
- Next: verify on real portrait/landscape viewports (including mobile rotation), check map crop/fit and SVG/DOM overlay alignment, then request review before marking ready. Do not merge without explicit user approval.


## Game quality task — gameplay route and travel-time regression suite (2026-12-04)
- User asked to increase task size and work in longer, more substantial delivery batches. This batch establishes automated protection for core gameplay logic without rewriting the existing game.
- Game repo branch: `test/gameplay-route-regressions-gpt`, based on `main`.
- Draft PR: https://github.com/rmanrezayi/FarakhKart/pull/3
- Latest commit: `d430e3571020eeca852b683a40e688c4b52aaa99`.
- Changed files: `scripts/gameplay-regressions.test.mjs` and existing `.github/workflows/ai-context-check.yml`. No `index.html`, renderer, map geometry, assets, Telegram integration, or gameplay implementation changed.
- Test suite extracts the live `generateMultiRoutes()`, `computeMissionDurations()`, and `ISLANDS_BY_MODE` configuration from `index.html`; it does not duplicate their implementation.
- Coverage: unique island IDs; valid island/dock percentage coordinates; positive base travel/reward values; all island-pair route endpoint and bounds checks for both portrait and landscape configurations; fast vs safe route length ordering; finite land/naval/mithril travel and stay durations; developer fast-travel window; rapid-war override; travel-ramp cap.
- CI: GitHub Actions run https://github.com/rmanrezayi/FarakhKart/actions/runs/47405725015 completed successfully. Node test output: **5 tests passed, 0 failed**. The first two failed attempts exposed test-harness issues (VM result extraction and injected globals); both were corrected, and the final run is green. AI context handoff check also passed.
- No browser/device test or visual rendering check was run. PR remains draft and unmerged. `main` untouched.
- Next substantial batch: extend runtime-level regression coverage for viewport/orientation transitions and overlay coordinate synchronization, then evaluate movement/path-distance assumptions against the frozen FK-MAP-021 world-unit geometry. Do not edit map silhouettes for aesthetics.


## Game quality task — responsive viewport, camera and overlay regression suite (2026-12-04)
- Game repo branch: `test/responsive-map-viewport-gpt`, based on `feature/responsive-map-orientation-gpt` (therefore includes the still-unmerged orientation correction from PR #2).
- Draft PR: https://github.com/rmanrezayi/FarakhKart/pull/4
- Latest commit at handoff: `f4b703b5e5dc3ed3ed857c0f26dff58137492fa2`.
- Added `scripts/responsive-map-viewport.test.mjs`, which extracts the actual production functions from `index.html` and runs them in a Node VM with a mocked viewport/DOM surface. It does not duplicate the map camera logic.
- Coverage: viewport orientation (including square fallback), portrait/landscape asset switching, mobile landscape width-fit, mobile portrait cover-fit, desktop contain-fit, shared SVG overlay viewBox sizing, camera clamp/centering, camera transform serialization/reset visibility, and screen-to-map percentage coordinate conversion.
- Updated `.github/workflows/ai-context-check.yml` to run both viewport/camera and gameplay route/travel-time suites under Node 20; added `scripts/**` path trigger.
- This is mocked runtime logic coverage, not an actual browser/Telegram WebView/physical device test. Touch/pinch behavior and visual map/overlay alignment still require browser/device validation. At the time of this note, the new PR's CI run had not yet been observed; do not report the tests as passed until Actions confirms.
- PR #4 is draft and unmerged. PR #2 remains open/draft; PR #4 includes its orientation fix as a base dependency. No merge or deployment. Main remains untouched.
- Next substantial batch: once CI is green, validate WU movement/path-distance conversion against the frozen FK-MAP-021 geometry and inspect port/dock/corridor data for real gameplay blockers. Do not reopen map silhouettes for aesthetics.


### Follow-up update — combined viewport/gameplay CI (2026-12-04)
- The first viewport CI attempt exposed a template-literal escaping error in the new test file; fixed in commit `a95cae1196c1d983ab27d7d79bcfe37ec22892a2`.
- The next run confirmed all 8 viewport/camera tests passed, then failed because the combined branch did not yet contain the gameplay test file from PR #3. Added that existing test file to this combined branch (no changes to its logic) in commit `b6a870a8f780fda2844efce207743943dbf89588`.
- Added push-path triggering for the feature branch in workflow commit `ea0eed87ce1d3bff3b2e57c63ab4405e6bc08241`.
- Corrected-head CI is green: https://github.com/rmanrezayi/FarakhKart/actions/runs/47407700870. The viewport suite passed **8/8** and the gameplay route/travel-time suite passed **5/5**; shared AI handoff validation also passed. Earlier failed runs belong to intermediate commits and are superseded by this successful run.
- PR #4 now includes the viewport test, the gameplay test file, and workflow updates; still draft/unmerged.



## Game quality task — aspect-aware route detour timing (2026-12-04)
- Game repo branch: `feature/aspect-aware-route-distance-gpt`, based on the gameplay regression-test branch.
- Draft PR #6: https://github.com/rmanrezayi/FarakhKart/pull/6
- Latest commit: `c14a6d0f378e1c8a92fd9ec2c1bbc60070c00d38`.
- Corrected `computeMissionDurations()`: the straight-line baseline for route detour factor now uses actual horizontal and vertical map scale (`dx * baseW`, `dy * baseH`) rather than multiplying unweighted percentage distance by the map diagonal. This avoids directional timing bias on non-square viewports/maps.
- Added regression coverage: equal percentage-length horizontal and vertical journeys with equal physical detour ratios must produce equal real and developer-fast travel times.
- This is an aspect-correct intermediate improvement using current map-space pixels; it is **not** yet the canonical 4096×2048 World-Unit migration. Preserve that distinction. Existing percentage coordinates, SVG route rendering, and mission rules remain intact.
- CI run: https://github.com/rmanrezayi/FarakhKart/actions/runs/47408445465 completed successfully. Node output: **6 passed, 0 failed** (five existing route/travel-time regressions plus the new horizontal/vertical aspect-ratio case). Shared AI handoff validation also passed.
- No map geometry edits, no main modifications, no merge/deployment. PR #6 remains draft.
- Housekeeping: PR #5 was closed unmerged because the stale snapshot used to start that attempt did not include the already-existing, more complete viewport/gameplay work in PR #4. No changes were merged; the duplicate branch was retained for reference.
- Next substantial task: introduce a versioned WU coordinate adapter for the canonical 4096×2048 map and define a migration boundary from existing percentage-based portrait/landscape positions. Do not switch live gameplay coordinates until the actual canonical raster and port/dock mapping are integrated and validated.
