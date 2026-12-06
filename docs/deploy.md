# Deploying keresifon

The site runs as a Next.js standalone container on homelab-k8s. Argo CD deploys it from
**homelab-gitops** `apps/keresifon` (`autoSync: true`). This repo builds the image and
commits its tag there. It has no cluster credentials.

```
merge to main ──► censcan (source scans + local image build)
                    └─ homelab-k8s runner (LAN)
                         ├─ docker buildx --pull --platform linux/amd64 --push  (tag = github.sha)
                         ├─ censcan container scan of that tag
                         └─ promote: commit newTag to homelab-gitops apps/keresifon
                              └─ Argo CD rolls it out (within about a minute)
```

The build runs on the `homelab-k8s` runner because GitHub-hosted runners cannot reach
Nexus. `promote` only talks to GitHub. It is a copy of homelab-gitops `bump-image.yml`,
not a call to it: this repo is public, homelab-gitops is private, and GitHub does not let
a public repo call a private repo's workflow. Keep the two in step.

## Topology

| Thing | Value |
| --- | --- |
| Registry | `nexus-lan.keresifon.com/docker-hosted/keresifon` |
| Manifests | homelab-gitops `apps/keresifon` (Namespace, Deployment, Service, HTTPRoute) |
| Namespace | `keresifon` (Pod Security: `restricted`) |
| Service | ClusterIP port 3000, behind the shared `lab` Gateway |
| App URL | `https://keresifon.k8s.keresifon.com/` |
| Image tag | full commit SHA (`github.sha`) |
| Pull secret | `nexus-pull` (docker-registry, user `k8s-pull`), in the cluster only |

## Secrets

| Secret | What it is |
| --- | --- |
| `NEXUS_PUSH_USER` | Nexus user with push (and pull) on `docker-hosted` |
| `NEXUS_PUSH_PASSWORD` | password for that user; also passed to the image scan so Trivy can pull |
| `GITOPS_APP_CLIENT_ID` | Client ID of the homelab-gitops write GitHub App (org secret) |
| `GITOPS_APP_PRIVATE_KEY` | private key of that app (org secret) |

This repo must be selected on both `GITOPS_APP_*` org secrets, and that app must be
allowed to push homelab-gitops `main`.

This repo is public and the runner sits on the LAN. A fork PR can add its own workflow
targeting the runner, so keep fork-PR workflows on "Require approval for all outside
collaborators" (or restrict the `homelab-k8s` runner group to selected repositories).

## Pull secret

`nexus-pull` is not in git and Argo does not manage it. Recreate it only if the namespace
is rebuilt (password in the `nexus-k8s-pull` Keychain item):

```bash
export KUBECONFIG=~/homelab-k8s/kubeconfig
kubectl -n keresifon create secret docker-registry nexus-pull \
  --docker-server=nexus-lan.keresifon.com --docker-username=k8s-pull \
  --docker-password="$(security find-generic-password -s nexus-k8s-pull -w)"
```

## Manual promote and rollback

`workflow_dispatch`: leave `tag` blank to build the current commit and promote it, or
pass an existing tag to scan and promote that tag without rebuilding.

To roll back, revert the `keresifon: <sha>` commit in homelab-gitops, or dispatch this
workflow with the previous tag. `kubectl rollout undo` and `kubectl edit` are undone by
Argo on its next sync.

## Cloudflare Tunnel

Public hostname `keresifon.com` (the site URL in the app stays this; do not point it at
the gateway name):

| Setting | Value |
| --- | --- |
| Service URL | `https://keresifon.k8s.keresifon.com` |
| HTTP Host Header | `keresifon.k8s.keresifon.com` |
| TLS | defaults (the gateway presents a real Let's Encrypt cert; do not enable "No TLS Verify") |

Do not target `keresifon.keresifon.svc.cluster.local`. The tunnel has a connector on the
Mac mini, which cannot resolve cluster DNS and would return 502.

## Troubleshooting

- **`Username and password required`** at Nexus login: `NEXUS_PUSH_USER` /
  `NEXUS_PUSH_PASSWORD` are not set on this repo.
- **Build never starts**: no runner with the `homelab-k8s` label is online, or its runner
  group doesn't include this repo.
- **Image scan cannot pull**: the push user cannot pull from `docker-hosted`.
- **`client-id` input must be set** in `promote`: this repo is not selected on the
  `GITOPS_APP_*` org secrets.
- **`promote` push rejected 5 times**: the gitops app is not allowed to push
  homelab-gitops `main` (branch protection or ruleset bypass).
- **Tag committed but the site did not change**: check the `keresifon` app in Argo
  (https://argocd.k8s.keresifon.com).
- **`ImagePullBackOff`**: `nexus-pull` is missing or wrong (see Pull secret).
- **Push denied**: the push user lacks `docker-hosted-push`.
