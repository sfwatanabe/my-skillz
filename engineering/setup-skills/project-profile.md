# Project Profile

This file tells engineering skills which ecosystem-specific guidance to load and which commands to prefer in this repo.

## Ecosystems

List every detected ecosystem that is relevant to normal development.

| Ecosystem | Evidence | Scope |
| --- | --- | --- |
| TypeScript/Node | `package.json`, `tsconfig.json` | Example: frontend app |
| Go | `go.mod` | Example: backend service |
| .NET/C# | `*.sln`, `*.csproj` | Example: API |
| Python | `pyproject.toml`, `uv.lock` | Example: ML tooling |

Remove rows that do not apply. For mixed repos, keep each row and describe the scope precisely.

## Commands

Prefer repo-local commands over language defaults. If a command is not configured, write `not configured`.

| Purpose | Command | Source |
| --- | --- | --- |
| Install dependencies |  |  |
| Run tests |  |  |
| Run focused tests |  |  |
| Lint |  |  |
| Typecheck / compile |  |  |
| Format |  |  |
| Start dev server |  |  |

## Testing Conventions

- Test through public interfaces and observable behavior.
- Use the language-specific profile below only for ecosystems listed in this file.
- Do not load unrelated ecosystem guidance.

## Language Profiles

- TypeScript/Node: see `setup-skills/project-profile-typescript.md` in the skill source when this repo contains a TypeScript/Node scope.
- Go: see `setup-skills/project-profile-go.md` in the skill source when this repo contains a Go scope.
- .NET/C#: see `setup-skills/project-profile-dotnet.md` in the skill source when this repo contains a .NET scope.
- Python: see `setup-skills/project-profile-python.md` in the skill source when this repo contains a Python scope.

## Repo-Specific Overrides

Record deviations from language defaults here: nonstandard test runners, generated code rules, required services, environment managers, or commands that must not be run.
