# Worked example: angular/angular

A strict project, to show what "reading the rules" produces.

- Agent file: `AGENTS.md` says use `pnpm`, run tests with `pnpm bazel test //target`, write standalone zoneless tests, and use the `gh` CLI for PRs.
- Guide: `CONTRIBUTING.md` sets a quality bar (search PRs, tie to an issue, well tested, no feature PRs without `help wanted`) and requires a signed CLA.
- Docs: `contributing-docs/` covers building and testing, coding standards, commit format, branching and `target:` labels, fixup commits, and docs authoring.
- Template: `.github/PULL_REQUEST_TEMPLATE.md` has a checklist, PR type, current and new behavior, and a breaking change question.
- Commands: `pnpm install`, `pnpm build`, `pnpm adev` for the docs site, `pnpm test //packages/core/test:test`, `pnpm ng-dev format changed`, `pnpm lint`.
- Commit: `fix(docs-infra): correct the quoted error message`, with scope rules and a required body except for `docs`.

For Angular itself, prefer the dedicated `angular-contribution` skill, which carries these details.
