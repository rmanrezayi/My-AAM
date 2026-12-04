# FARAKHKART — Final MVP Map Build Specification

**Task ID:** FK-MAP-BUILD-SPEC-004  
**Project:** FarakhKart - Game Development  
**Status:** Approved build baseline for independent prototypes  
**Date:** 2026-12-04  
**Game repository:** `rmanrezayi/FarakhKart`  
**Shared memory:** `rmanrezayi/My-AAM`

## 1. Purpose and authority

Build an isolated, playable geography prototype for the existing FARAKHKART game. This is a focused map/geography evolution, not a game rewrite.

This specification consolidates the user's explicit decisions for FK-MAP-ARCH-002, FK-MAP-AUDIT-003, and FK-MAP-BUILD-SPEC-004. Where older repository guidance conflicts, this newer user-approved specification controls the map prototype: **the primary map renderer is the existing HTML Image + HTML/SVG overlays + CSS Transform architecture, not Canvas/WebGL.** Canvas may remain in unrelated existing tools (for example, avatar cropping) but must not become the world-map renderer.

Do not block prototype work on nonessential unknowns. Use the defaults below and record any unavoidable deviation.

## 2. Final architecture

- **Option B:** canonical vector geography is the single source of truth.
- Produce the 4096×2048 raster map deterministically from the canonical polygon geometry. Raster is a visual/rendering artifact, never the authoritative source for geography.
- Keep the existing HTML/SVG/CSS renderer and its interaction model. No migration to Canvas, WebGL, PixiJS, or Phaser.
- One shared world geometry serves every device. Responsive layout changes only the uniform display scale and camera position; it must not create separate portrait/landscape geography.
- Option C is a later, evidence-led extension only. Do not build advanced spatial indexing, automatic land/water collision, or complex LOD in this MVP.
- Do not use generative image tools to create replacement art. The map raster is a deterministic export of vector geometry; optional existing visual texture may be layered only if it does not redefine geography.

## 3. World geography requirements

Canonical world dimensions: **4096 × 2048 world units (WU)**, aspect ratio exactly 2:1.

The map must contain exactly four major continent polygons:
1. Large northwest continent.
2. Large northeast continent.
3. Elongated north–south southwest continent.
4. Medium southeast continent.

Other mandatory constraints:
- Land coverage: 28–32% of the full map; target 30%.
- Ocean coverage: 68–72%.
- Equator is the horizontal line **Y = 1024 WU** and crosses the interior of both northern continents (not merely tangent to their coasts).
- Southern hemisphere contains only the two southern major continents plus scattered minor islands.
- Coastlines are irregular, asymmetric, and natural; avoid rounded/blob primitives.
- Minor islands are separate island features and do not count as additional major continents.
- No World Wrap in MVP. East and west edges are closed map boundaries.
- No new lore names, labels, cities, routes, ships, UI, or gameplay markers in the geography-only artwork unless the prototype needs existing gameplay elements to demonstrate an approved MVP behavior.

## 4. Coordinate contract

### 4.1 Canonical coordinates

Store geometry in normalized coordinates:
- `u = x / 4096`
- `v = y / 2048`
- Both `u` and `v` are in [0, 1].

For gameplay math, convert to metric world coordinates:
- `X = 4096 × u` WU
- `Y = 2048 × v` WU

Do **not** calculate physical distance with `hypot(Δu, Δv)`; normalized axes have different physical scales. Use `hypot(4096×Δu, 2048×Δv)`, or calculate directly in WU.

The world coordinate plane is a game-space plane, not a claim of a specific Earth map projection. No spherical/geodesic calculations are required for MVP.

### 4.2 Display conversion

The map Stage has intrinsic dimensions 4096×2048. Raster image, SVG viewBox, and HTML overlays share this exact coordinate plane:
- Raster: 4096×2048.
- SVG: `viewBox="0 0 4096 2048"`.
- HTML markers: absolute positions derived from WU (or equivalent percentages converted through the same Stage dimensions).
- All layers are children of the same transformed Stage and receive the same camera transform.
- Use one uniform CSS scale factor; never stretch X and Y independently.
- Pointer input is converted by reversing the Stage camera transform, then converting WU to `u,v`.

