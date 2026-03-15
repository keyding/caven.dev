# AGENTS.md

## Cursor Cloud specific instructions

This is a simple Astro v2 static portfolio site using pnpm and UnoCSS.

### Services

| Service | Command | Port |
|---------|---------|------|
| Astro dev server | `pnpm dev` | 3000 |

### Key notes

- **No lint or test scripts** are defined in `package.json`. The project has no ESLint, Prettier, or test framework configured.
- **No Docker, database, or backend** — this is a purely static site.
- The `pnpm.onlyBuiltDependencies` field in `package.json` allows esbuild post-install scripts to run non-interactively. Without it, `pnpm install` will skip esbuild builds and `pnpm build`/`pnpm dev` will fail.
- For available scripts, see `package.json` (`dev`, `start`, `build`, `preview`).
- The site's core interactive feature is a **theme switcher** (Sun/Sea/Forest) at the bottom of the page.
