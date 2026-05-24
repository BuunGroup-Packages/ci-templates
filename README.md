# CI templates

Reusable GitHub Actions workflows for Buun Group projects: PR checks, Cloudflare
Workers + Pages deploys, D1 migrations, supply-chain audit, and Changesets
releases. Built to the standards in `BuunGroupCore/standards`
(`docs/standards/packs/cloudflare/ci-cd.md`, `core/dependencies.md`).

## How it works

- **`.github/workflows/*`** are **reusable** workflows (`workflow_call`). Call them
  with `uses: BuunGroup-Packages/ci-templates/.github/workflows/<name>.yml@<ref>`.
- **`starters/*`** are **copy-paste caller** workflows. Drop one into your repo's
  `.github/workflows/` and edit the inputs (project names, paths).

Pin the `@ref` to a tag or commit SHA in real use (see Pinning below).

## Reusable workflows

| Workflow | Purpose | Key inputs / secrets |
|---|---|---|
| `node-ci.yml` | install + typecheck + lint + test + build | `node-version`, `run-build`, `working-directory` |
| `standards.yml` | run the buun standards gates (.standards submodule) | (var `RUN_STANDARDS_CI`) |
| `dependency-audit.yml` | `pnpm audit` + OSV + license allowlist | `working-directory` |
| `deploy-worker.yml` | deploy a Hono/Worker, optional D1 migrate first | `environment`, `run-migrations`; `CLOUDFLARE_*` |
| `deploy-pages.yml` | build + deploy a Vite/React app to Pages | `environment`, `project-name`; `CLOUDFLARE_*` |
| `d1-migrate.yml` | apply D1 migrations to an environment | `environment`, `database`; `CLOUDFLARE_*` |
| `release.yml` | Changesets version PR + publish | `publish-command`; `NPM_TOKEN` (optional) |
| `codeql.yml` | GitHub CodeQL SAST (free public; private needs GHAS) | `languages` |
| `semgrep.yml` | Semgrep OSS scan (free) | `config` (default `auto`) |
| `gitleaks.yml` | Secret scanning via the free gitleaks binary | `version` |
| `dependency-review.yml` | Block PRs adding vulnerable / banned-license deps (GitHub-native) | (PR only) |
| `e2e.yml` | Playwright end-to-end (chromium) | `working-directory` |
| `lighthouse.yml` | Lighthouse CI on the built app | `working-directory`, `build-command`, `dist` |
| `commitlint.yml` | Conventional Commits check on PR | (uses repo config) |
| `spellcheck.yml` | Typo check (crate-ci/typos) | - |

## Starters

| Starter | Trigger | Does |
|---|---|---|
| `pr.yml` | pull_request | node-ci + standards + audit + dependency-review + commitlint + spellcheck |
| `deploy-preview.yml` | push to any non-main branch | deploy worker + pages to `preview` |
| `deploy-production.yml` | push to main | migrate, then deploy worker + pages to `production` |
| `security.yml` | PR + push main + weekly | codeql + semgrep + gitleaks |
| `quality.yml` | pull_request | playwright e2e + lighthouse |
| `stale.yml` | schedule (daily) | close stale issues/PRs |

## Setup

1. **GitHub Environments**: create `preview` and `production`. Put
   `CLOUDFLARE_API_TOKEN` (least-privilege: Workers + Pages + D1 edit for that
   project) and `CLOUDFLARE_ACCOUNT_ID` in each. Add **required reviewers** to
   `production`.
2. Copy the starters you need into `.github/workflows/`, edit `project-name` +
   `working-directory`.
3. Ensure your apps define wrangler `[env.preview]` / `[env.production]` (see the
   cloudflare standard) and the package scripts (`build`, `typecheck`, `lint`,
   `test`).

## Conventions baked in (per the standards)

- **Least-privilege `permissions`** on every workflow (`contents: read` by default).
- **GitHub Environments** hold deploy secrets, not repo-wide secrets; production
  gated by reviewers.
- **`--frozen-lockfile --ignore-scripts`** installs (supply-chain: no postinstall).
- **Concurrency groups** so deploys never overlap; deploys are not cancelled
  mid-flight, Pages previews are.
- **Audit fails on high+ CVEs** in prod deps; license allowlist enforced.

## Pinning (important)

These templates reference actions by **version tag** for readability. Per
`dependencies.md`, actions must be **pinned by commit SHA** in production. The
shipped `renovate.json` (with `helpers:pinGitHubActionDigests` + a 7-day
cooldown) **auto-pins every action to a SHA** on first run and keeps them
current. Enable Renovate on repos that adopt these, or pin the `@ref` of the
reusable-workflow `uses:` yourself.