Responsive resize may update Stage display size, scale, and translation, but must never mutate canonical geometry or saved WU coordinates. Preserve existing pan, pinch, wheel zoom, zoom-about-pointer, reset, and clamp behavior. Retain the current device-specific initial-fit intent where practical; do not distort the map to fill a viewport.

### 4.3 Polygon model

Use closed polygon rings with stable feature IDs:
- One outer ring per landmass.
- Optional inner rings for holes/lakes only when needed.
- Rings are arrays of `[u,v]` pairs, closed explicitly or closed by the geometry reader consistently.
- Coordinates must be finite and within [0,1].
- Major continent features are exactly four. Minor islands are stored separately as island features.
- Keep polygon geometry independent of rendering and gameplay.

Minimum logical data shape:
- `mapId`, `geometryVersion`, `width`, `height`, `aspectRatio`.
- `continents[]`: stable `id`, `outerRing[]`, optional `holes[][]`.
- `islands[]`: stable `id`, `outerRing[]`, optional `holes[][]`.
- `locations[]`: stable `id`, `kind` (city, port, landmark, gameplay point), parent `islandId` or `continentId`, `position{u,v}`, optional `dockPosition{u,v}`.
- `corridors[]`: stable `id`, `mode` (ship/land), ordered route points in WU or normalized coordinates, and a width/radius expressed in WU.

Keep the existing gameplay IDs wherever present, including known island IDs such as `golden_port`, `crystal_mine`, `emerald_city`, `jade_tower`, `volcano`, and `turquoise_temple`. Do not rename an ID to reflect a new visual position. If a location is moved or reassigned, update its coordinate and parent mapping while retaining its ID. Unknown or retired IDs require an explicit alias/deprecation entry, not silent reuse.

Ports have two distinct concepts: a land-side port/location anchor and a water-side ship docking point. Do not assume the city center is a valid ship dock.

### 4.4 Old-to-new coordinate mapping

Do not apply a simple proportional stretch from the old map to the new geography. The coastlines and topology change, so old percentages cannot reliably identify equivalent gameplay locations.

Maintain an explicit migration table keyed by stable old ID:
- old ID and old coordinate (for traceability),
- new ID (normally identical),
- new `u,v`,
- new parent feature,
- new dock coordinate where applicable,
- mapping status (verified/manual review).

Every existing gameplay-critical island, port, city, landmark, home point, and fixed deployment point must receive a reviewed mapping before integration. Dynamic positions can be transformed only when their semantic parent and valid destination are known.

## 5. Distance, direction, speed, and movement

- All gameplay distance is measured in WU, never CSS pixels, viewport pixels, or raw normalized-coordinate Euclidean distance.
- Unit speed is WU per second (or WU per game-hour, consistently declared). Mission duration is route length in WU divided by effective speed, plus explicitly modeled stop/trade/combat delays.
- Use the actual route polyline/path length in WU for travel time. Straight-line distance may be used for estimates or route detour comparison, not as a hidden substitute for travelled distance.
- SVG path geometry uses the canonical 4096×2048 viewBox, so path lengths obtained from SVG geometry are in WU and remain independent of CSS display scale.
- Direction is derived from the route tangent/vector in WU: `atan2(ΔY, ΔX)`. Screen-space angle must not be used for gameplay direction.
- Existing mission tiers, card speed modifiers, faction modifiers, fast-battle modifiers, and gameplay delays should be preserved. Only the distance/time basis changes.
- Preserve existing unit types and their movement semantics. MVP does not require automatic collision with all coastline polygons.

## 6. Routes and Corridors

