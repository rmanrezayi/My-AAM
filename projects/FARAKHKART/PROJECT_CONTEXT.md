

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
