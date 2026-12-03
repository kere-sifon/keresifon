# Deploying keresifon

The site runs as a Next.js **standalone** container on **homelab-k8s**, built for
`linux/amd64`, pushed to the self-hosted **Nexus** registry, and rolled out with
`deploy/deploy.sh`. The same script is used locally from the Mac and by the
GitHub Actions pipeline (`.github/workflows/deploy.yml`) on the `homelab-k8s` runner pod.

## Topology

| Thing            | Value                                              |
| ---------------- | -------------------------------------------------- |
| Registry         | `nexus-lan.keresifon.com/docker-hosted/keresifon`  |
| Namespace        | `keresifon` (Pod Security: `restricted`)           |
| Service          | `ClusterIP` port 3000, behind the shared `lab` Gateway (`192.168.2.239`) |
| App URL (health) | `https://keresifon.k8s.keresifon.com/`             |
| Image tag        | short git SHA (`-dirty-<ts>` when the tree is dirty) |
| Pull secret      | `nexus-pull` (docker-registry, user `k8s-pull`)    |

Traffic enters through the shared Gateway `lab` (`gateway` namespace,
`192.168.2.239`). The HTTP listener already redirects `*.k8s.keresifon.com` to
HTTPS; the HTTPRoute attaches only to the `https` listener.

## Files

| Path                        | Purpose                                             |
| --------------------------- | --------------------------------------------------- |
| `deploy.sh`                 | build + push + apply + rollout wait + health check  |
| `k8s/namespace.yaml`        | `keresifon` namespace (applied out-of-band)         |
| `k8s/deployment.yaml`       | 2 replicas, non-root, read-only rootfs, probes on `/` |
| `k8s/service.yaml`          | ClusterIP on port 3000                              |
| `k8s/route.yaml`            | HTTPRoute `keresifon.k8s.keresifon.com` → Service port 3000 |
| `k8s/kustomization.yaml`    | bundles deployment, service, and route (no namespace) |
| `ci/rbac.yaml`              | least-privilege `github-deployer` ServiceAccount    |
| `ci/make-kubeconfig.sh`     | emits the deployer kubeconfig for the CI secret     |
| `ci/README.md`              | one-time CI / RBAC / runner setup                   |

## Local deploy (from the Mac)

Prerequisites:

- Docker with `buildx`, logged in to `nexus-lan.keresifon.com`.
- `kubectl` with an **admin** kubeconfig at `~/homelab-k8s/kubeconfig`
  (or set `KUBECONFIG`).
- The `k8s-pull` registry password stored once in the macOS Keychain:
  ```bash
  security add-generic-password -s nexus-k8s-pull -a k8s-pull -w
  ```

Commands:

```bash
deploy/deploy.sh            # build + push + roll out (default)
deploy/deploy.sh build      # build + push only
deploy/deploy.sh apply      # roll out an existing tag (TAG=... or current SHA)
deploy/deploy.sh secrets    # create/refresh the namespace + nexus-pull secret
```

Useful overrides (env vars): `TAG`, `REGISTRY`, `IMAGE`, `APP_URL`,
`KUBECONFIG`, `SYNC_SECRETS=0` (skip namespace/secret management).

## Image tags

`deploy.sh` tags each build with the short git SHA and renders the manifest with
that tag at apply time, so a rollout never silently reverts to the tag committed
in `k8s/deployment.yaml`. To redeploy a known-good image:

```bash
TAG=<sha> deploy/deploy.sh apply
```

## Rollback

```bash
kubectl -n keresifon rollout undo deploy/keresifon          # previous revision
kubectl -n keresifon rollout undo deploy/keresifon --to-revision=N
# or redeploy a specific image:
TAG=<known-good-sha> deploy/deploy.sh apply
```

## CI deploy

Merges to `main` trigger `.github/workflows/deploy.yml`, which runs this same
script on the `homelab-k8s` runner with `SYNC_SECRETS=0`. See
[`ci/README.md`](ci/README.md) for the one-time admin setup (namespace, pull
secret, RBAC, kubeconfig secret, runner).

## Cloudflare Tunnel

Public hostname `keresifon.com` (the site URL in the app stays this; do not point
it at the gateway name):

| Setting | Value |
| --- | --- |
| Service URL | `https://keresifon.k8s.keresifon.com` |
| HTTP Host Header | `keresifon.k8s.keresifon.com` |
| TLS | defaults (the gateway presents a real Let's Encrypt cert; do not enable "No TLS Verify") |

Do not target `keresifon.keresifon.svc.cluster.local`. The tunnel has a connector
on the Mac mini, which cannot resolve cluster DNS and would return 502.
