---
name: python-match-case
description: Use Python 3.10+ match/case structural pattern matching for clear, exhaustive dispatch and shape validation.
---

# Python Match-Case

Use `match/case` when dispatch depends on distinct values or shapes, such as commands, enums, tuples, mappings, or typed results. Prefer `if/elif` for simple booleans, ranges, and one-off predicates; do not convert a chain just to use pattern matching.

## Guidelines

- Match the narrowest meaningful shape; put extra conditions in guards.
- Remember that matching stops at the first case, bare names capture values, and `_` matches anything.
- For user or file input, handle unknown and malformed shapes explicitly; validate captured types and values.
- Keep each case focused. Extract substantial work into a helper.
- Use Python 3.10+ syntax supported by the repository's tested interpreters; run the narrowest relevant tests.

```python
parts = line.partition(";")[0].split()
match parts:
    case ["G0" | "G1", *arguments]:
        process_move(arguments)
    case ["G2" | "G3", *arguments]:
        process_arc(arguments)
    case _:
        preserve_or_report(line)
```

Strip comments and validate numeric fields before converting G-code arguments. Use constants or enums when command values are already centralized.
