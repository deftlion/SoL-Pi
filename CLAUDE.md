@agents-install.md

# Claude Code installation and configuration instructions

The imported protocol is mandatory for every SoL-Pi install, build, configuration, and validation task. Keep upstream Pi unmodified, protect credentials, and stop when a required validation command fails.

## Package manager

Use pnpm, never npm, for every command here, including the ones in the imported protocol. Locked installs use `pnpm install --frozen-lockfile` in place of `npm ci`; the protocol's `npm run <script>` and `npm audit` become `pnpm run <script>` and `pnpm audit`. Explicit user instructions take precedence over the protocol, and this is one.

## Tests

- `pnpm test` runs `vitest run`, which covers only `tests/**` (SoL-Pi v1). The `v2/` packages have their own suites (`node --test`, python3).
- Machine-readable results: `pnpm test --reporter=json --outputFile=<path>`. It exits non-zero on any failure.
- Never assert that output lacks `SoL-Pi`. The checkout path (an OSC 8 hyperlink) contains it, so assert on the banner text instead.
- `tests/package.test.ts` calls `npm pack --dry-run --json` on purpose, the only npm use despite the pnpm rule. npm 11 prints an array and npm 12 an object keyed by package name, so parse both.

## Git and CI

- `origin` is `deftlion/SoL-Pi` and `upstream` is `NVlabs/SoL-Pi`. Both are GitHub, so use `gh`, not `glab`.
- `.github/workflows/ci.yml` runs `pnpm run typecheck` and `pnpm test` (v1). `v2-tests.yml` runs the `v2/` suites. `PNPM_VERSION` in `ci.yml` pins pnpm via corepack, so keep it equal to `pnpm --version`. Pin actions by SHA, as `ci.yml` and `star-history.yml` do.

## Conventions

- Personal setup (gh account, machine paths) goes in `CLAUDE.local.md` (git-excluded), never in this file.
