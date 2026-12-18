@agents-install.md

# Claude Code installation and configuration instructions

The imported protocol is mandatory for every SoL-Pi install, build, configuration, and validation task. Keep upstream Pi unmodified, protect credentials, and stop when a required validation command fails.

## Package manager

Use pnpm, never npm, for every command here, including the ones in the imported protocol. Locked installs use `pnpm install --frozen-lockfile` in place of `npm ci`; the protocol's `npm run <script>` and `npm audit` become `pnpm run <script>` and `pnpm audit`. Explicit user instructions take precedence over the protocol, and this is one.

## Tests

- `pnpm test` runs `vitest run`, which covers only `tests/**` (SoL-Pi v1). The `v2/` packages have their own suites (`node --test`, python3).
- Machine-readable results: `pnpm test --reporter=json --outputFile=<path>`. It exits non-zero on any failure.
