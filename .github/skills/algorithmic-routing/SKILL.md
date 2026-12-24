---
name: algorithmic-routing
description: Design and validate graph, cache, geometry, and routing algorithms with explicit correctness criteria and complexity.
---

# Algorithmic Routing

Use for graph search, spatial indexes, geometry, caches, and route changes. For XY calculations see `vector-math`; for profiling and failure triage see `optimization-troubleshooting`.

Treat this guidance as negotiable. Explain meaningful safety, correctness, and performance trade-offs; ask before behavior changes with multiple reasonable choices.

## Workflow

- Define the entity, correctness criteria, and safety conditions. Keep source G-code observations distinct from derived paths and geometry.
- Scope cached routes and geometry by every result-affecting input, especially object and layer; invalidate when those inputs change.
- For a new algorithm, compare the idea with a simpler option, including expected time and memory costs.
- Test direct, disconnected, boundary, reversible, and alternate-route cases when relevant; validate geometry as well as route cost.

## BrickLayers

- Prefer GPath-derived data and `PartFootprintCache`, keyed by object and layer. Skip empty footprints when looking up prior geometry.
- Use `PartFootprint.find_inside_route()` for connected regions and `PartFootprintCache.find_common_inside_route()` when a route must fit several footprints.
- Filter graph edges without mutating the source graph; cache derived routers only for matching footprint geometry.
- At a by-layer handoff with stale object context, inspect the following GPath for the destination. Usually exclude parking travel after the last extrusion.
- Current travel routing treats crossings as a preference: prefer crossing-free candidates, then shorter routes; allow crossings and fall back to a direct move if no footprint route can be built.
- Occlusion may skip an older boundary only when a newer footprint contains the whole move in one region. Keep this optimization consistent with prior-wall detection.
- Keep spatial indexes or precomputed masks when representative measurements justify their memory cost.
