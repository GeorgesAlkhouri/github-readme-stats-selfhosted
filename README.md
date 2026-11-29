# github-readme-stats-selfhosted

[![CI](https://github.com/GeorgesAlkhouri/github-readme-stats-selfhosted/actions/workflows/ci.yaml/badge.svg)](https://github.com/GeorgesAlkhouri/github-readme-stats-selfhosted/actions/workflows/ci.yaml)
[![CodeQL](https://github.com/GeorgesAlkhouri/github-readme-stats-selfhosted/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/GeorgesAlkhouri/github-readme-stats-selfhosted/actions/workflows/github-code-scanning/codeql)
[![Release](https://img.shields.io/github/v/release/GeorgesAlkhouri/github-readme-stats-selfhosted)](https://github.com/GeorgesAlkhouri/github-readme-stats-selfhosted/releases)
[![License](https://img.shields.io/github/license/GeorgesAlkhouri/github-readme-stats-selfhosted)](./LICENSE)

> Self-hosted Docker image for [stats-organization/github-stats-extended](https://github.com/stats-organization/github-stats-extended),
> so you can serve your own GitHub stats cards without Vercel.

---

## ✨ What this repo gives you

Self-hosted build of GitHub Stats Extended, the actively maintained successor to github-readme-stats. It is packaged as a multi-arch Docker image (amd64/arm64) and follows the upstream releases. A new upstream release is picked up seven days after its publication. Images are automatically published to Docker Hub and GHCR for easy deployment on your own infra (Docker, Podman, Kubernetes, etc.).

## 🏷️ Versioning

Image versions follow the upstream release, plus a revision counter for our own rebuilds:

```
<upstream version>-<revision>     e.g. 2.3.1-1, 2.3.1-2, 2.4.0-1
```

The revision goes up when we rebuild the same upstream release (new Node.js base image, Alpine security fixes, Dockerfile changes). It starts at `1` again for every new upstream release. A revision number is skipped if its release run fails.

| Tag | Points to | Moves? |
| --- | --- | --- |
| `2.3.1-1` | exactly one build | no |
| `2.3.1` | newest revision of upstream `2.3.1` | yes |
| `2.3` | newest `2.3.x` build | yes |
| `2` | newest `2.x` build | yes |
| `latest` | newest build | yes |

Use `2` or `2.3` to get rebuilds and upstream fixes automatically. Pin `2.3.1-1` (or its digest) if you want a fixed image.

> **Note for update tools:** `2.3.1-1` follows the Debian/Alpine package convention, not Semantic Versioning. Tools that expect Semantic Versioning read `-1` as a pre-release or as a variant suffix and can miss new revisions. If Renovate manages this image for you, pick one of these:
>
> - Pin a moving tag together with its digest, e.g. `2.3.1@sha256:…`. Renovate then updates the digest on every rebuild.
> - Pin the full tag and tell Renovate how to read it:
>
>   ```json
>   {
>     "packageRules": [
>       {
>         "matchPackageNames": ["/github-readme-stats-selfhosted$/"],
>         "versioning": "regex:^(?<major>\\d+)\\.(?<minor>\\d+)\\.(?<patch>\\d+)-(?<build>\\d+)$"
>       }
>     ]
>   }
>   ```

> **Upgrading from `1.x`:** Up to `v1.36.0` this repo used its own `1.X.0` versions, because upstream had no up-to-date releases back then. Those tags stay available but get no more updates. Switch to `2` (or `latest`) to keep receiving updates. There are no breaking changes between `1.36.0` and `2.3.1-1`: both contain upstream `v2.3.1`.

## 🐳 Upstream image vs. this image

Since `v2.3.0`, upstream also publishes an official image: `ghcr.io/stats-organization/github-stats-extended`. Pick the one that fits you:

| | Upstream image | This image |
| --- | --- | --- |
| Contents | backend **and** frontend (wizard) | backend only (the stats cards) |
| Base | `node:24-slim` (Debian) | `node:24-alpine`, pinned by digest |
| Port | `80` | `9000` |
| Package managers in the image | npm, corepack, pnpm | removed |
| Vulnerability scan (Trivy) | no | yes, on every release |
| Waiting period after a release | none | seven days |
| Registries | GHCR | GHCR and Docker Hub |

If you just want the public service, use GitHub Stats Extended.
This repo is for people who like to own their infra. 😈
