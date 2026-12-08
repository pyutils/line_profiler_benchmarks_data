# History

* `runs/<machine>/...json` holds immutable raw measurements from this suite.
* `reported/` holds external, source-linked historical claims. Those are never
  loaded by `compare` or selected as regression baselines.
* Do not edit measurements to hide failed cases. Append a replacement run with
  its own ID. Commit the JSON files to preserve provenance.
* `sandbox-demo` is an illustrative comparison of real builds from the supplied
  source archive. It is a shared virtual machine, not a reference lab host.
  Do not compare results from a workstation against this host.

<!-- lpbench:report-index:begin -->

## Generated campaign reports

| Campaign | Machine | Workloads | Measured environments | Report |
|---|---|---:|---:|---|
| `1781a1bea4cb44e09dc2856ea13a2d58` | toothbrush | 21 | 2 | [Report](reports/1781a1bea4cb44e09dc2856ea13a2d58/README.md) |
| `2d5d87ed22c145e1a781fbe6cb09f18f` | toothbrush | 3 | 2 | [Report](reports/2d5d87ed22c145e1a781fbe6cb09f18f/README.md) |
| `50bfc28b99014236ae9c593734953532` | toothbrush | 3 | 62 | [Report](reports/50bfc28b99014236ae9c593734953532/README.md) |
| `9fcda540ddac4ffb9f9eb9ffda5fd71a` | namek | 62 | 2 | [Report](reports/9fcda540ddac4ffb9f9eb9ffda5fd71a/README.md) |
| `d20fa9d2fd6b4deb98549bbd4e44ba35` | toothbrush | 20 | 27 | [Report](reports/d20fa9d2fd6b4deb98549bbd4e44ba35/README.md) |

[Archive-wide case and machine coverage](reports/coverage/all/README.md).

[Matched cross-machine comparisons](reports/comparisons/README.md).

<!-- lpbench:report-index:end -->
