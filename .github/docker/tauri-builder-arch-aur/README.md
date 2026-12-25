# Tauri Builder (Arch AUR)

Arch Linux AUR packaging environment for Tauri applications, shared across
projects via `hrzlgnm/actions`.

- Image: `ghcr.io/hrzlgnm/tauri-builder-arch-aur`
- Base: `archlinux:base-devel` (digest pinned in the `Dockerfile`)
- Includes the AUR lint and packaging tooling and a `runner` user with
  passwordless sudo

## Pull

The package is public, so no registry credentials are needed:

    $ docker pull ghcr.io/hrzlgnm/tauri-builder-arch-aur:v1

Pin a digest in CI for reproducible builds:

    ghcr.io/hrzlgnm/tauri-builder-arch-aur:v1@sha256:<digest>

## Tags

| Branch | Tags |
| --- | --- |
| `main` | `v1`, `latest` |
| any other branch | `dev`, `dev-latest` |

## Build locally

    $ docker build --tag ghcr.io/hrzlgnm/tauri-builder-arch-aur:v1 .github/docker/tauri-builder-arch-aur/

## Publishing

> [!NOTE]
> No manual push is needed: the `docker` job in `.github/workflows/ci.yml`
> calls `.github/workflows/docker-reusable.yml`, which builds and pushes this
> context whenever its `Dockerfile` changes on `main` (or as `:dev` on other
> branches). Renovate updates the pinned base-image digest.
