# template-vite-plus-lib initialization

## CI and publication policy

Keep `.github/workflows/ci.yml` and `.github/workflows/publish.yml.disabled` unchanged by default. Publication runs on pushes to `main` (never replace with tag/release triggers). Change workflows only for an explicit user request or demonstrated project requirement, keep shared `totto2727-org/monorepo` actions on `@main`, and retain this policy in the generated `AGENTS.md`.

## 1. Establish the project and environment

- Confirm repository name, package name, purpose, license, and npm publication intent with the user instead of inventing ownership or credentials.
- Bootstrap Node.js 24+, the `packageManager` pnpm version, and `vp` on `PATH` before entering `nix develop` (supplies `nixfmt` only and runs `vp config`; CI uses `dev-shell: ci` + `setup-typescript@main`), then run `vp install --frozen-lockfile`. Review `.envrc` before running `direnv allow`.

## 2. Replace starter code and metadata

- Update name, version, description, repository URL, and license in `package.json`, `flake.nix` description, and `LICENSE`.
- Replace `src/greet.ts` and `src/greet.test.ts` with the requested library; keep `exports`, `types`, and `files: ["dist"]` aligned with `vp pack` (`pack.dts: true`). Keep `private: true` until publication is configured.
- Retain Vite+ formatting/linting (`@totto2727/oxlint/preset/library`), `@totto2727/gitignore-patterns`, `@tsconfig/strictest` + `@tsconfig/node-ts`, and `pnpm-workspace.yaml` (`minimumReleaseAge: 1440`, `minimumReleaseAgeStrict: true`, pinned `vite-plus` catalog and `vite`/`vitest` overrides).
- Do not add `CLAUDE.md`, `package.nix`, Nix package/CLI overlays, or Nix build CI.

## 3. Promote project documentation

- Customize `README_TEMPLATE.md` for consumer usage, prerequisites, `vp add <pkg>` setup, and every public export (no contributor build commands).
- Customize `AGENTS_TEMPLATE.md` keeping it slim (overview, non-obvious constraints, commands, and `specs/*.fsl` / `docs/` pointer for specifications).
- Replace the template docs and remove the `*_TEMPLATE.md` files:

```bash
rm README.md AGENTS.md
mv README_TEMPLATE.md README.md
mv AGENTS_TEMPLATE.md AGENTS.md
```

## 4. Configure optional npm publication

Keep `private: true` and `.github/workflows/publish.yml.disabled` until explicitly requested (delete the workflow if unwanted):

1. Ensure the npm package exists under an owner-controlled account/org and configure npm [Trusted Publishing](https://docs.npmjs.com/trusted-publishers/) for the exact GitHub owner, repository, and `publish.yml` (direct publication, job-scoped `id-token: write`, no long-lived tokens).
2. Protect `main`, review action pins, remove `private: true`, and rename `publish.yml.disabled` to `publish.yml`.
3. Merging validated changes with a new version into `main` runs `vp pack` and `totto2727-org/monorepo/.github/actions/publish-npm@main`. Do not add tag triggers or duplicate CI checks.

## 5. Validate and hand off

- Run `vp run fix` and `vp run ci` (`vp run --no-cache ci` for a fresh run).
- Inspect `dist/index.js` and `dist/index.d.ts`, pack with `vp pm pack --pack-destination tmp`, and test ESM import + strict NodeNext types in an isolated consumer under ignored `tmp/`. Remove temporary TypeScript consumers before final checks.
- Update `pnpm-lock.yaml` with `vp install` when dependencies change and `flake.lock` only when Nix inputs change. Review final docs for leftover placeholders before committing.
