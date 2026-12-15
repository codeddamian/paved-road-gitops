# paved-road-gitops

GitOps source of truth for **Paved Road**, an internal developer platform.
Argo CD monitors this repo's `main` branch and keeps the cluster in sync with it.

## How it works
- `bootstrap/root-app.yaml`: was the only manual step (`kubectl apply`). The root app.
- `clusters/kind-local/`: what runs on the local kind cluster (one Argo CD Application per file).
- `apps/`: application manifests (e.g. `hello`, which runs non-root with resource limits and probes).
- `main` is protected: every change goes through a pull request; no force-push or deletion.

## Proof: drift is repaired automatically
Scaling `hello` to 0 by the admin  hand, Argo CD's self-heal restores the 3 replicas defined in git within secs:

![Drift test](docs/images/drift-test.png)

## Decisions
See [docs/adr](docs/adr).
