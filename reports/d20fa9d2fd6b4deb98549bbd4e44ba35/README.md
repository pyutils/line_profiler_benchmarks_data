# Historical line_profiler performance

Campaign `d20fa9d2fd6b4deb98549bbd4e44ba35` · machine `toothbrush` · suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`

Manifest SHA-256: `2983c56be57073e243dceb347fb966d01d5047186919b8ac2e01b1a19ed3ce64`

## Coverage

Environments: measured: **27**, not-selected: **3**.

Measured cases: error: **48**, invalid: **9**, ok: **465**, skipped: **18**.

Each aggregate uses a fixed named cohort, with equal weight per case. No numeric aggregate is produced unless every member is valid. Invalid/skipped/error cases remain in the case CSV. These are descriptive results, not regression gates. Changes in the actual tracing backend and timer are part of default user experience.

Hardware: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz; CPU governor: powersave. See structured report for all interpreter/build metadata.

Primary cohort (10 cases): `tight_loop`, `many_calls`, `calls_unprofiled`, `recursive`, `shallow_after_deep`, `generators`, `hot_decorated`, `wrap_both`, `async_calls`, `async_tasks`.

## Historical slowdown

Geometric mean of per-case median paired profiled/control runtime ratios (lower is better). L = legacy, M = monitoring.

### auto / off / auto

![slowdown](slowdown.svg)

![profiled-speedup](profiled-speedup.svg)

**Slowdown**

| Release / revision | 3.10.16 | 3.11.13 | 3.12.13 | 3.13.13 | 3.14.2 |
|---|---:|---:|---:|---:|---:|
| v4.1.3 | 9.78× (L) | 12.77× (L) | 21.84× (L) | — | — |
| v4.2.0 | 10.34× (L) | 14.43× (L) | 21.91× (L) | 23.64× (L) | — |
| v5.0.2 | 9.24× (L) | 12.44× (L) | 31.80× (M) | 34.79× (M) | 40.91× (M) |
| v5.1.0 | 9.50× (L) | 12.33× (L) | 32.42× (M) | 32.83× (M) | 41.60× (M) |
| 958d4a8dfa24 | 7.87× (L) | 10.09× (L) | 13.09× (M) | 13.00× (M) | 14.30× (M) |
| HEAD | 4.33× (L) | 5.61× (L) | 8.51× (M) | 8.51× (M) | 9.47× (M) |

**Profiled runtime speedup**

| Release / revision | 3.10.16 | 3.11.13 | 3.12.13 | 3.13.13 | 3.14.2 |
|---|---:|---:|---:|---:|---:|
| v4.1.3 | 1.00× (L) | 1.00× (L) | 1.00× (L) | — | — |
| v4.2.0 | 0.86× (L) | 0.91× (L) | 0.97× (L) | 1.00× (L) | — |
| v5.0.2 | 0.91× (L) | 1.05× (L) | 0.76× (M) | 0.67× (M) | 1.00× (M) |
| v5.1.0 | 0.91× (L) | 1.04× (L) | 0.69× (M) | 0.66× (M) | 1.03× (M) |
| 958d4a8dfa24 | 1.18× (L) | 1.27× (L) | 1.61× (M) | 1.97× (M) | 2.91× (M) |
| HEAD | 2.05× (L) | 2.37× (L) | 2.72× (M) | 2.65× (M) | 4.15× (M) |

**Added profiling time speedup**

| Release / revision | 3.10.16 | 3.11.13 | 3.12.13 | 3.13.13 | 3.14.2 |
|---|---:|---:|---:|---:|---:|
| v4.1.3 | 1.00× (L) | 1.00× (L) | 1.00× (L) | — | — |
| v4.2.0 | 0.85× (L) | 0.91× (L) | 0.97× (L) | 1.00× (L) | — |
| v5.0.2 | 0.92× (L) | 1.05× (L) | 0.73× (M) | 0.63× (M) | 1.00× (M) |
| v5.1.0 | 0.91× (L) | 1.04× (L) | 0.65× (M) | 0.63× (M) | 1.03× (M) |
| 958d4a8dfa24 | 1.21× (L) | 1.31× (L) | 2.25× (M) | 2.83× (M) | 4.61× (M) |
| HEAD | 3.82× (L) | 3.48× (L) | 5.00× (M) | 4.13× (M) | 6.85× (M) |

## Individual workloads

Each plot uses only valid observations of the same workload definition. Added time is the median paired difference divided by that workload's units; negative values are retained. Units differ by workload.

### auto / off / auto

| Workload | Slowdown | Added ns / unit |
|---|---|---|
| `tight_loop` | [plot](cases/tight_loop-slowdown.svg) | [plot](cases/tight_loop-added-per-unit.svg) |
| `many_calls` | [plot](cases/many_calls-slowdown.svg) | [plot](cases/many_calls-added-per-unit.svg) |
| `calls_unprofiled` | [plot](cases/calls_unprofiled-slowdown.svg) | [plot](cases/calls_unprofiled-added-per-unit.svg) |
| `recursive` | [plot](cases/recursive-slowdown.svg) | [plot](cases/recursive-added-per-unit.svg) |
| `shallow_after_deep` | [plot](cases/shallow_after_deep-slowdown.svg) | [plot](cases/shallow_after_deep-added-per-unit.svg) |
| `generators` | [plot](cases/generators-slowdown.svg) | [plot](cases/generators-added-per-unit.svg) |
| `hot_decorated` | [plot](cases/hot_decorated-slowdown.svg) | [plot](cases/hot_decorated-added-per-unit.svg) |
| `wrap_both` | [plot](cases/wrap_both-slowdown.svg) | [plot](cases/wrap_both-added-per-unit.svg) |
| `async_calls` | [plot](cases/async_calls-slowdown.svg) | [plot](cases/async_calls-added-per-unit.svg) |
| `async_tasks` | [plot](cases/async_tasks-slowdown.svg) | [plot](cases/async_tasks-added-per-unit.svg) |
| `threads_8` | [plot](cases/threads_8-slowdown.svg) | [plot](cases/threads_8-added-per-unit.svg) |
| `threads_64` | [plot](cases/threads_64-slowdown.svg) | [plot](cases/threads_64-added-per-unit.svg) |
| `thread_churn` | [plot](cases/thread_churn-slowdown.svg) | [plot](cases/thread_churn-added-per-unit.svg) |
| `threads_distinct` | [plot](cases/threads_distinct-slowdown.svg) | [plot](cases/threads_distinct-added-per-unit.svg) |
| `cy_tight_loop` | [plot](cases/cy_tight_loop-slowdown.svg) | [plot](cases/cy_tight_loop-added-per-unit.svg) |
| `cy_many_calls` | [plot](cases/cy_many_calls-slowdown.svg) | [plot](cases/cy_many_calls-added-per-unit.svg) |
| `cy_recursive` | [plot](cases/cy_recursive-slowdown.svg) | [plot](cases/cy_recursive-added-per-unit.svg) |
| `enable_disable` | [plot](cases/enable_disable-slowdown.svg) | [plot](cases/enable_disable-added-per-unit.svg) |
| `import_time` | [plot](cases/import_time-slowdown.svg) | [plot](cases/import_time-added-per-unit.svg) |
| `first_profiler` | [plot](cases/first_profiler-slowdown.svg) | [plot](cases/first_profiler-added-per-unit.svg) |

Speedups use the geometric mean of matched baseline/current case medians (higher is better). Baseline: `first complete target in each Python/policy/cohort`. Added-time speedup is blank if any matched case has nonpositive paired median overhead. An interpreter column is descriptive across release/backend changes; do not pool columns.

## Download data

[Cohort aggregates](rollup.csv) · [All case results and status](cases.csv) · [Structured report](summary.json)

Raw measurement paths, run IDs, exact target commits, backend/timer and cohort membership are retained in these outputs. Regenerate from the archived manifest, rather than editing generated numbers. Failure diagnostics may contain local paths; inspect before publication.
