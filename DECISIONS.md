

## FARAKHKART geography — 2026-12-04 (FK-MAP-BUILD-SPEC-004)
- **Confirmed by explicit user instruction:** Option B; canonical vector polygon geometry is the geography source of truth, and raster is a deterministic derived output.
- **Confirmed:** Preserve the existing primary HTML Image + HTML/SVG overlay + CSS Transform map renderer. Do not migrate the world map to Canvas or WebGL. This newer decision supersedes older Canvas-renderer wording in prior project docs for the geography prototype only.
- **Confirmed:** One shared 4096×2048 (2:1) world coordinate plane for all devices; responsive display uses uniform scaling and camera translation, never separate portrait/landscape geography or anisotropic stretching.
- **Confirmed:** Exactly four major continents; 28–32% land target; equator crosses both northern continents; southern hemisphere has two southern continents plus scattered minor islands.
- **Confirmed:** gameplay distance, route length, direction, and speed use canonical world units and are independent of viewport resolution.
- **Confirmed:** corridor-based ship/land route constraints are sufficient for MVP; polygon-based automatic land/water detection is not required.
- **Confirmed:** no World Wrap; no advanced Option C features unless the coordinator approves them based on demonstrated need.
- **Confirmed:** save schema and geometry versions are distinct; known stable IDs are mapped and routes regenerated safely when geometry changes.
- **Confirmed:** independent Claude and Grok prototypes must use isolated environments/branches and must not edit production `index.html`, `main`, or each other's work.
- **Specification:** `projects/FARAKHKART/MAP_BUILD_SPEC.md`.
