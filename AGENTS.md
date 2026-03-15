# AGENTS.md

## Cursor Cloud specific instructions

This is a **static portfolio site** (caven.dev) built with **Astro v2 + UnoCSS + TypeScript**. There is no backend, database, or API.

### Key commands

| Task | Command |
|------|---------|
| Dev server | `pnpm dev` (serves on port **3000**, not the Astro v4+ default of 4321) |
| Build | `pnpm build` (outputs to `dist/`) |
| Preview prod build | `pnpm preview` |

### Gotchas

- **Dev server port**: Astro v2 defaults to port **3000**, not 4321. Use `--host 0.0.0.0` to expose the server for browser testing in cloud environments.
- **No lint/test scripts**: The project does not define `lint` or `test` npm scripts. Validation is done via `pnpm build` (TypeScript + Astro compilation).
- **esbuild build scripts**: pnpm may warn about ignored build scripts for `esbuild`. The project works without approving them since esbuild resolves the correct platform binary via optionalDependencies. If issues arise, check the pnpm `onlyBuiltDependencies` config.
