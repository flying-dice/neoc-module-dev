# CI, release and pins

## One NeoC version in three places

| | a release (`0.2.0`) | edge (NeoC `develop`) |
|---|---|---|
| `neoc-module` in Cargo.toml | `{ git = "https://github.com/flying-dice/neoc", tag = "v0.2.0" }` | `{ git = "…", rev = "<develop commit>" }` |
| kit image | `ghcr.io/flying-dice/neoc-module-kit:0.2.0` | `ghcr.io/flying-dice/neoc-module-kit:edge` |
| workflows | `uses: …@v0.2.0` with `neoc: 0.2.0` | `uses: …@develop` with `neoc: edge` |

mlua-ir follows the rev NeoC pins. Change all of them together; the kit refuses a mix before building (exit 2, naming
the fix), and refuses a library its neoc would not load after building. Under edge a `rev` other than the kit's commit
only gets a note, since the ABI check decides.

## Images

NeoC's `images.yml` publishes `neoc`, `neocloud` and `neoc-module-kit` for linux/amd64 and linux/arm64:
`ghcr.io/flying-dice/<image>` is the default and the name to pin; Docker Hub `flyingdice/<image>` carries the same
images and tags for GUIs and tools that only source from Docker Hub. `edge` follows each push to `develop`;
`<version>`, `<major>.<minor>` and `latest` follow tags. New GHCR packages start private: an org admin makes each
public once in the GitHub UI.

## Caller workflows

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
  actions: read          # lets the workflow check its own ref against `neoc`
jobs:
  ci:
    uses: flying-dice/neoc/.github/workflows/native-module-ci.yml@develop   # @v0.2.0 at a release
    with:
      neoc: edge                                                           # 0.2.0 at a release
```

The CI runs, on Linux amd64 and arm64 in the kit: `doctor`, `spec` (with the bench), `spec --coverage --no-bench`,
`units` and `coverage-units`, writing bench.md and both coverage reports to the job summary and uploading `bench/out`.
On macOS arm64 and x86-64 it builds the release library and runs the spec against the `v<neoc>` neoc binary; for edge,
which has no macOS binaries, those jobs are skipped with a notice. Inputs: `config` (bench/kit.toml), `spec-args`,
`units`, `coverage`, `macos` (all true by default) and `kit-image`.

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  release:
    permissions:
      contents: write    # attach to the release (checked on every run, not only tags)
      actions: read
    uses: flying-dice/neoc/.github/workflows/native-module-release.yml@v0.2.0
    with:
      neoc: 0.2.0
```

The release builds Linux (ubuntu-22.04, ubuntu-22.04-arm: glibc 2.35) and macOS (macos-15, macos-15-intel), names the
library `neoc-<name>.so|dylib`, checks it with `neoc module check`, packages `neoc-<name>-<version>-<target>.tar.gz`
with `types/<name>.d.luau` and a manifest.json (name, version, target, ABI, neoc), writes a `.sha256` for each, tests
each archive, and on a tag `v<crate version>` attaches them to the GitHub release. It refuses edge.
