# Changelog

Versions follow [docs/guide.md](docs/guide.md#versioning).

## [0.3.2] — 2026-12-23

No change to generated files for existing configurations.

- Site template used by `brclz init`: Wrangler 4.174.0, posthog-js 1.463.0 and
  `@iconify-json/tabler` 1.2.52.

## [0.3.1] — 2026-12-23

No change to generated files for existing configurations.

- Node.js 26.15.1 in `.node-version`, including the one `brclz init` copies into new sites.
  `engines.node` stays `>=26.0.0`.
- Newer dependencies in the site template used by `brclz init`, including Astro 7.5.2 and
  Wrangler 4.173.1 (which resolves a `ws` advisory).
- The reusable workflow passes shellcheck; its behaviour is unchanged.

## [0.3.0] — 2026-11-16

Initial public release.
