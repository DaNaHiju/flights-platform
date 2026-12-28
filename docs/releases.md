# Releases and versioning

How a commit becomes a versioned production image. Back to the [README](../README.md).

Each service (`api`, `worker`, `web`) has its own
[semantic version](https://semver.org) and changelog, managed by
[release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org). Staging runs every
merge (`sha-<7>`); production runs only released versions (`vX.Y.Z`). There is
no `latest` tag: a tag should always say which build it is.

| Commit title | Release (while below 1.0.0) |
|---|---|
| `fix: ...` | patch, 0.1.0 → 0.1.1 |
| `feat: ...` | minor, 0.1.0 → 0.2.0 |
| `feat!: ...` or a `BREAKING CHANGE:` footer | minor, 0.1.0 → 0.2.0 |
| `docs:`, `ci:`, `chore:`, `test:`, `refactor:` | none |

A commit counts for a service when it changes files under `services/<name>/`.
On a squash merge the title GitHub proposes is what release-please reads, so it
has to follow the format.

## From commit to production

1. A `feat:` or `fix:` lands on `main`. CI builds `sha-<7>` and deploys staging.
2. `.github/workflows/release.yml` opens (or updates) a release PR for the
   service: version bump and `services/<name>/CHANGELOG.md`.
3. Merging the release PR creates the tag (`api-v0.2.0`) and the GitHub release.
4. The same workflow waits for CI to build that commit, then adds the tag
   `v0.2.0` to the image in GHCR by digest. Nothing is rebuilt, so the released
   image is byte for byte the one CI tested and scanned.
5. It opens a PR in
   [flights-platform-manifests](https://github.com/danahiju/flights-platform-manifests)
   that sets `image.tag` in the service's `values-production.yaml`.
6. After that PR is merged, production is synced by hand in ArgoCD.

Only `flights-api` has a `values-production.yaml` today. `worker` and `web`
releases get their image tag but no production PR.

## Good to know

- The release PRs and the manifests PR are opened by the GitHub App, which needs
  Contents and Pull requests write on both repositories, and Issues write on
  this one. A PR opened with the workflow's own `GITHUB_TOKEN` would not trigger
  CI and could never get `ci-ok`.
- A commit that changes only `shared/` rebuilds `api` and `worker` but releases
  neither. To release it, include a change under the service's directory.
- If tagging the image or opening the manifests PR fails, use **Re-run failed
  jobs**. Re-running all jobs finds nothing new to release and skips them.
- Version tags are added in GHCR only, not in ECR.
