# Tauri Builder (Arch AUR)

Arch Linux AUR packaging environment for Tauri applications, shared across
projects via `hrzlgnm/actions`.

- Image: `ghcr.io/hrzlgnm/tauri-builder-arch-aur`
- Base: `archlinux:base-devel` (digest pinned in the `Dockerfile`)
- Runs as `root` unless a step switches user

Tags and digest pinning are documented in the
[root README](../../../README.md#docker-images).

## Included tooling

- AUR lint and packaging: `makepkg`, `namcap`
- Build: `cargo`, `rust`, `nodejs`, `pnpm`, `cargo-auditable`, `patchelf`
- Tauri system libraries: `gtk3`, `webkit2gtk-4.1`, `libayatana-appindicator`,
  `librsvg`, `gdk-pixbuf2`
- Utilities: `git`, `github-cli`, `jq`, `openssh`, `sudo`

Not included: `npm` and the Tauri CLI.

A `runner` user with passwordless sudo exists for steps that must not run as
`root`, such as `makepkg`, which refuses to run as `root`.

## Pull

The package is public, so no registry credentials are needed:

    $ docker pull ghcr.io/hrzlgnm/tauri-builder-arch-aur:v1

## Use in a workflow

Run the job in the image and lint a `PKGBUILD` with the
[`aur-makepkg-lint`](../../../README.md#lint-generated-pkgbuild) action, which
runs `namcap` and `makepkg --verifysource` as the `runner` user:

```yml
jobs:
  lint-pkgbuild:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/hrzlgnm/tauri-builder-arch-aur:v1
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
      # Checkout ran as root; makepkg needs a directory the runner user can write to.
      - run: chown -R runner "$GITHUB_WORKSPACE/packaging"
      - uses: hrzlgnm/actions/.github/actions/aur-makepkg-lint@v2.13.1
        with:
          workdir: ${{ github.workspace }}/packaging
```

The `chown` step is needed because the job runs as `root`, so `actions/checkout`
leaves the checkout owned by `root`, while the lint action runs as `runner`.
The lint step fails when `namcap` reports a warning or an error.

## Build locally

    $ docker build --tag ghcr.io/hrzlgnm/tauri-builder-arch-aur:v1 .github/docker/tauri-builder-arch-aur/

## Publishing

> [!NOTE]
> No manual push is needed: the `docker` job in `.github/workflows/ci.yml`
> calls `.github/workflows/docker-reusable.yml`, which builds and pushes this
> context whenever its `Dockerfile` changes on `main` (or as `:dev` on other
> branches), and on every scheduled or manually triggered CI run. Renovate
> updates the pinned base-image digest.
