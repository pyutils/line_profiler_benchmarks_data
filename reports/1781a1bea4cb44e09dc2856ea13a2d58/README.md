# Historical line_profiler performance

Campaign `1781a1bea4cb44e09dc2856ea13a2d58` · machine `toothbrush` · suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`

Manifest SHA-256: `2a4f3b4445b6bd3b03ed57d223e52efc709fdfa0455bcb6637aebe5e5efcb6e3`

## Coverage

Environments: measured: **2**.

Measured cases: error: **4**, ok: **38**.

Each aggregate uses a fixed named cohort, with equal weight per case. No numeric aggregate is produced unless every member is valid. Invalid/skipped/error cases remain in the case CSV. These are descriptive results, not regression gates. Changes in the actual tracing backend and timer are part of default user experience.

Hardware: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz; CPU governor: powersave. See structured report for all interpreter/build metadata.

Primary cohort (21 cases): `registered_10`, `registered_100`, `registered_1000`, `registered_10000`, `active_10`, `active_100`, `active_1000`, `active_10000`, `dense_10`, `dense_100`, `dense_1000`, `dense_10000`, `sparse_10`, `sparse_100`, `sparse_1000`, `sparse_10000`, `selective_0`, `selective_1`, `selective_10`, `selective_50`, `selective_100`.

## Historical slowdown

Geometric mean of per-case median paired profiled/control runtime ratios (lower is better). L = legacy, M = monitoring.

### auto / off / auto

**Slowdown**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | — |
| 7f9e6a1e1325 | — |

**Profiled runtime speedup**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | — |
| 7f9e6a1e1325 | — |

**Added profiling time speedup**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | — |
| 7f9e6a1e1325 | — |

## Individual workloads

Each plot uses only valid observations of the same workload definition. Added time is the median paired difference divided by that workload's units; negative values are retained. Units differ by workload. API operations use latency; memory uses differential RSS.

### auto / off / auto

| Workload | Metric | Plots |
|---|---|---|
| `registered_10` | timing | [slowdown](cases/registered_10-slowdown.svg), [added-per-unit](cases/registered_10-added-per-unit.svg) |
| `registered_100` | timing | [slowdown](cases/registered_100-slowdown.svg), [added-per-unit](cases/registered_100-added-per-unit.svg) |
| `registered_1000` | timing | [slowdown](cases/registered_1000-slowdown.svg), [added-per-unit](cases/registered_1000-added-per-unit.svg) |
| `registered_10000` | timing | —, — |
| `active_10` | timing | [slowdown](cases/active_10-slowdown.svg), [added-per-unit](cases/active_10-added-per-unit.svg) |
| `active_100` | timing | [slowdown](cases/active_100-slowdown.svg), [added-per-unit](cases/active_100-added-per-unit.svg) |
| `active_1000` | timing | [slowdown](cases/active_1000-slowdown.svg), [added-per-unit](cases/active_1000-added-per-unit.svg) |
| `active_10000` | timing | —, — |
| `dense_10` | timing | [slowdown](cases/dense_10-slowdown.svg), [added-per-unit](cases/dense_10-added-per-unit.svg) |
| `dense_100` | timing | [slowdown](cases/dense_100-slowdown.svg), [added-per-unit](cases/dense_100-added-per-unit.svg) |
| `dense_1000` | timing | [slowdown](cases/dense_1000-slowdown.svg), [added-per-unit](cases/dense_1000-added-per-unit.svg) |
| `dense_10000` | timing | [slowdown](cases/dense_10000-slowdown.svg), [added-per-unit](cases/dense_10000-added-per-unit.svg) |
| `sparse_10` | timing | [slowdown](cases/sparse_10-slowdown.svg), [added-per-unit](cases/sparse_10-added-per-unit.svg) |
| `sparse_100` | timing | [slowdown](cases/sparse_100-slowdown.svg), [added-per-unit](cases/sparse_100-added-per-unit.svg) |
| `sparse_1000` | timing | [slowdown](cases/sparse_1000-slowdown.svg), [added-per-unit](cases/sparse_1000-added-per-unit.svg) |
| `sparse_10000` | timing | [slowdown](cases/sparse_10000-slowdown.svg), [added-per-unit](cases/sparse_10000-added-per-unit.svg) |
| `selective_0` | timing | [slowdown](cases/selective_0-slowdown.svg), [added-per-unit](cases/selective_0-added-per-unit.svg) |
| `selective_1` | timing | [slowdown](cases/selective_1-slowdown.svg), [added-per-unit](cases/selective_1-added-per-unit.svg) |
| `selective_10` | timing | [slowdown](cases/selective_10-slowdown.svg), [added-per-unit](cases/selective_10-added-per-unit.svg) |
| `selective_50` | timing | [slowdown](cases/selective_50-slowdown.svg), [added-per-unit](cases/selective_50-added-per-unit.svg) |
| `selective_100` | timing | [slowdown](cases/selective_100-slowdown.svg), [added-per-unit](cases/selective_100-added-per-unit.svg) |

## Scaling curves

Each series is one revision, Python version and instrumentation policy. Fixed-size case definitions; gaps indicate unmeasured points. Ratio is median paired profiled/control time.

[active scaling / Python 3.13.13 / auto/off/auto](scaling/active-1.svg)

[dense scaling / Python 3.13.13 / auto/off/auto](scaling/dense-1.svg)

[registered scaling / Python 3.13.13 / auto/off/auto](scaling/registered-1.svg)

[selective scaling / Python 3.13.13 / auto/off/auto](scaling/selective-1.svg)

[sparse scaling / Python 3.13.13 / auto/off/auto](scaling/sparse-1.svg)

API: median operation duration against a no-op control, not a slowdown. Memory: signed median differential RSS growth in independent fresh processes, not a Python allocation count.

Speedups use the geometric mean of matched baseline/current case medians (higher is better). Baseline: `first complete target in each Python/policy/cohort`. Added-time speedup is blank if any matched case has nonpositive paired median overhead. An interpreter column is descriptive across release/backend changes; do not pool columns.

## Download data

[Cohort aggregates](rollup.csv) · [All case results and status](cases.csv) · [Structured report](summary.json)

Raw measurement paths, run IDs, exact target commits, backend/timer and cohort membership are retained in these outputs. Regenerate from the archived manifest, rather than editing generated numbers. Failure diagnostics may contain local paths; inspect before publication.
