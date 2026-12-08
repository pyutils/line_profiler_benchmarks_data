# Historical line_profiler performance

Campaign `2d5d87ed22c145e1a781fbe6cb09f18f` · machine `toothbrush` · suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`

Manifest SHA-256: `629a4234ef0d73c7f3c3097339751cb9d0ed4bc34a5a0d3595de8799735ffb18`

## Coverage

Environments: measured: **2**.

Measured cases: ok: **6**.

Each aggregate uses a fixed named cohort, with equal weight per case. No numeric aggregate is produced unless every member is valid. Invalid/skipped/error cases remain in the case CSV. These are descriptive results, not regression gates. Changes in the actual tracing backend and timer are part of default user experience.

Hardware: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz; CPU governor: powersave. See structured report for all interpreter/build metadata.

Primary cohort (3 cases): `tight_loop`, `many_calls`, `calls_unprofiled`.

## Historical slowdown

Geometric mean of per-case median paired profiled/control runtime ratios (lower is better). L = legacy, M = monitoring.

### auto / off / auto

![slowdown](slowdown.svg)

![profiled-speedup](profiled-speedup.svg)

**Slowdown**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | 4.02× (M) |
| 7f9e6a1e1325 | 2.69× (M) |

**Profiled runtime speedup**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | 1.00× (M) |
| 7f9e6a1e1325 | 1.56× (M) |

**Added profiling time speedup**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | 1.00× (M) |
| 7f9e6a1e1325 | 1.90× (M) |

## Individual workloads

Each plot uses only valid observations of the same workload definition. Added time is the median paired difference divided by that workload's units; negative values are retained. Units differ by workload. API operations use latency; memory uses differential RSS.

### auto / off / auto

| Workload | Metric | Plots |
|---|---|---|
| `tight_loop` | timing | [slowdown](cases/tight_loop-slowdown.svg), [added-per-unit](cases/tight_loop-added-per-unit.svg) |
| `many_calls` | timing | [slowdown](cases/many_calls-slowdown.svg), [added-per-unit](cases/many_calls-added-per-unit.svg) |
| `calls_unprofiled` | timing | [slowdown](cases/calls_unprofiled-slowdown.svg), [added-per-unit](cases/calls_unprofiled-added-per-unit.svg) |

API: median operation duration against a no-op control, not a slowdown. Memory: signed median differential RSS growth in independent fresh processes, not a Python allocation count.

Speedups use the geometric mean of matched baseline/current case medians (higher is better). Baseline: `first complete target in each Python/policy/cohort`. Added-time speedup is blank if any matched case has nonpositive paired median overhead. An interpreter column is descriptive across release/backend changes; do not pool columns.

## Download data

[Cohort aggregates](rollup.csv) · [All case results and status](cases.csv) · [Structured report](summary.json)

Raw measurement paths, run IDs, exact target commits, backend/timer and cohort membership are retained in these outputs. Regenerate from the archived manifest, rather than editing generated numbers. Failure diagnostics may contain local paths; inspect before publication.
