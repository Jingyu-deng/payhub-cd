# payhub-cd

GitOps deployment repository for PayHub. **Application code is in [payhub](https://github.com/your-org/payhub).**

## Structure

```
k8s/
  base/                          ← shared resources across all environments
    deployment.yaml              ← Deployment, probes, resource defaults
    service.yaml                 ← ClusterIP Service
    configmap.yaml               ← non-sensitive config defaults
    secret.yaml                  ← Secret template (real values via SealedSecret)
    kustomization.yaml
  overlays/
    dev/kustomization.yaml       ← 1 replica, DEBUG logging, 'latest' tag
    int/kustomization.yaml       ← 2 replicas, INFO
    uat/kustomization.yaml       ← 2 replicas, INFO
    prod/kustomization.yaml      ← 3 replicas, WARN, pinned semver, manual sync

argo-applications.yaml           ← ArgoCD Application definitions
```

## How environments differ

| | dev | int | uat | prod |
|---|---|---|---|---|
| Replicas | 1 | 2 | 2 | 3 |
| CPU req/limit | 250m/1000m | 250m/1000m | 250m/1000m | 500m/2000m |
| Mem req/limit | 256Mi/512Mi | 256Mi/512Mi | 256Mi/512Mi | 512Mi/1Gi |
| Log level | DEBUG | INFO | INFO | WARN |
| Image tag | latest | latest | latest | 1.0.0 (pinned) |
| Sync | auto | auto | auto | manual |

## Promotion flow

```
App repo (payhub)
  │
  │  git push → CI builds JAR → pushes image :<sha> to registry
  │                                │
  ▼                                ▼
CD repo (payhub-cd)           ArgoCD watches CD repo
  │                                │
  │  PR updates image tag in        │  syncs cluster to git
  │  dev/kustomization.yaml         │
  │       ↓                         │
  │  after testing, tag promoted    │
  │  int → uat → prod               │
  ▼                                ▼
```

## Secrets management

**Never commit real secrets.** Three options depending on your company's tooling:

1. **Sealed Secrets** — encrypt Secret with `kubeseal`, commit the sealed version. Only the cluster controller can decrypt.
2. **External Secrets Operator** — references AWS Secrets Manager / Vault / GCP Secret Manager. Secrets never touch git.
3. **SOPS** — encrypt YAML values with KMS/GPG.

The `k8s/base/secret.yaml` contains **placeholder values only**. Each overlay should either use `secretGenerator:` or reference SealedSecret/ExternalSecret objects.

## Usage

```bash
# Preview rendered manifests for an environment
kubectl kustomize k8s/overlays/dev

# Apply directly (dev only; higher envs use ArgoCD)
kubectl apply -k k8s/overlays/dev

# Seal a secret for prod
kubectl create secret generic payment-platform-secrets \
  --from-literal=SPRING_DATASOURCE_PASSWORD=realpassword \
  --dry-run=client -o yaml | kubeseal -o yaml > k8s/overlays/prod/sealed-secret.yaml
```
