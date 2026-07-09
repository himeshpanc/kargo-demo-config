# kargo-demo-config

Control-plane config for a **Kargo + Flux progressive-delivery demo** (applied to the
cluster; the app manifests + tofu live in a separate `gitops-tenants` repo).

- **`kargo/`** — Kargo config (applied via `kargo apply`): Warehouses, Stages, PromotionTasks,
  AnalysisTemplates, custom steps + RBAC.
- **`flux-apps/`** — Flux definitions (applied via `kubectl`): FluxInstance, GitRepository,
  the root app-of-apps, and the platform / fleet / infra Kustomizations.

## The two demos
- **Fleet** — a version rolled across a tenant fleet (canary → prod, PR-gated).
- **Infra** — one service dev → prod; prod delegates the apply to the Flux tofu-controller.

See the per-folder `kargo/README.md` and `flux-apps/README.md` for how the pieces connect.

> Demo/workshop config — **generic, no real secrets**. OpenBao runs in dev mode; the only
> credential referenced (`openbao-creds`) is left blank in `kargo/tf-controller-infra/01-vault-creds.yaml`
> (dev-mode value is `root`). Kargo secrets are referenced by name, not committed.
