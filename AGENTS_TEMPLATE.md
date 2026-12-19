# template-vite-plus-lib

Replace this line with a one-sentence summary of what the library provides.

## Scope and commands

- Bootstrap Node.js 24+, the `packageManager` pnpm version, and `vp` on `PATH` before entering `nix develop` (supplies `nixfmt` and runs `vp config`), then run `vp install --frozen-lockfile`.
- `vp run fix`: Apply Vite+ formatting and supported lint fixes (`vp check --fix`).
- `vp run check`: Run formatting, Oxlint (`@totto2727/oxlint/preset/library`), and TypeScript type checks.
- `vp run test`: Run unit tests once (`@effect/vitest`).
- `vp run build`: Build ESM output and `.d.ts` declarations to `dist/` via `vp pack`.
- `vp run ci`: Run `check`, `test`, and `build` concurrently (`vp run --no-cache ci` for a fresh run).
- `vp pm pack -- --dry-run` / `vp pm pack --pack-destination tmp`: Inspect or test a packed npm archive under ignored `tmp/`. Remove temporary TypeScript consumers before running `vp run check` because TypeScript discovery does not honor `.gitignore`.

## Principles and constraints

- Keep requirements, state transitions, invariants, and protocol specifications in `specs/*.fsl` (FSL) or `docs/`, not in `AGENTS.md`.
- Keep `AGENTS.md` canonical; do not create `CLAUDE.md`.
- Export the public ESM API from `src/greet.ts` (or the configured entry point) with `types` before `import` in `package.json` `exports` and `files: ["dist"]`.
- Keep formatter and linter exclusions synchronized with `.gitignore` via `@totto2727/gitignore-patterns` in `vite.config.ts`, and preserve `@tsconfig/strictest` + `@tsconfig/node-ts` in `tsconfig.json`.
- Use `pnpm` only; keep `minimumReleaseAge: 1440`, `minimumReleaseAgeStrict: true`, and the pinned `vite-plus` catalog with matching `vite` alias and `vitest` overrides in `pnpm-workspace.yaml`.
- Do not add `package.nix`, Nix package/CLI overlays, or Nix build CI.
- Keep CI and publication workflows unchanged unless explicitly requested. Publication runs on pushes to `main` via npm OIDC (never add tag triggers or long-lived tokens); keep `private: true` and `publish.yml.disabled` until npm Trusted Publishing is configured.
