# AgentX DSpark resource profiles

These opt-in snapshots preserve the experimental K=5 resource geometry.
The normal serving path remains unchanged. The first patch targets the
resource and runtime modules at 5e636e2. The second builds on the first.

| Profile | Local graph slots | Padded rows | How to select |
| --- | --- | --- | --- |
| D8 | 10 | 64 | Apply 01 only. Use eight active requests. |
| D16 | 16 | 96 | Apply 01 followed by 02. |

Use a disposable checkout of this branch. Check and apply each step from
the repository root.

```sh
p=experiments/agentx_v41/profiles
git apply --check "$p/01-k5-d8.patch"
git apply "$p/01-k5-d8.patch"
git apply --check "$p/02-k5-d16.patch"
git apply "$p/02-k5-d16.patch"
```

Set PYPTO_V41_DSPARK_K=5 before import for these K=5 snapshots.
It predates the generic width selection in #516. Keep it isolated from
the public K=1 through K=7 API. Rebuild the corresponding graph, buffers
and pools together. Matching model and worker changes are in the same
branch of pypto-lib. A patch applying cleanly alone does not establish
runtime compatibility or numerical acceptance.
