# ADR-0003: Use Argo CD (not Flux) for GitOps
Status: Accepted   Date: 2026-12-15

## Context
The platform needs pull-based continuous delivery: Git is the source of truth, the cluster syncs itself,
and CI never holds cluster credentials. I  need to see what is deployed and whether it is healthy.

## Decision
Used Argo CD, bootstrapped with the app-of-apps pattern (one root Application), automated sync with
prune and self-heal.

## Alternatives considered
- **Flux**: also CNCF graduated and pull-based; more composable and CLI-first, but no built-in UI.
- **CI push (kubectl/helm from GitHub Actions)**: simpler, but CI needs cluster credentials and drift goes unnoticed.

## Consequences
- Good: web UI shows sync and health per app; AppProjects give multi-tenancy; ApplicationSets scale to many teams/clusters;
  drift is reverted automatically; rollback = `git revert`.
- Bad: Argo CD itself must be installed, upgraded and secured; a bad merge to `main` deploys immediately,
  so `main` is protected and changes go through PRs.
