# mizuya

Shared Operata configs, consumed by other repos directly instead of through a git
submodule: a base [hk](https://github.com/jdx/hk) lint/hook config, distributed as a
[Pkl](https://pkl-lang.org) package, and a base [mise](https://mise.jdx.dev) toolchain
plus lint tasks.

On top of the base, a repo can opt into any of these [stack packs](#stack-packs):

- `docker`: hadolint.
- `github-actions`: jactionlint.
- `go`: golangci-lint, go mod tidy. govulncheck is pinned as a tool but left for you to
  wire into your own task, same as other Go repos in Operata.
- `kubernetes`: kubeconform, plus helm lint and kubeconform over each chart's rendered
  manifests. flux2 is pinned as a tool.
- `python`: ruff, ruff format, ty. uv is pinned as a tool.
- `terraform`: terraform fmt/validate, tflint. trivy is pinned as a tool.

Releases are tagged `v<version>`; see [`CHANGELOG.md`](CHANGELOG.md) for what changed in
each one.

## Usage

### hk config

In a consuming repo's `hk.pkl`:

```pkl
amends "package://github.com/operata/mizuya/releases/download/v0.1.0/mizuya@0.1.0#/hk/base.pkl"
```

Re-declaring `steps { }` in that file merges your repo's own stack-specific steps into
the shared base rather than replacing it. See [`hk.pkl`](hk.pkl) in this repo for an
example consumer.

For steps built from [hk's Builtins](https://github.com/jdx/hk), import
`hk/Builtins.pkl` from the same package/version instead of pinning `jdx/hk`'s package
URL yourself, so you stay on the hk version `base.pkl` was built against:

```pkl
import "package://github.com/operata/mizuya/releases/download/v0.1.0/mizuya@0.1.0#/hk/Builtins.pkl" as Builtins
```

### Stack packs

Each stack ships an opt-in hk steps fragment plus a matching mise tools fragment. Pull
in only the ones your repo needs; spread a fragment's `steps` into your own `hk.pkl`:

```pkl
amends "package://github.com/operata/mizuya/releases/download/v0.1.0/mizuya@0.1.0#/hk/base.pkl"
import "package://github.com/operata/mizuya/releases/download/v0.1.0/mizuya@0.1.0#/github-actions/hk.pkl" as GithubActions

steps {
  ...GithubActions.steps
}
```

```toml
include = [
  "git::https://github.com/operata/mizuya.git//github-actions/mise.toml?ref=v0.1.0",
]
```

Slow steps:

- A fragment may tag a slow or network-heavy step with `profiles = List("slow")`, eg:
  the full-ruleset `golangci-lint` step in `go/hk.pkl`.
- `hk check` and `hk fix` skip those steps by default.
- `hk check --slow` (or `HK_PROFILE=slow`) runs them.
- The shared `lint:check`/`lint:fix` tasks (see below) already pass `--slow`, so
  `mise run lint:check` runs them with nothing extra.

### mise config + tasks

In a consuming repo's `mise.toml`, pull in the shared toolchain (hk + its linters) and
the `lint:check`/`lint:fix` tasks:

```toml
include = [
  "git::https://github.com/operata/mizuya.git//mise.toml?ref=v0.1.0",
]
[task_config]
includes = [
  "git::https://github.com/operata/mizuya.git//tasks?ref=v0.1.0",
]
```

Bump the `ref` to pick up a newer release of either. A stack's explicit `[tools]`
entries in your own `mise.toml` take precedence over the included fragment's, so a
shared version pin is a default you can override, not a floor.

## Development

Requires [mise](https://mise.jdx.dev). Install the pinned toolchain:

```sh
mise install
```

Lint/format checks run through [hk](https://github.com/jdx/hk):

```sh
mise run lint:check  # check
mise run lint:fix     # auto-fix
```

Each stack has a sample consumer under `tests/`, checked with `pkl test`:

```sh
mise run test
```

## Releases

Versioning and the `CHANGELOG.md` are managed by [knope](https://knope.tech) from
Conventional Commits. Every push to `main` opens/updates a `release` PR; merging it tags
the release and publishes the Pkl package to GitHub Releases. See `knope.toml` and
`.github/workflows/` for the full pipeline.
