# flux-apps/ — the Flux control-plane config (GitOps wiring)

The **Flux side** of the demo: the `FluxInstance`, the Git **source**, and the **Kustomizations**
that tell Flux *what to apply and from where*. These are the "pointers" — the actual manifests
they point at live in [`gitops-tenants`](https://github.com/himeshpanc/gitops-tenants). Kargo
writes a new version into that repo; these Kustomizations reconcile it onto the cluster.

> Everything sources from one `GitRepository` named **`gitops-tenants`** and applies into
> `flux-system`. All Kustomizations use `prune: true` (delete-tracked).

## Layout
```
flux-instance.yaml               FluxInstance `flux` — flux-operator installs/keeps Flux itself
gitrepository.yaml               GitRepository `gitops-tenants` → github.com/himeshpanc/gitops-tenants
root.yaml                        Kustomization `cluster-config` → ./clusters/kargo-tf-demo (the bootstrap root)

kustomization-platform.yaml      platform-addons → ./platform/addons  (OpenBao, ESO, Reloader, cert-manager, ingress)
                                 platform-config → ./platform/config  (ClusterSecretStore, CA issuer)
                                   └─ dependsOn platform-addons (needs the ESO CRDs first)

fleet/kustomization-fleet.yaml   fleet-tenant-{a,b,c} → ./fleet/tenants/<t>/app   (one Kustomization per tenant)

infra/kustomization-infra.yaml       infra-demo → ./infra/app
infra/kustomization-infra-prod.yaml  infra-prod → ./infra/prod/app
```

## How it bootstraps
```
FluxInstance → GitRepository(gitops-tenants) → root `cluster-config` (./clusters/kargo-tf-demo)
   → platform-addons → platform-config → app Kustomizations (fleet-*, infra-*)
```
Seed these once (Flux Operator + FluxInstance + GitRepository + the root Kustomization); from
there everything is Git-managed. When Kargo commits a new version into `gitops-tenants`, the
matching Kustomization here is what reconciles it — Kargo's `flux-reconcile-wait` step just kicks
that reconcile and waits for it to finish.

**Full step-by-step:** `fleet-demo.md` / `infra-demo.md` in this repo.
