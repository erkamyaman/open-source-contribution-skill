# Commit and PR

The project's guide wins. Defaults below apply when it is silent.

## Branch

- Fork, then `git remote add upstream <original url>`.
- `git fetch upstream` and branch from `upstream/<default branch>`. One fix per branch.
- Name the branch after the fix: `fix-broken-router-link`.

## Sign-off

- If a CLA is required, sign it once and author commits with the matching email.
- If the project requires DCO, commit with `git commit -s`.

## Commit message

Copy the style in recent history. If the project uses Conventional Commits:

```
<type>(<scope>): <short summary>

<body: why the change is made>

<footer: Fixes #123>
```

- Types usually include `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`.
- The scope is the package or area, as the project defines it.
- Summary: imperative, present tense, lowercase start, no trailing period.
- Body: explain why, and compare old and new behavior when useful.
- Footer: link issues with `Fixes #n` or `Closes #n`. Breaking changes get a `BREAKING CHANGE:` footer.
- A `feat` may not be allowed in a patch release, so check the project's versioning rules.

## PR text

Follow `.github/PULL_REQUEST_TEMPLATE.md` section by section. Always cover:

1. What changed.
2. Why, linking the issue.
3. Proof: before and after screenshots, or failing then passing test output.
4. How you tested it.
5. Whether it is breaking.

Keep the title in the same format as the commit header if the project does that.

## After review

- Respond to every comment, even if only "done".
- Push follow-ups the way the project prefers: fixup commits (`git commit --fixup`), amends, or plain new commits. Check the guide.
- Re-run formatter, linter and tests before each push.
- Reviews take days. Be patient and polite.
- Accept a "no". Maintainers own the project.
