# Find and prove

## Choosing what to fix

Good targets, roughly fastest to land first:

- Wrong or broken docs: dead links, wrong anchors, examples that fail, wrong names.
- Small bugs with a clear cause, or issues labeled `good first issue` or `help wanted`.
- Bugs you hit yourself while using the project.

Poor targets:

- Style-only churn (typos in code comments, whitespace, import reordering) unless the project asks for it.
- Features nobody asked for. Open an issue first.
- Micro optimizations without a benchmark.

## Avoid duplicates

- Search open and closed issues and PRs for the symptom and the file name.
- If an issue exists, comment that you are taking it before starting, unless the project says otherwise.

## Prove it before opening the PR

1. Reproduce the problem on a clean checkout of the default branch.
2. Docs: check the rendered page, not only the markup. Run the docs site locally if the project has one.
3. Code: write a failing test first, or a minimal reproduction you can paste into the PR.
4. Keep the evidence: command output, the page URL, before and after screenshots.
5. After your fix, show the same check passing.

## Keep it small

- One fix per branch and per PR.
- Touch only the lines the fix needs.
- Do not mix refactors with fixes.
