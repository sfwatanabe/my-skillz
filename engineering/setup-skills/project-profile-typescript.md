# TypeScript / Node Project Profile

Load this only when `docs/agents/project-profile.md` lists a TypeScript or Node scope.

## Detection

- `package.json`
- `tsconfig.json`
- `vite.config.*`, `next.config.*`, `vitest.config.*`, `jest.config.*`, `playwright.config.*`
- Lockfiles: `pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lockb`

## Command Defaults

Prefer scripts from `package.json` or repo docs. Common fallbacks:

- Install: package-manager-specific install command from the lockfile.
- Test: `npm test` or the repo's configured test script.
- Focused test: test runner command with a file path or test name filter.
- Lint: `npm run lint` if configured.
- Typecheck: `npm run typecheck` or `tsc --noEmit` if configured.

Do not assume npm if the repo has a pnpm, yarn, or bun lockfile.

## Testing Guidance

- Prefer integration-style tests through exported functions, routes, components, or public modules.
- Mock only system boundaries: network, time, randomness, filesystem, browser APIs, and third-party services.
- Avoid asserting on internal hook calls, private helpers, or collaborator call counts unless that is the public contract.
- Keep React/UI tests focused on user-observable behavior and accessibility roles when applicable.
