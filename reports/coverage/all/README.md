# Benchmark archive coverage

Counts are descriptive. Missing cases are not failures. Machine labels are contributor-supplied, not verified independent hardware. Results are separated by protocol and platform; repeated campaigns within a machine contribute one median. Ratios are geometric means of host medians; memory is median signed byte reduction. Ranges and quartiles describe observed hosts, not population confidence intervals.

| Workload | Observed machine labels | Valid labels | Protocol/revision/platform rows |
|---|---:|---:|---:|
| `active_10` | 2 | 2 | 2 |
| `active_100` | 2 | 2 | 2 |
| `active_1000` | 2 | 2 | 2 |
| `active_10000` | 2 | 0 | 2 |
| `async_calls` | 3 | 3 | 31 |
| `async_tasks` | 3 | 3 | 31 |
| `calls_unprofiled` | 3 | 3 | 93 |
| `code_churn` | 1 | 1 | 2 |
| `cy_many_calls` | 3 | 3 | 31 |
| `cy_recursive` | 3 | 3 | 31 |
| `cy_tight_loop` | 3 | 3 | 31 |
| `dense_10` | 2 | 2 | 2 |
| `dense_100` | 2 | 2 | 2 |
| `dense_1000` | 2 | 2 | 2 |
| `dense_10000` | 2 | 2 | 2 |
| `disabled_decorator` | 1 | 1 | 2 |
| `dump_stats` | 1 | 1 | 2 |
| `enable_disable` | 3 | 3 | 31 |
| `exception_unwind` | 1 | 1 | 2 |
| `exceptions` | 1 | 1 | 2 |
| `extract_stats` | 1 | 1 | 2 |
| `first_profiler` | 3 | 3 | 31 |
| `format_stats` | 1 | 1 | 2 |
| `generators` | 3 | 3 | 31 |
| `graph_walk` | 1 | 1 | 2 |
| `hot_decorated` | 3 | 3 | 31 |
| `import_time` | 3 | 3 | 31 |
| `interleaved_profilers` | 1 | 1 | 2 |
| `json_pipeline` | 1 | 1 | 2 |
| `load_stats` | 1 | 1 | 2 |
| `many_calls` | 3 | 3 | 93 |
| `memory_observed_1000` | 1 | 1 | 2 |
| `memory_observed_10000` | 1 | 1 | 2 |
| `memory_registered_1000` | 1 | 1 | 2 |
| `memory_registered_10000` | 1 | 1 | 2 |
| `memory_sessions_1000` | 1 | 1 | 2 |
| `memory_sessions_10000` | 1 | 1 | 2 |
| `merge_stats` | 1 | 1 | 2 |
| `numeric_pipeline` | 1 | 1 | 2 |
| `object_dispatch` | 1 | 1 | 2 |
| `recursive` | 3 | 3 | 31 |
| `register_functions` | 1 | 1 | 2 |
| `registered_10` | 2 | 2 | 2 |
| `registered_100` | 2 | 2 | 2 |
| `registered_1000` | 2 | 2 | 2 |
| `registered_10000` | 2 | 0 | 2 |
| `selective_0` | 2 | 2 | 2 |
| `selective_1` | 2 | 2 | 2 |
| `selective_10` | 2 | 2 | 2 |
| `selective_100` | 2 | 2 | 2 |
| `selective_50` | 2 | 2 | 2 |
| `shallow_after_deep` | 3 | 3 | 31 |
| `sparse_10` | 2 | 2 | 2 |
| `sparse_100` | 2 | 2 | 2 |
| `sparse_1000` | 2 | 2 | 2 |
| `sparse_10000` | 2 | 2 | 2 |
| `thread_churn` | 3 | 1 | 31 |
| `threads_64` | 3 | 1 | 31 |
| `threads_8` | 3 | 1 | 31 |
| `threads_distinct` | 3 | 1 | 31 |
| `tight_loop` | 3 | 3 | 93 |
| `wrap_both` | 3 | 3 | 31 |

[Coverage CSV](coverage.csv) · [Matched pairs CSV](pairs.csv) · [Statistics CSV](statistics.csv) · [Full protocols and exclusions](summary.json)
