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
| v4.1.3 | 0.85× (L) | 0.79× (L) | 0.62× (L) | — | — |
| v4.2.0 | 0.73× (L) | 0.72× (L) | 0.60× (L) | 0.51× (L) | — |
| v5.0.2 | 0.77× (L) | 0.83× (L) | 0.47× (M) | 0.34× (M) | 0.34× (M) |
| v5.1.0 | 0.77× (L) | 0.82× (L) | 0.43× (M) | 0.34× (M) | 0.35× (M) |
| 958d4a8dfa24 | 1.00× (L) | 1.00× (L) | 1.00× (M) | 1.00× (M) | 1.00× (M) |
| HEAD | 1.73× (L) | 1.86× (L) | 1.69× (M) | 1.34× (M) | 1.43× (M) |

**Added profiling time speedup**

| Release / revision | 3.10.16 | 3.11.13 | 3.12.13 | 3.13.13 | 3.14.2 |
|---|---:|---:|---:|---:|---:|
| v4.1.3 | 0.83× (L) | 0.76× (L) | 0.45× (L) | — | — |
| v4.2.0 | 0.70× (L) | 0.69× (L) | 0.43× (L) | 0.35× (L) | — |
| v5.0.2 | 0.76× (L) | 0.80× (L) | 0.32× (M) | 0.22× (M) | 0.22× (M) |
| v5.1.0 | 0.75× (L) | 0.79× (L) | 0.29× (M) | 0.22× (M) | 0.22× (M) |
| 958d4a8dfa24 | 1.00× (L) | 1.00× (L) | 1.00× (M) | 1.00× (M) | 1.00× (M) |
| HEAD | 3.15× (L) | 2.65× (L) | 2.22× (M) | 1.46× (M) | 1.49× (M) |

Speedups use the geometric mean of matched baseline/current case medians (higher is better). Baseline: `958d4a8dfa242f6c1d601bade6d493f9f466a518`. Added-time speedup is blank if any matched case has nonpositive paired median overhead. An interpreter column is descriptive across release/backend changes; do not pool columns.

## Download data

[Cohort aggregates](rollup.csv) · [All case results and status](cases.csv) · [Structured report](summary.json)

Raw measurement paths, run IDs, exact target commits, backend/timer and cohort membership are retained in these outputs. Regenerate from the archived manifest, rather than editing generated numbers. Failure diagnostics may contain local paths; inspect before publication.
