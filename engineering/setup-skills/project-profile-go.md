# Go Project Profile

Load this only when `docs/agents/project-profile.md` lists a Go scope.

## Detection

- `go.mod`
- `go.work`
- `*_test.go`
- `Makefile` or `justfile` wrapping Go commands

## Command Defaults

Prefer repo-local runners. Common fallbacks:

- Test: `go test ./...`
- Focused test: `go test ./path/to/pkg -run TestName`
- Compile: `go test ./...` unless the repo has a separate build command.
- Format: `gofmt` or the repo's wrapper.

## Testing Guidance

- Prefer table tests for input/output behavior when cases vary by data.
- Keep tests in the package that best matches the public interface under test; use external test packages when verifying caller-visible behavior.
- Define interfaces at the consumer side when a dependency must vary.
- Pass `context.Context` through I/O and cancellation-aware operations; do not hide it in globals.
- Use fakes or local test services at system seams; avoid mocking internal functions.
