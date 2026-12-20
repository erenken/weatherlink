# WeatherLink contributor guide

Preserve the v2 API contract and both .NET target frameworks. Use synthetic sensor fixtures and
never log API keys or request credentials.

## Verification

Run `dotnet build myNOC.WeatherLink.slnx -c Release -warnaserror` and
`dotnet test myNOC.WeatherLink.slnx -c Release --no-build`. Keep version calculation, symbol and
Source Link checks intact before NuGet publication.

## Pull requests

Use a branch named `work/<description>` and target `main`. Dependabot may use its own branches. Keep
documentation and tests with the change. Run
`npx --yes markdownlint-cli2@0.25.0 "**/*.md" ".github/**/*.md"` before submitting. Wait for all
required checks and resolve review conversations. Leave merges, tags and production releases to the
maintainer and configured automation.