- Rebuild current ship and land corridors against the new geography.
- Keep ship and land networks separate, each with stable corridor/route IDs.
- Corridor points use canonical WU or normalized coordinates. Corridor radius/width is expressed in WU, not percentage-of-viewport.
- Existing corridor-based validation remains the MVP land/water rule: ship routes must stay inside ship corridors; land units must stay inside land corridors. Polygon point-in-land/water is not required.
- Preserve route selection, alternatives, threat scoring, and path graph behavior where currently present. Graph edge weights and threat-distance calculations must use WU.
- Scenario/AI routes and scripted routes must use the same coordinate contract and be checked against the appropriate corridor.
- No automatic route generation across arbitrary geography is required beyond the current route-network model.

## 7. Save compatibility

Use separate version fields:
- `saveSchemaVersion` for serialized data shape.
- `mapId` and `geometryVersion` for the geography that positions/routes refer to.

The new world snapshot key may be `farakhkart_world_v3`; keep reading the existing `farakhkart_world_v2` during migration.

Safe migration policy:
1. Read and parse the old snapshot without deleting or overwriting it.
2. Preserve stable entity and destination IDs.
3. Remap known destination IDs and fixed locations through the explicit migration table.
4. Regenerate routes against the new corridor graph rather than blindly replaying old `routePct` points.
5. Preserve mission progress only when the old entity, destination, and new route can be mapped unambiguously.
6. If an entity cannot be mapped safely, skip restoring that entity, record a migration warning, and keep the original v2 snapshot as backup. Never silently place an entity at an unrelated coordinate.
7. Write v3 only after the migrated state passes structural validation. A failed migration must leave the old save intact and allow a safe new-game fallback.

New snapshots store positions in WU (or normalized canonical coordinates), route identity/geometry version, destination IDs, and progress. They must not store CSS pixels.

## 8. Playable MVP scope

The prototype must demonstrate:
- One 4096×2048 world with the four required continents and scattered islands.
- Canonical polygon source and deterministic raster export.
- Existing island/location IDs and mapped port/dock points.
- Existing HTML image + HTML/SVG overlay + CSS camera rendering.
- Responsive display with Pan, Zoom, pinch, wheel, reset, and clamp.
- At least one valid ship corridor and one valid land corridor.
- Route display and corridor validation.
- At least one moving ship and one moving land unit using WU-based path length, direction, and speed.
- Island/destination selection using the existing center/radius interaction pattern unless a specific failure requires a scoped adjustment.
- Mission duration calculation based on WU route length and declared speed.
- Save/restore demonstration with schema and geometry versioning, including a v2 migration test fixture.
- A minimal demonstration shell is acceptable; do not redesign the production UI or rewrite unrelated game systems.

## 9. Explicitly out of scope

- Canvas/WebGL/PixiJS/Phaser world-map renderer migration.
- World Wrap.
- Automatic global land/water detection or mandatory point-in-polygon gameplay.
- Advanced spatial index, collision engine, pathfinding engine, or complex multi-level LOD.
- Full gameplay rewrite, full save-system rewrite, unrelated economy/battle/UI redesign.
- New lore, labels, art, or image-generation work.
- Production integration or changes to the production `index.html` during the independent prototype round.

## 10. Acceptance criteria and practical tests

A prototype is accepted only when the following are demonstrated:

| Area | Acceptance test |
|---|---|
| Aspect ratio | Export dimensions exactly 4096×2048; ratio exactly 2:1. |
| Major continents | Exactly four major-continent polygon features in the canonical data. |
| Land coverage | Raster land-mask pixel ratio is 28–32%; report measured value. |
| Equator | At Y=1024, a horizontal scanline crosses the interior of each northern continent with a non-zero land interval. |
| Geography | Southern hemisphere contains only the two southern major continents plus minor islands. |
| Polygon validity | All rings are closed/normalizable, finite, in bounds, and have non-zero area; no self-intersections in the four outer rings. |
| Raster/SVG alignment | Raster and SVG are generated from the same polygon data; sampled coastline positions differ by no more than 1 output pixel at 4096×2048. |
| HTML alignment | A test marker at known WU coordinates overlays the corresponding raster/SVG point within 1 output pixel before camera transform. |
| IDs and mapping | Every existing critical ID is retained or explicitly aliased; every critical location has a reviewed new coordinate and dock mapping. |
| Responsive camera | Test desktop, mobile portrait, and mobile landscape; no anisotropic stretch, layer drift, broken pan/zoom, or out-of-bounds camera state. |
| Resolution invariance | The same route has identical WU length and mission duration at two or more viewport sizes and device-pixel ratios. |
| Routes | Ship and land test paths pass their own corridors; deliberately invalid paths outside a corridor are rejected. |
| Movement | Ship and land unit positions, headings, and arrival times match at different display sizes. |
| Save/restore | New v3 snapshot round-trips; v2 fixture migrates safely; unmappable entities do not corrupt or erase the old save. |
| Regression | Existing selection, route choice, unit movement, mission duration modifiers, Telegram WebApp initialization, and camera gestures remain functional in the prototype integration check. |

