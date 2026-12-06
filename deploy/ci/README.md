# CI deploy pipeline

`.github/workflows/deploy.yml` builds the image, pushes it to the homelab Nexus
registry, scans that image, and commits the tag to **homelab-gitops**
`apps/keresifon`. Argo CD rolls it out. The workflow never receives a kubeconfig.

```
merge to main ──► censcan
                    └─ homelab-k8s runner (LAN)
                         ├─ docker buildx --platform linux/amd64 --push  (tag = github.sha)
                         ├─ censcan image-scan of that tag
                         └─ promote: commit the tag to homelab-gitops
                              └─ Argo CD syncs apps/keresifon
```

The build runs on the **`homelab-k8s`** runner because GitHub-hosted runners
cannot reach Nexus. `promote` only talks to GitHub. It is a copy of homelab-gitops
`bump-image.yml`, not a call to it: this repo is public, homelab-gitops is
private, and GitHub does not let a public repo call a private repo's workflow.
Keep the two in step.

## Security model

The pipeline holds Nexus push credentials and a GitHub App that can write
`homelab-gitops`. It has no cluster credentials. The `nexus-pull` image-pull
secret stays in the cluster and is not in git. Argo does not manage it.

`github-deployer` (`rbac.yaml`, `make-kubeconfig.sh`, `KUBE_CONFIG_B64`) was the
old kubectl path. Delete the ServiceAccount, Role, RoleBinding, and token Secret,
and delete the `KUBE_CONFIG_B64` GitHub secret, after the first promote has
rolled out through Argo.

This repo is **public** and the runner sits on the LAN. A fork PR can add its own
workflow targeting the runner, so keep fork-PR workflows on "Require approval for
all outside collaborators" (or restrict the `homelab-k8s` runner group to
selected repositories).

## Secrets

| Secret | What it is |
| --- | --- |
| `NEXUS_PUSH_USER` | Nexus user with push (and pull) on `docker-hosted` |
| `NEXUS_PUSH_PASSWORD` | password for that user; also passed to the image scan so Trivy can pull |
| `GITOPS_APP_CLIENT_ID` | Client ID of the homelab-gitops write GitHub App |
| `GITOPS_APP_PRIVATE_KEY` | private key of that app |

`GITOPS_APP_*` are org secrets. This repo must be allowed to use them, and that
app must be allowed to push `homelab-gitops` `main`. The `k8s-pull` password is
not stored in GitHub. Refresh the pull secret from the Mac with
`deploy/deploy.sh secrets`.

## Manual promote

`workflow_dispatch`: leave `tag` blank to build the current commit and promote
it, or pass an existing tag to scan and promote that tag without rebuilding.

## Troubleshooting

- **`Username and password required`** at Nexus login → `NEXUS_PUSH_USER` /
  `NEXUS_PUSH_PASSWORD` are not set on this repo.
- **Build never starts** → no runner with the `homelab-k8s` label is online, or
  its runner group doesn't include this repo.
- **Image scan cannot pull** → the push user cannot pull from `docker-hosted`.
- **`promote` cannot find `apps/keresifon`** → homelab-gitops `main` does not
  have that folder yet. Push it before this workflow runs on `main`.
- **Promote committed a tag and the site did not change** → `autoSync` is still
  false. Sync `keresifon` once in Argo, then set `autoSync: true`.
- **`ImagePullBackOff`** → the `nexus-pull` secret is missing or wrong
  (`deploy/deploy.sh secrets`).
- **Push denied** → the push user lacks `docker-hosted-push`.
