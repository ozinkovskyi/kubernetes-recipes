# Why no Helm here

## What this repo IS

Single-file YAML examples I copy when I'm building something new. Each file is self-contained — no values templating, no chart structure, no `_helpers.tpl` boilerplate.

## What this repo is NOT

A production deployment system. For that, use Helm (or Kustomize, or just `kubectl apply -k`). When my app needs different config per env, I reach for Helm.

## When to graduate from a recipe to Helm

- You need the same YAML in 2+ environments with small differences
- You're tired of remembering to change 3 fields when you copy a deployment
- You want `helm rollback`

## Why not just put everything in Helm

Two reasons:

1. **Helm hides the YAML.** When I'm learning a new k8s feature (say, PDBs), I want the literal YAML in front of me. Helm's templating is great for ops but a worse teaching surface.

2. **Recipes are searchable.** When I'm trying to remember "how did I do that init container thing?", I `grep` here in 5 seconds. Searching Helm charts requires running `helm template` first.

## Compromise

For each recipe here, our internal Helm charts library has a parallel template. When this repo's recipe pattern hardens enough that I want it everywhere, I port it to a Helm chart. The recipe stays here as documentation; the Helm chart becomes the deployment.

## Pod Security Standards (planned)

Add a recipe showing the namespace label pattern for enforcing Pod Security Standards (restricted profile). Today only securityContext is documented. Tracked in #issues TODO list.
