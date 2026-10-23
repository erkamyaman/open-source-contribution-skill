# Discover the project

Do this first, in a fresh clone of your fork.

## 1. Rules for contributors and agents

| File | What to take from it |
| --- | --- |
| `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/*`, `.github/copilot-instructions.md` | Direct instructions for agents: package manager, test command, style rules |
| `CONTRIBUTING.md` | Submission process, quality bar, CLA or DCO, branch rules |
| `CODE_OF_CONDUCT.md` | Behavior expected |
| `docs/`, `contributing-docs/`, `DEVELOPER.md`, `HACKING.md` | Setup, build, test, debug, release details |
| `.github/PULL_REQUEST_TEMPLATE.md` | Sections the PR text must fill |
| `.github/ISSUE_TEMPLATE/` | Issue format and required reproduction |
| `.github/CODEOWNERS` | Who reviews what |
| `.editorconfig`, `.prettierrc`, linter configs | Formatting rules |

If a rule in one file contradicts another, the more specific and more recent one wins, and a maintainer comment on an issue beats both.

## 2. How to run and test

Find the real commands rather than guessing.

| Stack | Look in | Typical commands |
| --- | --- | --- |
| Node | `package.json` `scripts`, `.nvmrc`, `packageManager` field, lockfile | `pnpm|yarn|npm install`, `... test`, `... lint`, `... build` |
| Python | `pyproject.toml`, `tox.ini`, `noxfile.py`, `Makefile` | `pytest`, `tox`, `nox`, `ruff`, `mypy` |
| Rust | `Cargo.toml`, `justfile` | `cargo test`, `cargo fmt`, `cargo clippy` |
| Go | `go.mod`, `Makefile` | `go test ./...`, `go vet`, `gofmt` |
| JVM | `pom.xml`, `build.gradle` | `mvn test`, `./gradlew test` |
| Bazel | `MODULE.bazel`, `WORKSPACE` | `bazel test //path/...` |
| Any | `Makefile`, `justfile`, `Taskfile.yml` | `make test`, `just test` |

Use the package manager the repo pins. If `package.json` rejects npm or yarn, use pnpm. Match the language runtime version from `.nvmrc`, `.python-version`, `.tool-versions` or `rust-toolchain`.

## 3. What CI enforces

Open `.github/workflows/`. The jobs list the exact lint, format, build and test commands that must pass. Run the same ones locally before pushing.

## 4. Real style from history

```shell
git log --oneline -30
gh pr list --state merged --limit 15
```

Open two or three merged PRs close to your change: note the title format, description length, labels, and how review went.

## 5. Write down what you learned

Before coding, summarize for the user: the test command, the format command, the commit convention, any CLA or DCO, and the PR template sections.