Minimum viewport matrix: 1440×900 desktop, 390×844 mobile portrait, and 844×390 mobile landscape. Also test at least two browser zoom/device-pixel-ratio conditions where available.

## 11. Production and collaboration safeguards

- Production repository is `rmanrezayi/FarakhKart`; `main` and its production `index.html` are not a prototype workspace.
- Each prototype agent works in a separate isolated environment and a separate feature branch. Claude and Grok must not write to each other's branch or working directory.
- Prototype entry points/files must be separate from production `index.html` (for example, an isolated prototype directory/entry point on each agent's branch).
- No direct commits to `main`; no merge, deletion, destructive rewrite, or production integration without explicit user approval.
- Before any code edit, report the proposed files and branch. Keep changes scoped to map geometry/prototype only.
- Preserve FARAKHKART identity, island/location IDs, existing unit and mission semantics, route behavior, economy/battle systems, UI assets, Telegram WebApp, camera gestures, and HTML/SVG coordinate contracts unless a measured incompatibility requires a documented minimal change.
- Run the acceptance tests above and report exact test results. Do not claim a test passed unless executed.

## 12. Independent agent start instructions

**Claude and Grok receive this same specification and the same approved geography requirements.** Each must:
1. Read My-AAM core context and this file, then read the current game-repository `AGENTS.md` and `docs/ai/` files. Treat this newer user-approved spec as superseding the older Canvas-renderer sentence in those docs for this map prototype; do not silently apply the stale Canvas instruction.
2. Work in a separate clean environment and uniquely named feature branch; do not touch the other agent's work.
3. Build a standalone playable map prototype without editing production `index.html`.
4. Implement the canonical coordinate/data contract, four-continent geometry, deterministic raster export, corridors, a ship and a land-unit movement demo, and versioned save proof.
5. Return a concise handoff with branch/commit, changed files, measured land ratio, geometry/raster evidence, viewport matrix, route/movement results, save migration results, known gaps, and exact next action.
6. Do not add Option C features unless the coordinator approves them based on demonstrated need.

Do not spend the first iteration on another architecture review or a broad source audit. Begin the isolated prototype from this specification.

## 13. Handoff record

- **Task ID:** FK-MAP-BUILD-SPEC-004
- **Stage:** Final MVP Build Specification
- **Preparing assistant:** ChatGPT
- **Next agents:** Claude and Grok (independent prototype implementations)
- **Status:** Specification prepared; shared-memory PR pending review/merge.
- **Last verified source baseline:** game `main` was previously audited at commit `70b304c697ebf92f9432fa60c1889ada71c38869`; `index.html` blob `7e2b93fbf9fcc18991ed6236917c8097ad23b198`. This specification is a build contract, not a claim that the current game code already implements it.
- **Tests:** No game/browser tests were run in this specification task.
- **Unverified:** Current local `FARAKHKART_WORLD_ONLY_v1.html` relationship to checked-in `index.html`; no new source reconciliation was performed here.
- **Next action:** Coordinator reviews/merges the My-AAM documentation PR, then assigns isolated prototype branches to Claude and Grok.
- **Restrictions:** No production/main edits, no shared branch writes, no merge without approval, no renderer migration, no World Wrap, no automatic land/water engine, no unapproved Option C expansion.
