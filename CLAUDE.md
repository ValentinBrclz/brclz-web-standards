# CLAUDE.md: project rules

@AGENTS.md

Shared configuration and checks for Astro static sites on Cloudflare Workers Static Assets: an ESM
package (`src/`), the `brclz` CLI (`bin/`), a site template (`templates/astro-static/`), Claude Code
files for consumer projects (`claude/`) and a reusable CI workflow. For implementation standards and
integration instructions, read `README.md`, `docs/guide.md` and `docs/architecture.md`.

## Code ownership

This codebase is yours. What it's for and how it's built are your call, and you are going to be the one that keeps building on it.

## Conventions

- The `claude/` directory contains rules, skills and settings for **consumer projects** (installed by
  `brclz install-claude`), not for this repository.
- JavaScript with JSDoc, no build step. `types/` is generated: after changing JSDoc types run
  `npm run types`, never edit it by hand.
- `claude/rules/general.md` is the source of the shared block in both `AGENTS.md` files: edit it,
  then run `npm run agents`.
- `src/posthog-client.mjs` and `src/headers-runtime.mjs` import nothing (browser and Worker bundles).
- Unknown configuration keys are errors (`src/schema.mjs`).
- A change to generated output for an existing configuration is breaking: record it in
  `CHANGELOG.md` (see `docs/guide.md#versioning`).
- Sites install the default branch and call `reusable-astro-ci.yml@main`: merging to `main` reaches
  consumers without a release. It deploys nothing: no Cloudflare Worker is built from this
  repository.
- The `@biomejs/biome` peer range must accept the version pinned in
  `templates/astro-static/package.json`, otherwise `brclz init` fails to install.
- `README.md` status and `CHANGELOG.md` follow the `package.json` version; documentation refers to
  no release tag (`tests/docs-version.test.mjs`).
- Workflows pin actions to commit SHAs and keep `persist-credentials: false`.
- Code, comments and documentation are in English. `.github/workflows/claude-review.yml` is in French.

## Verification

- `npm ci`, then `npm run verify` must pass before committing (Biome, type check, declaration drift,
  `AGENTS.md` drift, tests).
- `npm run test:smoke` (network) when touching templates, the CLI, packaging or dependencies. If the
  Playwright browser cannot be downloaded, set `SMOKE_CHROMIUM_PATH`.
- Workflow changes: `pipx run zizmor==1.33.1 --offline .github/workflows` and `actionlint`, with
  shellcheck installed (versions as in `ci.yml`).
- A successful static build is not evidence that production Cloudflare routing was tested.
- Never disable or bypass a test or check to get a green result, unless asked to.

## Git

Conventional Commits in English, one commit per topic, selective `git add`, no force-push. Pull
request titles are linted by CI and become the squash commit message. Check a message with
`printf '%s\n' "feat: add x" | npx --no-install commitlint`.
