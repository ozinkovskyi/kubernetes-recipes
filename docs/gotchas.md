# Common gotchas

## `maxUnavailable: 0` requires more than 1 replica

If you set `maxUnavailable: 0` and `replicas: 1`, rolling deploys block forever — there's no spare to roll. Either bump replicas or set `maxUnavailable: 1`.

## `imagePullPolicy: Always` vs `IfNotPresent`

- `IfNotPresent` is the default for tagged images (e.g. `:1.0.0`)
- `Always` is the default for `:latest`
- Setting it explicitly avoids surprises. I always set `IfNotPresent` for tagged images.

## Liveness probe trap

If liveness probe checks the DB, every brief DB blip restarts every pod. Then the restarted pods all hit a cold cache simultaneously, the DB struggles more, more pods restart, and the cluster cascades.

Rule: **liveness probe should fail only if the process is unrecoverable.** Readiness probe is where you check dependencies.

## `requests` vs `limits` for CPU

- `requests`: scheduler allocation
- `limits`: kernel-enforced cap (via CFS throttling)

Setting CPU `limits` significantly below the request can cause severe throttling under load even when other nodes have headroom. Many production teams set memory limits = requests, but CPU limit either equal to request or omit entirely.

## CronJob and `concurrencyPolicy`

Default is `Allow`. If your job takes longer than the schedule interval, you'll get overlapping invocations. Use `Forbid` (skip if previous still running) or `Replace` (kill previous, start new) almost always.

## NetworkPolicy is namespace-scoped but selectors are pod-label

A NetworkPolicy in namespace `foo` doesn't restrict traffic from namespace `bar` unless `bar`'s pods also have a NetworkPolicy. Apply default-deny in every namespace.

## PDB + node draining

PDB blocks `kubectl drain` when violation would occur. If you have a PDB of `minAvailable: 2` and 3 replicas all happen to be on one node, draining that node will block forever. Topology spread constraints prevent this.
