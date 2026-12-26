# Tauri Builder (Ubuntu)

Ubuntu build environment for Tauri applications, shared across projects via
`hrzlgnm/actions`.

- Image: `ghcr.io/hrzlgnm/tauri-builder-ubuntu`
- Base: `ubuntu:latest` (digest pinned in the `Dockerfile`)
- Runs as `root`

Tags and digest pinning are documented in the
[root README](../../../README.md#docker-images).

## Included tooling

- Tauri system libraries: `libwebkit2gtk-4.1-dev`, `libayatana-appindicator3-dev`,
  `librsvg2-dev`
- Build and utilities: `build-essential`, `ca-certificates`, `curl`, `file`,
  `git`, `gh`, `gpg`, `jq`

Not included: the Rust toolchain, Node.js and the Tauri CLI. Install them in
the job, as the example below does.

## Pull

The package is public, so no registry credentials are needed:

    $ docker pull ghcr.io/hrzlgnm/tauri-builder-ubuntu:v1

## Use in a workflow

Run the job in the image, add the missing toolchain, and build. The example
assumes an npm project such as one scaffolded with `create-tauri-app`, which
provides the `tauri` script and the Tauri CLI as an npm dev dependency. `npm
ci` needs a committed `package-lock.json`; a fresh scaffold does not include
one, so run `npm install` once locally and commit the lockfile:

```yml
jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/hrzlgnm/tauri-builder-ubuntu:v1
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
      - uses: dtolnay/rust-toolchain@d915a31d3cb64096b97269d1c7dd6373c82e7d31 # v1
        with:
          toolchain: stable
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7
        with:
          node-version: 24
      - run: npm ci
      - run: npm run tauri build
```

The installers end up in `src-tauri/target/release/bundle/`.

## Build locally

    $ docker build --tag ghcr.io/hrzlgnm/tauri-builder-ubuntu:v1 .github/docker/tauri-builder-ubuntu/

## Publishing

> [!NOTE]
> No manual push is needed: the `docker` job in `.github/workflows/ci.yml`
> calls `.github/workflows/docker-reusable.yml`, which builds and pushes this
> context whenever its `Dockerfile` changes on `main` (or as `:dev` on other
> branches), and on every scheduled or manually triggered CI run. Renovate
> updates the pinned base-image digest.
