# Tauri Builder (Ubuntu)

Ubuntu build environment for Tauri applications, shared across projects via
`hrzlgnm/actions`.

- Image: `ghcr.io/hrzlgnm/tauri-builder-ubuntu`
- Base: `ubuntu:latest` (digest pinned in the `Dockerfile`)
- Included tooling: build-essential, ca-certificates, curl, file, git, gh, gpg,
  jq, libayatana-appindicator3-dev, librsvg2-dev, libwebkit2gtk-4.1-dev

## Pull

The package is public, so no registry credentials are needed:

    $ docker pull ghcr.io/hrzlgnm/tauri-builder-ubuntu:v1

Pin a digest in CI for reproducible builds:

    ghcr.io/hrzlgnm/tauri-builder-ubuntu:v1@sha256:<digest>

## Tags

| Branch | Tags |
| --- | --- |
| `main` | `v1`, `latest` |
| any other branch | `dev`, `dev-latest` |

## Build locally

    $ docker build --tag ghcr.io/hrzlgnm/tauri-builder-ubuntu:v1 .github/docker/tauri-builder-ubuntu/

## Publishing

> [!NOTE]
> No manual push is needed: the `docker` job in `.github/workflows/ci.yml`
> calls `.github/workflows/docker-reusable.yml`, which builds and pushes this
> context whenever its `Dockerfile` changes on `main` (or as `:dev` on other
> branches). Renovate updates the pinned base-image digest.
