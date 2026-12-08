# Historical line_profiler performance

Campaign `50bfc28b99014236ae9c593734953532` · machine `toothbrush` · suite `c242cced8c7a09f623b053fddd7aace1cc88cbc9582a42f313d1c156ebc3f6df`

Manifest SHA-256: `56d7056e321fceb4028b0518664f7dd42d7f160e801555c25d08bf13059fe3cd`

## Coverage

Environments: measured: **62**, not-selected: **46**.

Measured cases: ok: **186**.

Each aggregate uses a fixed named cohort, with equal weight per case. No numeric aggregate is produced unless every member is valid. Invalid/skipped/error cases remain in the case CSV. These are descriptive results, not regression gates. Changes in the actual tracing backend and timer are part of default user experience.

Hardware: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz; CPU governor: powersave. See structured report for all interpreter/build metadata.

Primary cohort (3 cases): `tight_loop`, `many_calls`, `calls_unprofiled`.

## Historical slowdown

Geometric mean of per-case median paired profiled/control runtime ratios (lower is better). L = legacy, M = monitoring.

### auto / off / auto

![slowdown](slowdown.svg)

![profiled-speedup](profiled-speedup.svg)

**Slowdown**

| Release / revision | 3.6.15 | 3.7.17 | 3.8.20 | 3.9.25 | 3.10.22 | 3.11.18 | 3.12.16 | 3.13.18 | 3.14.10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 3.0.2 | 12.06× (L) | 12.08× (L) | 11.98× (L) | — | — | — | — | — | — |
| 3.2.5 | 12.34× (L) | 12.07× (L) | 11.82× (L) | 12.55× (L) | — | — | — | — | — |
| v3.3.1 | 12.37× (L) | 12.15× (L) | 11.81× (L) | 12.26× (L) | — | — | — | — | — |
| v3.4.0 | 12.39× (L) | 11.86× (L) | 11.60× (L) | 12.48× (L) | 10.94× (L) | — | — | — | — |
| v3.5.1 | 12.70× (L) | 12.00× (L) | 11.74× (L) | 12.33× (L) | 10.67× (L) | — | — | — | — |
| v4.0.3 | 6.62× (L) | 7.53× (L) | 6.53× (L) | 6.72× (L) | 7.64× (L) | 12.65× (L) | — | — | — |
| v4.1.3 | 7.07× (L) | 6.88× (L) | 7.04× (L) | 6.92× (L) | 7.84× (L) | 13.22× (L) | 9.39× (L) | — | — |
| v4.2.0 | — | — | 7.02× (L) | 7.27× (L) | 8.30× (L) | 12.60× (L) | 9.67× (L) | 9.06× (L) | — |
| v5.0.2 | — | — | 7.46× (L) | 8.09× (L) | 8.40× (L) | 12.83× (L) | 18.05× (M) | 21.66× (M) | 23.20× (M) |
| v5.1.0 | — | — | — | — | 8.37× (L) | 12.43× (L) | 17.38× (M) | 20.73× (M) | 22.72× (M) |
| 958d4a8dfa24 | — | — | — | — | 6.02× (L) | 8.98× (L) | 3.69× (M) | 3.54× (M) | 3.44× (M) |
| HEAD | — | — | — | — | 2.47× (L) | 3.17× (L) | 2.31× (M) | 2.32× (M) | 2.33× (M) |

**Profiled runtime speedup**

| Release / revision | 3.6.15 | 3.7.17 | 3.8.20 | 3.9.25 | 3.10.22 | 3.11.18 | 3.12.16 | 3.13.18 | 3.14.10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 3.0.2 | 1.00× (L) | 1.00× (L) | 1.00× (L) | — | — | — | — | — | — |
| 3.2.5 | — | 0.97× (L) | 0.87× (L) | 1.00× (L) | — | — | — | — | — |
| v3.3.1 | 1.01× (L) | 1.01× (L) | 1.03× (L) | 1.05× (L) | — | — | — | — | — |
| v3.4.0 | 1.03× (L) | 1.04× (L) | 1.03× (L) | 1.05× (L) | 1.00× (L) | — | — | — | — |
| v3.5.1 | — | — | — | — | — | — | — | — | — |
| v4.0.3 | — | — | — | — | — | 1.00× (L) | — | — | — |
| v4.1.3 | — | — | — | — | — | — | 1.00× (L) | — | — |
| v4.2.0 | — | — | — | — | — | — | 1.18× (L) | 1.00× (L) | — |
| v5.0.2 | — | — | — | — | — | — | — | — | 1.00× (M) |
| v5.1.0 | — | — | — | — | — | — | — | — | 1.08× (M) |
| 958d4a8dfa24 | — | — | — | — | — | — | — | — | 6.26× (M) |
| HEAD | — | — | — | — | — | — | — | — | 10.03× (M) |

**Added profiling time speedup**

| Release / revision | 3.6.15 | 3.7.17 | 3.8.20 | 3.9.25 | 3.10.22 | 3.11.18 | 3.12.16 | 3.13.18 | 3.14.10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 3.0.2 | 1.00× (L) | 1.00× (L) | 1.00× (L) | — | — | — | — | — | — |
| 3.2.5 | — | 0.97× (L) | 0.87× (L) | 1.00× (L) | — | — | — | — | — |
| v3.3.1 | 1.01× (L) | 1.01× (L) | 1.02× (L) | 1.06× (L) | — | — | — | — | — |
| v3.4.0 | 1.03× (L) | 1.04× (L) | 1.03× (L) | 1.06× (L) | 1.00× (L) | — | — | — | — |
| v3.5.1 | — | — | — | — | — | — | — | — | — |
| v4.0.3 | — | — | — | — | — | 1.00× (L) | — | — | — |
| v4.1.3 | — | — | — | — | — | — | 1.00× (L) | — | — |
| v4.2.0 | — | — | — | — | — | — | 1.19× (L) | 1.00× (L) | — |
| v5.0.2 | — | — | — | — | — | — | — | — | 1.00× (M) |
| v5.1.0 | — | — | — | — | — | — | — | — | 1.09× (M) |
| 958d4a8dfa24 | — | — | — | — | — | — | — | — | 12.20× (M) |
| HEAD | — | — | — | — | — | — | — | — | 26.34× (M) |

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
