# Coding-Box Rules for divine-exit

## Repository Overview

`divine-exit` is a React 18 + TypeScript + Vite static web application for Divine account and data export workflows.

Key directories and files:
- `src/`: React UI (`App.tsx`, `main.tsx`, `styles.css`), `lib/`, `fixtures/`, `test/`, and co-located `*.test.ts` / `*.test.tsx` Vitest suites (`jsdom`, `@testing-library/react`).
- `scripts/`: Auxiliary smoke test scripts (`live-export-gate.ts`).
- `package.json`, `package-lock.json`, `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `vite.config.ts`, `eslint.config.js`: Package, TypeScript, Vite, and ESLint configurations.

## Offline Validation Commands

Coding-Box installs dependencies during baseline seeding using `npm ci --ignore-scripts` against `package.json` and `package-lock.json`, then runs validation offline (`--network=none`):

1. `npm run lint` (`eslint .`)
2. `npx vitest run --no-cache` (runs the Vitest unit suite without writing cache to read-only `node_modules/.vite`)
3. `npm run build` (`tsc -p tsconfig.app.json --noEmit && vite build`)

`npm run build` typechecks `src/` only. No check typechecks `scripts/` or `vite.config.ts`, so verify type-level changes there by reading them.

All three checks must pass without network access. Do not commit generated `dist/` output.

## CI-Only Checks (Not Run Inside Coding-Box)

- Full CI workflow (`.github/workflows/ci.yml`) runs `npm ci` and `npm test`.
- Live smoke script (`npm run smoke:live-export-gate`) requires live external endpoints and does not run in Coding-Box.
- Semantic PR title validation (`.github/workflows/semantic_pr.yml`): use a Conventional Commits PR title such as `fix(deps): ...`, `fix: ...`, or `chore: ...`.

## Protected Test Paths and Diff Scope

- The existing test suites, `src/test/**`, `vite.config.ts`, `eslint.config.js`, and `tsconfig*.json` are protected (`protectedTestPaths`). Do not weaken, skip, or modify existing tests, or relax test, lint, or TypeScript settings, to make a failing check pass. If the issue requires editing one of these files, say why in the pull request.
- `src/fixtures/**` is application code that the tests also import. Do not change a fixture only to make a failing test pass.
- You may add a new `*.test.ts` or `*.test.tsx` file when a bug fix or security remediation needs regression coverage. Test suites are listed by name in `protectedTestPaths`, so a new one is protected once a maintainer adds it there.
- Keep diffs tightly scoped to the issue. Do not modify `.github/workflows/` or unrelated docs unless explicitly required.

## Security and Dependency Remediation Guidelines

- For npm dependency updates, keep `package.json` and `package-lock.json` minimal and consistent so `npm ci --ignore-scripts` remains deterministic and offline-safe.
- Avoid introducing `dangerouslySetInnerHTML`, unsafe URL handling, or untrusted HTML rendering. Keep export file generation and download handling safe against injection.
- Never log, echo, or commit secrets, tokens, or user credentials.
- The owner export client authorizes each request with a NIP-98 event (`src/lib/nip98.ts`, called from `src/lib/ownerExportClient.ts`). Keep it bound to that request through the `u` and `method` tags, plus the `payload` hash when there is a body. Sign a new event for every request, and never a broader or reusable one.
- Keep unit tests deterministic under `jsdom` with zero live external network requests.

## Review and Commit Expectations

- Keep TypeScript types strict under `tsconfig.app.json` and do not add ESLint warnings. The `lint` check fails only on errors, so read its output for warnings.
- Verify `npm run lint`, `npx vitest run --no-cache`, and `npm run build` before finalizing a commit, and write concise, factual commit and pull request descriptions.
- Keep `package-lock.json` synchronized with `package.json` so `npm ci --ignore-scripts` remains deterministic in offline container environments, and avoid adding unnecessary runtime dependencies.

