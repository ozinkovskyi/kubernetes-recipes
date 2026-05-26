# kubernetes-recipes

A collection of small, runnable k8s recipes for patterns I keep googling. Curl-and-paste, not a framework.

## Recipes

| Recipe | What it shows |
|---|---|
| `deployment-with-everything.yaml` | A "canonical" deployment with all the production-grade fields |
| `sidecar-fluent-bit.yaml` | Sidecar log shipper |
| `init-container-wait-for-postgres.yaml` | Init container that blocks until Postgres is reachable |
| `cronjob-with-history-limits.yaml` | CronJob that doesn't fill etcd with completed pods |
| `pod-disruption-budget.yaml` | PDB pattern for stateful + stateless workloads |
| `horizontal-pod-autoscaler.yaml` | HPA on CPU + custom metric |
| `network-policy-default-deny.yaml` | Default-deny then allow specific traffic |
| `service-account-with-irsa.yaml` | IRSA pattern for AWS access from a pod |
| `secret-from-eso.yaml` | External Secrets Operator pattern |

## Apply any recipe

```bash
kubectl apply -f recipes/deployment-with-everything.yaml -n <ns>
```

Each recipe is self-contained — single file, no Helm, no Kustomize. Adapt the names/labels and ship.

## Docs

- [Why no Helm here](./docs/why-no-helm.md)
- [Common gotchas](./docs/gotchas.md)
- [Versioning](./docs/versioning.md)
