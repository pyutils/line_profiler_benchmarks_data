# Historical line_profiler performance

Campaign `9fcda540ddac4ffb9f9eb9ffda5fd71a` · machine `namek` · suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`

Manifest SHA-256: `39e4718e3f183f6d16a7b9b386ba43ea66d24ae3d842ee9685dd0fbd31903a77`

## Coverage

Environments: measured: **2**.

Measured cases: error: **12**, ok: **112**.

Each aggregate uses a fixed named cohort, with equal weight per case. No numeric aggregate is produced unless every member is valid. Invalid/skipped/error cases remain in the case CSV. These are descriptive results, not regression gates. Changes in the actual tracing backend and timer are part of default user experience.

Hardware: Intel(R) Xeon(R) CPU E5-2620 v4 @ 2.10GHz; CPU governor: schedutil. See structured report for all interpreter/build metadata.

Primary cohort (10 cases): `tight_loop`, `many_calls`, `calls_unprofiled`, `recursive`, `shallow_after_deep`, `generators`, `hot_decorated`, `wrap_both`, `async_calls`, `async_tasks`.

## Historical slowdown

Geometric mean of per-case median paired profiled/control runtime ratios (lower is better). L = legacy, M = monitoring.

### auto / off / auto

![slowdown](slowdown.svg)

![profiled-speedup](profiled-speedup.svg)

**Slowdown**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | 11.69× (M) |
| 7f9e6a1e1325 | 7.51× (M) |

**Profiled runtime speedup**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | 1.00× (M) |
| 7f9e6a1e1325 | 1.62× (M) |

**Added profiling time speedup**

| Release / revision | 3.13.13 |
|---|---:|
| 958d4a8dfa24 | 1.00× (M) |
| 7f9e6a1e1325 | 2.02× (M) |

## Individual workloads

Each plot uses only valid observations of the same workload definition. Added time is the median paired difference divided by that workload's units; negative values are retained. Units differ by workload. API operations use latency; memory uses differential RSS.

### auto / off / auto

| Workload | Metric | Plots |
|---|---|---|
| `tight_loop` | timing | [slowdown](cases/tight_loop-slowdown.svg), [added-per-unit](cases/tight_loop-added-per-unit.svg) |
| `many_calls` | timing | [slowdown](cases/many_calls-slowdown.svg), [added-per-unit](cases/many_calls-added-per-unit.svg) |
| `calls_unprofiled` | timing | [slowdown](cases/calls_unprofiled-slowdown.svg), [added-per-unit](cases/calls_unprofiled-added-per-unit.svg) |
| `recursive` | timing | [slowdown](cases/recursive-slowdown.svg), [added-per-unit](cases/recursive-added-per-unit.svg) |
| `shallow_after_deep` | timing | [slowdown](cases/shallow_after_deep-slowdown.svg), [added-per-unit](cases/shallow_after_deep-added-per-unit.svg) |
| `generators` | timing | [slowdown](cases/generators-slowdown.svg), [added-per-unit](cases/generators-added-per-unit.svg) |
| `hot_decorated` | timing | [slowdown](cases/hot_decorated-slowdown.svg), [added-per-unit](cases/hot_decorated-added-per-unit.svg) |
| `wrap_both` | timing | [slowdown](cases/wrap_both-slowdown.svg), [added-per-unit](cases/wrap_both-added-per-unit.svg) |
| `async_calls` | timing | [slowdown](cases/async_calls-slowdown.svg), [added-per-unit](cases/async_calls-added-per-unit.svg) |
| `async_tasks` | timing | [slowdown](cases/async_tasks-slowdown.svg), [added-per-unit](cases/async_tasks-added-per-unit.svg) |
| `threads_8` | timing | —, — |
| `threads_64` | timing | —, — |
| `thread_churn` | timing | —, — |
| `threads_distinct` | timing | —, — |
| `cy_tight_loop` | timing | [slowdown](cases/cy_tight_loop-slowdown.svg), [added-per-unit](cases/cy_tight_loop-added-per-unit.svg) |
| `cy_many_calls` | timing | [slowdown](cases/cy_many_calls-slowdown.svg), [added-per-unit](cases/cy_many_calls-added-per-unit.svg) |
| `cy_recursive` | timing | [slowdown](cases/cy_recursive-slowdown.svg), [added-per-unit](cases/cy_recursive-added-per-unit.svg) |
| `enable_disable` | timing | [slowdown](cases/enable_disable-slowdown.svg), [added-per-unit](cases/enable_disable-added-per-unit.svg) |
| `import_time` | timing | [slowdown](cases/import_time-slowdown.svg), [added-per-unit](cases/import_time-added-per-unit.svg) |
| `first_profiler` | timing | [slowdown](cases/first_profiler-slowdown.svg), [added-per-unit](cases/first_profiler-added-per-unit.svg) |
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
| `exceptions` | timing | [slowdown](cases/exceptions-slowdown.svg), [added-per-unit](cases/exceptions-added-per-unit.svg) |
| `exception_unwind` | timing | [slowdown](cases/exception_unwind-slowdown.svg), [added-per-unit](cases/exception_unwind-added-per-unit.svg) |
| `code_churn` | timing | [slowdown](cases/code_churn-slowdown.svg), [added-per-unit](cases/code_churn-added-per-unit.svg) |
| `interleaved_profilers` | timing | [slowdown](cases/interleaved_profilers-slowdown.svg), [added-per-unit](cases/interleaved_profilers-added-per-unit.svg) |
| `json_pipeline` | timing | [slowdown](cases/json_pipeline-slowdown.svg), [added-per-unit](cases/json_pipeline-added-per-unit.svg) |
| `graph_walk` | timing | [slowdown](cases/graph_walk-slowdown.svg), [added-per-unit](cases/graph_walk-added-per-unit.svg) |
| `object_dispatch` | timing | [slowdown](cases/object_dispatch-slowdown.svg), [added-per-unit](cases/object_dispatch-added-per-unit.svg) |
| `numeric_pipeline` | timing | [slowdown](cases/numeric_pipeline-slowdown.svg), [added-per-unit](cases/numeric_pipeline-added-per-unit.svg) |
| `register_functions` | api | [latency](cases/register_functions-latency.svg) |
| `extract_stats` | api | [latency](cases/extract_stats-latency.svg) |
| `dump_stats` | api | [latency](cases/dump_stats-latency.svg) |
| `load_stats` | api | [latency](cases/load_stats-latency.svg) |
| `format_stats` | api | [latency](cases/format_stats-latency.svg) |
| `merge_stats` | api | [latency](cases/merge_stats-latency.svg) |
| `disabled_decorator` | timing | [slowdown](cases/disabled_decorator-slowdown.svg), [added-per-unit](cases/disabled_decorator-added-per-unit.svg) |
| `memory_registered_1000` | memory | [retained-rss](cases/memory_registered_1000-retained-rss.svg), [peak-rss](cases/memory_registered_1000-peak-rss.svg), [released-rss](cases/memory_registered_1000-released-rss.svg) |
| `memory_registered_10000` | memory | [retained-rss](cases/memory_registered_10000-retained-rss.svg), [peak-rss](cases/memory_registered_10000-peak-rss.svg), [released-rss](cases/memory_registered_10000-released-rss.svg) |
| `memory_observed_1000` | memory | [retained-rss](cases/memory_observed_1000-retained-rss.svg), [peak-rss](cases/memory_observed_1000-peak-rss.svg), [released-rss](cases/memory_observed_1000-released-rss.svg) |
| `memory_observed_10000` | memory | [retained-rss](cases/memory_observed_10000-retained-rss.svg), [peak-rss](cases/memory_observed_10000-peak-rss.svg), [released-rss](cases/memory_observed_10000-released-rss.svg) |
| `memory_sessions_1000` | memory | [retained-rss](cases/memory_sessions_1000-retained-rss.svg), [peak-rss](cases/memory_sessions_1000-peak-rss.svg), [released-rss](cases/memory_sessions_1000-released-rss.svg) |
| `memory_sessions_10000` | memory | [retained-rss](cases/memory_sessions_10000-retained-rss.svg), [peak-rss](cases/memory_sessions_10000-peak-rss.svg), [released-rss](cases/memory_sessions_10000-released-rss.svg) |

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
