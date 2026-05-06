# .NET / C# Project Profile

Load this only when `docs/agents/project-profile.md` lists a .NET scope.

## Detection

- `*.sln`
- `*.csproj`
- `global.json`
- `Directory.Build.props`
- Test projects using xUnit, NUnit, or MSTest packages

Treat the repo as C#/.NET unless project files clearly indicate F# or VB.

## Command Defaults

Prefer repo-local runners. Common fallbacks:

- Restore/build/test: `dotnet test`
- Focused test: `dotnet test --filter FullyQualifiedName~TestName`
- Format: `dotnet format` if configured for the repo.

## Testing Guidance

- Test public behavior through application services, controllers, handlers, or domain modules rather than private methods.
- Use the repo's established test framework: xUnit, NUnit, or MSTest.
- Keep nullable reference type expectations explicit.
- Pass `CancellationToken` through async and I/O-facing APIs.
- Use dependency injection at system seams, but avoid introducing interfaces for single implementations unless tests or alternate adapters justify the seam.
