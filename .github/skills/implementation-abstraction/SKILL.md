---
name: implementation-abstraction
description: Preserve and evolve BrickLayers' GPath design without confusing intent with implementation.
---

# Implementation Abstraction

Use when changing GPath, its parser, or the passes that adjust Z, reorder paths, and reroute travel. This is design guidance, not a fixed contract; verify the implementation and adapt to the user's goals.

## GPath

- A GPath usually represents one contiguous movement operation. Split it when movement kind, feature, object, layer, or relevant modal state changes.
- Keep `coming_from`, ordered XYZ coordinates, source-line bounds, previous context, and sparse context updates. Omitted keys inherit; explicit `None` clears.
- `iter_nodes()` yields coordinates with effective context; `iter_moves()` yields consecutive segments, including the initial move from `coming_from`. Empty paths return `ResultObject`.
- Parse sequentially with the existing feature parser and simulator. Preserve per-coordinate source lines when rewrites need to map back to G-code.
- Interpolate XY arcs using half the active extrusion width as chord tolerance; use the existing default when width is unavailable.
- Keep nominal layer Z separate from actual coordinate Z for variable-height paths.

## Geometry and Travel

- Scope extrusion-derived footprints by `(object, layer)`. Closed exterior-perimeter loops define boundaries; a nested loop is a hole only when other extrusion does not indicate occupancy.
- Use every consecutive XY segment for containment and crossing checks; coordinates alone do not establish object identity.
- Prefer crossing-free routes, then shorter routes. Crossings are allowed, and direct travel is the fallback when no footprint route can be constructed.
- Previous-wall crossings on a selected route may require a vertical Z-hop based on actual prior extrusion Z and `travel_zhop`.
- After wipes or object handoffs, use prior/following GPath context to resolve the actual source and destination when markers lag.
- Preserve simulator modal semantics and unrelated G-code unless the requested change calls for otherwise.

## ResultObject

`ResultObject` carries an unintended result and a readable message; it is not a success-shaped fallback or an exception.

## Learning

In sequential passes, use `iter_nodes()` once alongside `iter_moves()`; repeatedly calling `get_context(index)` can redo context reconstruction.
