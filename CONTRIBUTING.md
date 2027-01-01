# Contributing to Tracelet

Read [AGENTS.md](AGENTS.md), [the product contract](docs/spec.md) and [architecture](docs/architecture.md). For an issue, describe the Chrome version, platform, exact step and expected result using an authored page. Leave real recordings, personal data and field values out of the report.

1. Keep capture explicit, bounded and local to the selected tab. Preserve the warning about visible content. Keep sensitive controls manual, parameterize fields and require approval for every replay action.
2. Keep the extension free of remote code, analytics and host permissions. Use text nodes or form values for all recorded and imported labels. Separate workflow metadata from video storage.
3. For docs, check links, inspect changed examples and run `git diff --check`. For implementation work, propose a focused check against the [existing boundaries](docs/proposals/focused-checks.md). Observe the storage and execution limits in AGENTS.md. Avoid repeating closed suites.
4. In your pull request, state what changed, the synthetic input, what was observed and what remains untested. Distinguish scripted events, installed-extension behavior and real capture. Keep historical receipts and downloadable artifacts intact.

The project uses the [MIT license](LICENSE).
