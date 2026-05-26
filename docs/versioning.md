# Versioning

## Kubernetes API version evolution

These recipes are tested against k8s 1.30+. APIs to watch:

| API | Status in 1.30 | Last changed |
|---|---|---|
| `apps/v1` | Stable | 1.9 (2017) |
| `batch/v1` (CronJob promoted) | Stable | 1.21 |
| `policy/v1` (PDB promoted) | Stable | 1.21 |
| `autoscaling/v2` | Stable | 1.23 |
| `networking.k8s.io/v1` (NetworkPolicy) | Stable | 1.7 |

## ESO and other CRDs

`external-secrets.io/v1beta1` is what I use here. The project promoted to `v1` in 2024 but I haven't migrated the recipes yet (works fine, but should update). Tracked in #issues TODO list.

## When a recipe gets out of date

Default to **fixing in place** — these are meant to be current best practice. If a recipe's pattern is no longer recommended (say, the way init containers work changes), I:
1. Mark the recipe with a `# DEPRECATED:` comment block at top
2. Add the new approach as a sibling file (`-v2.yaml` suffix)
3. After 90 days, delete the old file

The git history preserves the old version.
