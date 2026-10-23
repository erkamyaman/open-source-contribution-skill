---
name: open-source-contribution
description: Find, prove and prepare a pull request to any open source project by discovering and following that project's own rules: AGENTS.md or CLAUDE.md, CONTRIBUTING.md, developer docs, PR and issue templates, CI workflows, package scripts, commit style and test commands. Trigger when asked to contribute to an open source repo, fix a docs error or small bug upstream, run an unfamiliar project's tests, write a commit message that matches a project's convention, or prepare a PR.
license: MIT
metadata:
  author: erkamyaman
  version: '1.1'
---

# Open source contribution

Take one small, proven fix from "I found a problem" to a pull request the maintainers can merge, in a project you have not worked in before. The project's own rules always win over the defaults here.

## Step 0: discover the project's rules

Read these before changing anything. See [discover-project.md](references/discover-project.md) for the full checklist and how to find test and run commands.

1. Agent files: `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, `.github/copilot-instructions.md`.
2. `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `docs/` or `contributing-docs/`, `DEVELOPER.md`, `README.md`.
3. `.github/PULL_REQUEST_TEMPLATE.md` and `.github/ISSUE_TEMPLATE/`.
4. How to run and test: `package.json` scripts, `Makefile`, `justfile`, `tox.ini`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `.nvmrc`, `.tool-versions`.
5. CI: `.github/workflows/`. Whatever CI runs, you should run locally.
6. Recent merged PRs and `git log`, to copy the real style.

## Workflow

1. **Find.** Pick a real problem: an issue labeled `good first issue` or `help wanted`, a broken link or wrong example in the docs, or a bug hit while using the project. Search open and closed issues and PRs so the work is not duplicated. Ask in an issue before large or speculative work. See [find-and-prove.md](references/find-and-prove.md).
2. **Prove.** Reproduce the problem yourself before changing anything, and keep the proof: failing output, page URL, screenshots.
3. **Prepare.** Branch from the up-to-date default branch, make the smallest change, run the project's format, lint and tests, then write the commit and the PR text. See [commit-and-pr.md](references/commit-and-pr.md) and [testing-and-running.md](references/testing-and-running.md).

## Which reference to open

| Task | Reference |
| --- | --- |
| Read a new repo's rules, find run and test commands | [discover-project.md](references/discover-project.md) |
| Choose what to fix, reproduce it, collect proof | [find-and-prove.md](references/find-and-prove.md) |
| Run, build, test, format, lint in any stack | [testing-and-running.md](references/testing-and-running.md) |
| Commit message, branch, PR text, review feedback | [commit-and-pr.md](references/commit-and-pr.md) |
| Fixing documentation | [docs-fixes.md](references/docs-fixes.md) |
| A worked example for a large, strict project | [worked-example-angular.md](references/worked-example-angular.md) |

## Git actions

Only commit, push or open the PR when the user asks for that exact action. Never add a Co-Authored-By line or any Claude attribution to commits or PR text.
