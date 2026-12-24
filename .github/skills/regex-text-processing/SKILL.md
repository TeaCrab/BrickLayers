---
name: regex-text-processing
description: Parse structured text safely with focused regular expressions, anchors, named groups, and minimal fallback logic.
---

# Regex Text Processing

Use for G-code comments, metadata, configuration, and other line-oriented text.

- Choose the simplest reliable parser: exact match, `startswith()`, `partition()`, or `split()` for fixed formats; regex when formats vary or captures need validation.
- Anchor patterns to the expected line shape. Compile patterns reused across calls and use named groups for meaningful fields.
- Validate captured values, numeric formats, and units. Report malformed input or use an explicit documented fallback.
- Separate G-code commands from inline comments before parsing parameters. Preserve original text outside the requested change.
- Do not infer object identity from coordinates or broad substring matches.
- Test a representative valid line and a malformed or unknown case.

```python
match = re.match(
    r"^\s*;\s*print_sequence\s*[:=]\s*(.*?)\s*$",
    line,
    re.I,
)
```
