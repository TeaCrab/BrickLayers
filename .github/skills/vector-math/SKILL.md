---
name: vector-math
description: Use robust 2-D vector and segment geometry for GPath routing, footprint checks, and spatial queries.
---

# Vector Math

Use for XY points, vectors, segments, polygons, projections, intersections, and spatial queries. Keep points consistently represented as `(x, y)` tuples or the existing point type.

- Use `math.hypot(dx, dy)` for lengths and squared lengths for comparisons. Dot products support projections; 2-D cross products support orientation and intersection tests.
- Project onto a segment by dividing the offset dot direction by squared segment length, then clamp to `[0, 1]`. Handle zero-length segments explicitly.
- Reject segment pairs by bounding boxes before exact intersection tests. Use a scale-appropriate epsilon and handle collinear overlap separately.
- Define consistent point-in-polygon behavior for boundaries and horizontal/vertical edges. Check containment and clearance separately.
- Spatial bins narrow candidate edges; exact geometry checks still decide containment, crossing, and clearance.
- Use GPath-interpolated XY arc points for travel checks. BrickLayers' `0.5 mm` coincidence tolerance is not bead clearance.
- Prefer explicit object identity over inferring it from overlapping XY bounds; preserve coordinate precision unless output formatting requires rounding.
