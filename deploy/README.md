# Deploying keresifon

The site runs as a Next.js **standalone** container on **homelab-k8s**, built for
`linux/amd64` and pushed to the self-hosted **Nexus** registry. GitHub Actions
(`.github/workflows/deploy.yml`) builds on the `homelab-k8s` runner, scans the
image, and commits the tag to `homelab-gitops`.
Argo CD syncs `apps/keresifon`. The pipeline has no kubeconfig.

## Topology

| Thing            | Value                                              |
| ---------------- | -------------------------------------------------- |
| Registry         | `nexus-lan.keresifon.com/docker-hosted/keresifon`  |
| Namespace        | `keresifon` (Pod Security: `restricted`)           |
| Service          | `ClusterIP` port 3000, behind the shared `lab` Gateway (`192.168.2.239`) |
| App URL (health) | `https://keresifon.k8s.keresifon.com/`             |
| Image tag        | full commit SHA from CI (`github.sha`); the cluster is on `970abfa` until the next promote |
| Pull secret      | `nexus-pull` (docker-registry, user `k8s-pull`)    |

Traffic enters through the shared Gateway `lab` (`gateway` namespace,
`192.168.2.239`). The HTTP listener already redirects `*.k8s.keresifon.com` to
HTTPS; the HTTPRoute attaches only to the `https` listener.

## Files

| Path                        | Purpose                                             |
| --------------------------- | --------------------------------------------------- |
| `deploy.sh`                 | local: pull secret, or an emergency build / apply   |
| `k8s/`                      | previous manifests; the applied copies live in homelab-gitops `apps/keresifon` |
| `ci/rbac.yaml`              | old `github-deployer` account; delete after the first Argo rollout |
| `ci/README.md`              | registry secrets and the gitops app secrets         |

## Local helper (from the Mac)

The normal rollout is the GitHub workflow. `deploy.sh` remains for the pull
secret and for an emergency apply before `autoSync` is turned on.

- Docker with `buildx`, logged in to `nexus-lan.keresifon.com`.
- `kubectl` with an admin kubeconfig at `~/homelab-k8s/kubeconfig`.
- The `k8s-pull` registry password stored once in the macOS Keychain:
  ```bash
  security add-generic-password -s nexus-k8s-pull -a k8s-pull -w
  ```

```bash
deploy/deploy.sh secrets    # create/refresh the namespace + nexus-pull secret
deploy/deploy.sh build      # build + push only (short git SHA)
```

Once `autoSync` is true, do not run `deploy/deploy.sh apply`. Argo puts the tag
from homelab-gitops back.

## Rollback

Revert the bump commit in homelab-gitops (or dispatch this workflow with the
previous tag). Argo syncs that tag. `kubectl rollout undo` only lasts until the
next sync once `autoSync` is true.

## CI deploy

Merges to `main` trigger `.github/workflows/deploy.yml`: censcan, build and push
(`github.sha`), image scan, then `promote` commits the tag to `apps/keresifon`
(same steps as homelab-gitops `bump-image.yml`, inlined because this repo is public). Argo CD
applies the commit. See [`ci/README.md`](ci/README.md). `autoSync` is still false
on the first adopt, so that commit waits for a manual sync until it is set true.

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
