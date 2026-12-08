# Matched cross-machine comparison

Baseline: `958d4a8dfa242f6c1d601bade6d493f9f466a518`

Candidate: `7f9e6a1e1325e4450ffdedeb10cb2afb5f5aade0`

Fixed cohort: `tight_loop`, `many_calls`, `calls_unprofiled`.

Each pair is measured within one campaign/environment. Speedups use equal case weight (geometric mean), then median across repeat campaigns of a machine, then equal machine weight (geometric mean). No raw timings are pooled. This is descriptive, not a population estimate or regression gate. A single-machine group is not cross-machine evidence. Native and Docker protocols, Python patch versions, instrumentation policies, suite fingerprints and Docker base digests are kept separate. Different hardware/OS and compiler builds remain visible; Docker OS means the container OS, not its host OS. Timer changes under the requested policy are part of the user-visible result.

Matched campaign pairs: 11. Excluded cells/campaigns/configurations: 4.

## Group 1: Python 3.11.18 / docker

Suite `c242cced8c7a09f623b053fddd7aace1cc88cbc9582a42f313d1c156ebc3f6df`; policy `auto/off/auto`; backend `legacy` to `legacy`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 2.938× | 2.829× | 1.087× | 2.938–2.938× |
| Linux x86_64 | 1 | 2.938× | 2.829× | 1.087× | 2.938–2.938× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 2.938× | 2.829× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 2: Python 3.10.22 / docker

Suite `c242cced8c7a09f623b053fddd7aace1cc88cbc9582a42f313d1c156ebc3f6df`; policy `auto/off/auto`; backend `legacy` to `legacy`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 1.698× | 2.438× | 0.706× | 1.698–1.698× |
| Linux x86_64 | 1 | 1.698× | 2.438× | 0.706× | 1.698–1.698× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 1.698× | 2.438× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 3: Python 3.10.16 / native

Suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`; policy `auto/off/auto`; backend `legacy` to `legacy`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 2.565× | 2.704× | 0.932× | 2.565–2.565× |
| Linux x86_64 | 1 | 2.565× | 2.704× | 0.932× | 2.565–2.565× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 2.565× | 2.704× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 4: Python 3.11.13 / native

Suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`; policy `auto/off/auto`; backend `legacy` to `legacy`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 3.212× | 2.646× | 1.175× | 3.212–3.212× |
| Linux x86_64 | 1 | 3.212× | 2.646× | 1.175× | 3.212–3.212× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 3.212× | 2.646× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 5: Python 3.14.10 / docker

Suite `c242cced8c7a09f623b053fddd7aace1cc88cbc9582a42f313d1c156ebc3f6df`; policy `auto/off/auto`; backend `monitoring` to `monitoring`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 1.601× | 1.477× | 1.039× | 1.601–1.601× |
| Linux x86_64 | 1 | 1.601× | 1.477× | 1.039× | 1.601–1.601× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 1.601× | 1.477× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 6: Python 3.13.18 / docker

Suite `c242cced8c7a09f623b053fddd7aace1cc88cbc9582a42f313d1c156ebc3f6df`; policy `auto/off/auto`; backend `monitoring` to `monitoring`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 2.143× | 1.524× | 1.295× | 2.143–2.143× |
| Linux x86_64 | 1 | 2.143× | 1.524× | 1.295× | 2.143–2.143× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 2.143× | 1.524× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 7: Python 3.12.16 / docker

Suite `c242cced8c7a09f623b053fddd7aace1cc88cbc9582a42f313d1c156ebc3f6df`; policy `auto/off/auto`; backend `monitoring` to `monitoring`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 2.200× | 1.602× | 1.337× | 2.200–2.200× |
| Linux x86_64 | 1 | 2.200× | 1.602× | 1.337× | 2.200–2.200× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 2.200× | 1.602× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 8: Python 3.12.13 / native

Suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`; policy `auto/off/auto`; backend `monitoring` to `monitoring`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 1.499× | 1.606× | 0.933× | 1.499–1.499× |
| Linux x86_64 | 1 | 1.499× | 1.606× | 0.933× | 1.499–1.499× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 1.499× | 1.606× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 9: Python 3.13.13 / native

Suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`; policy `auto/off/auto`; backend `monitoring` to `monitoring`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 1.516× | 1.501× | 0.995× | 1.516–1.516× |
| Linux x86_64 | 1 | 1.516× | 1.501× | 0.995× | 1.516–1.516× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 2 | 1.516× | 1.501× |

Only one machine contributed to this group; no cross-machine conclusion.

## Group 10: Python 3.14.2 / native

Suite `18842f85a735159572d01cd2896416fcd35318017da2c0fc7653208b80cf4492`; policy `auto/off/auto`; backend `monitoring` to `monitoring`; GIL-free build `False`; scale 1.0; 7 samples, 2 warmups.

| Platform | Machines | Profiled speedup | Normalized speedup | Control speedup | Range (profiled) |
|---|---:|---:|---:|---:|---:|
| All observed platforms  | 1 | 1.491× | 1.665× | 0.871× | 1.491–1.491× |
| Linux x86_64 | 1 | 1.491× | 1.665× | 0.871× | 1.491–1.491× |

| Machine | OS / architecture | CPU | Campaigns | Profiled speedup | Normalized speedup |
|---|---|---|---:|---:|---:|
| toothbrush | Linux / x86_64 | 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz | 1 | 1.491× | 1.665× |

Only one machine contributed to this group; no cross-machine conclusion.

[Platform aggregates (CSV)](platforms.csv) · [Matched campaigns (CSV)](pairs.csv) · [Full structured report with exclusions and per-case diagnostics](summary.json)
