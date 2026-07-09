# kargo/ — the Kargo control-plane config

Everything Kargo needs to run the two demos: **Warehouses** (watch a trigger repo's tags →
Freight), **Stages** (the promotion targets), **PromotionTasks** (the ordered steps a promotion
runs), and **AnalysisTemplates** (the post-promotion verification). Kargo executes these to
promote a version *into* [`gitops-tenants`](https://github.com/himeshpanc/gitops-tenants); Flux
then applies it.

> Apply into the `kargo-flux-demo` project namespace. Trigger repos:
> `tenant-platform-module` (fleet) · `tf-podinfo-module` (infra).

## Layout
```
projectconfig.yaml         ProjectConfig — auto-promotion policy (which stages auto-promote)

tf-native/                 SHARED building blocks used by BOTH demos
  sa-tf-runner.yaml          kargo-tf-runner SA (+ annotation-only token Secret)
  rbac-*.yaml                RBAC for the runner + the flux-reconcile step
  custom-step-flux-reconcile.yaml   `flux-reconcile-wait` — kick Flux + wait for it to apply

fleet/                     FLEET demo (tenant-a canary → tenant-b/c prod)
  warehouse-tenant-platform.yaml
  promotiontask-fleet-canary.yaml    native tofu → OpenBao → yaml-update → push
  promotiontask-fleet-prod.yaml      same, PR-gated (+ git-open-pr / wait-for-pr)
  tenant-{a,b,c}/stage-*.yaml        the Stage + its verification args
  tenant-{a,b,c}/analysistemplate-*.yaml   ingress health check, exact-version assert

infra/                     INFRA demo (infra-demo auto → infra-prod PR-gated)
  warehouse-podinfo-module.yaml
  promotiontask-pattern-a.yaml       infra-demo: native tofu → OpenBao → apply
  promotiontask-pattern-a-prod.yaml  infra-prod: Kargo PLANS, tofu-controller APPLIES
  stage-infra-demo.yaml  stage-infra-prod.yaml
  analysistemplate-infra-demo.yaml   podinfo health check, exact-version assert

tf-controller-infra/       infra-prod ONLY — the Flux tofu-controller add-on setup
  01-vault-creds.yaml        Secret the controller reads for OpenBao (dev-mode; set token)
  02-tf-runner-rbac.yaml     runner RBAC
  03-terraform-infra-prod.yaml   the Terraform CR (approvePlan: auto, writeOutputsToSecret)
  04/05-rbac*.yaml           kargo-tf-runner: read state Secret + trigger the CR
  06-customstep-write-backend.yaml   `tf-write-backend` — inject the k8s backend for an accurate plan
  07-customstep-tf-reconcile.yaml    `tf-controller-reconcile` — trigger the controller + wait
```

## How the pieces connect
1. **Warehouse** turns a new SemVer tag into **Freight**.
2. **ProjectConfig** auto-promotes it to the first Stage (canary / infra-demo).
3. The Stage's **PromotionTask** runs the steps (tofu → write config to OpenBao → update a
   manifest in `gitops-tenants` → hand off to Flux via `flux-reconcile-wait`).
4. The Stage's **AnalysisTemplate** verifies the live app now serves the exact promoted version.
5. Prod stages repeat behind a **PR gate**.

**Full step-by-step:** `fleet-demo.md` / `infra-demo.md` in this repo.
