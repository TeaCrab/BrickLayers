---
name: gcode-post-processing
description: Modify and validate BrickLayers' object-, layer-, and Z-aware G-code pipeline.
---

# G-code Post-processing

Use for the G-code parser, simulator, GPath geometry and routing, CLI, and related tests. For profiling or failure triage, see `optimization-troubleshooting`.

## Pipeline

- `collect_gpath_geometry()` parses paths and builds object/layer geometry before processing.
- Keep `GCodeFeature` (slicer intent) separate from `GCodeSimulator` (position, extrusion, and modal state).
- The CLI parses generated output for the final travel pass and writes atomically after routing completes.
- Prefer active modules over archived implementations; use `.obso/` only as historical reference.

## Negotiable Defaults

- Scope footprints and caches by object and layer; use the nearest preceding non-empty footprint when appropriate.
- Build footprints from closed exterior/overhang perimeter paths. Infer holes from nested exterior loops only when other extrusion does not show the area is occupied.
- Check the current footprint plus `-avoidPreviousLayers` prior footprints (default `3`). Use the shared deduplicated layer window for routing and previous-wall detection; retain occlusion only when a newer footprint contains the whole move in one region.
- Prefer routes with no footprint crossings, then choose the shortest. Crossings are allowed; if no footprint route can be built, fall back to a direct move.
- When the selected route crosses a prior wall, lift before XY motion by `travel_zhop` (default `0.4 mm`) above the highest actual extrusion Z, then return to destination Z.
- Movement kind comes from simulator extrusion state, not feature name; ironing travel is eligible for the same checks.
- Preserve modal state, feed rates, machine commands, and unrelated comments unless the task requires otherwise. Usually exclude post-print parking and leave infill-first mode unchanged.
- Keep variable-Z loops associated with their source layer unless next-layer fit checks justify moving them.

## Validation

Run focused tests during iteration; for pipeline changes, run:

```powershell
python -m unittest discover -s sample_tests -p "test_*.py"
```

Compare only intended G-code sections. Before processing user-supplied output, check for BrickLayers' generated header or safe-travel markers; confirm intent if it may already be processed.

## Learnings

- External and overhang perimeter paths can split one loop. Join contiguous pieces with a tolerance informed by closure tolerance and bead width; rerun routing to a bounded fixed point after rewrites.
- Reordering can add `; CHANGE_LAYER` markers, so processed layer numbers may differ from source labels.
- For sequential per-coordinate work, traverse `iter_nodes()` with `iter_moves()` rather than rebuilding context at each index.
