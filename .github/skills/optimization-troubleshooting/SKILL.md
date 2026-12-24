---
name: optimization-troubleshooting
description: Optimize performance and diagnose failures with cache-first, evidence-led, user-guided changes.
---

# Optimization and Troubleshooting

Use for slow code, repeated work, cache-related failures, or bugs with multiple plausible fixes. Treat recommendations as defaults and discuss behavior-changing trade-offs with the user.

## Diagnose

- Reproduce when practical; inspect the failing input, state, cache population, keys, lookup scope, and invalidation before adding runtime checks.
- Establish a baseline and locate repeated or dominant work before optimizing.
- Profile to find hot spots, but compare performance using repeated uninstrumented runs on representative input. Call counts alone do not prove a speedup.

## Change and Verify

- Prefer cached or precomputed results when reuse justifies their memory cost; scope and invalidate them correctly.
- Compare robust and compatible approaches for correctness, time, and memory. Confirm with output/safety checks and focused differential tests.
- Reuse an available project interpreter and installed dependencies; install or restore only when required.
- Surface unresolved failures explicitly. Ask before choosing among fixes that change behavior or safety.
