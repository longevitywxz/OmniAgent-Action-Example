# Verify a benchmark citation with OmniAgent

This public demonstration is maintained by the OmniAgent author. Both builds return 73 ms. Swapping the source row makes the citation wrong even when the number stays the same.

| service | build | p95 | unit | ref |
|---|---|---|---|---|
| cart | v1 | 73 | ms | R2 |

[Source data](results.csv) · [Workflow](.github/workflows/check.yml) · [OmniAgent](https://github.com/longevitywxz/OmniAgent)

The default branch should pass. The example pull request changes only R1 to R2. The check should annotate line 7 and reject the v2 citation. All data is synthetic. Apache-2.0.
