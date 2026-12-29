# Kuack Docs

Docs-as-code source of truth for Kuack documentation, published from `public/` by version and consumed by the project website.

## Key Paths

- `public/manifest.json` - Lists available documentation versions (`value`, `label`).
- `public/1.x/manifest.json` - Sidebar navigation tree (`id`, `title`, `path`, optional nested `children`).
- `public/1.x/` - Versioned Markdown docs covering intro, quickstart, architecture, concepts, use cases, project status, and roadmap.
- `scripts/package-assets.sh` - Release packaging script.
- `.markdownlint.json`, `.markdownlintignore`, `.prettierrc` - Formatting and lint rules.

## Cross-Repo Expectations

- Every new doc added under `public/<version>/` must be registered in `public/<version>/manifest.json`.
- Keep architecture, status, roadmap, and limitation docs aligned with `../kuack`, `../node`, `../agent`, `../registry`, `../helm`, and `../c2w-examples`.
- Docs describe current state, not history; rewrite existing pages in place when behavior or decisions change.

## Development and Verification

- `make check` - Runs `lint` (`markdownlint '**/*.md'`) and `format` (`prettier --write '**/*.md'`).
- `make package` - Runs `./scripts/package-assets.sh 0.0.0-test`.
- Commits follow Conventional Commits (`commitlint` and `gitleaks` via `.pre-commit-config.yaml`).

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart | `../kuack` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript) | `../agent` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis) | `../registry` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` | `../helm` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust) | `../checker` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images | `../c2w-examples` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment | `../devspace` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite | `../e2e` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`, this repo) | `.` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
